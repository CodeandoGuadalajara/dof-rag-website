---
title: 'Cómo bajamos el OCR de un millón de páginas del DOF de más de un año a unas semanas'
date: '2026-12-24'
author: 'Joaquín Bravo Contreras'
description: >-
  Probamos ocho opciones de OCR locales y en API sobre el DOF histórico,
  optimizamos inferencia y orientación hasta bajar de 48–127 s a menos de 5 s
  por página en la DGX Spark, y armamos un pipeline completo que ya corrimos en
  1,000 páginas de 21 ediciones enteras.
image: /images/posts/ocr-historico/tarifa-1999-orientacion.jpg
tags:
  - DOF-RAG
  - OCR
  - evaluacion
  - optimizacion
  - DGX-Spark
featured: true
---

Cuando publicamos [la primera comparación de OCR en noviembre](/dof-rag-website/es/blog/2026/11/ocr-dof-historico-recomendacion/), apenas habíamos probado 54 páginas y nuestra recomendación era empezar con OvisOCR3 y mandar las páginas difíciles a LightOnOCR-3-4B. Semanas después terminamos de descargar e inventariar el archivo histórico de 1930 a 1999 y nos cayó encima la escala real del problema: **19,833 PDF y 1,043,777 páginas** (216 GB), de las cuales **1,043,495** necesitan OCR.

Ahí las cuentas dejaron de cuadrar. A la velocidad de LightOnOCR-3-4B (más de dos minutos por página en nuestra DGX Spark), leer el archivo completo tomaría **más de cuatro años** seguidos. Incluso un modelo más ligero rondando los 48 segundos por página se iba a **más de año y medio**. Si queríamos procesar todo localmente sin esperar al 2028, teníamos que llegar alrededor de los **5 segundos por página**, lo que baja el cálculo a unas ocho semanas de GPU.

Lo que hicimos en las últimas semanas fue exactamente eso: probar una tanda mucho más amplia de modelos locales y en API, exprimir una serie de optimizaciones de preprocesamiento e inferencia, y envolver todo en un pipeline con control de calidad que pusimos a prueba el 24 de diciembre en **1,000 páginas de 21 ediciones completas**.

## Primera ronda: ocho modelos sobre las mismas 100 páginas

Antes de optimizar nada, ampliamos nuestro banco de pruebas a **100 páginas congeladas a 300 DPI**. Mantuvimos las 48 páginas históricas con transcripción de referencia provisional (18 de prosa y 30 difíciles) y sumamos 52 páginas nuevas repartidas entre las siete décadas, incluyendo a propósito sellos, tablas escaneadas de lado, hojas parciales y texto al revés.

Sobre esas mismas 100 imágenes probamos modelos locales en GPU, modelos ligeros en CPU y dos niveles de la API de LlamaParse. En la tabla, el CER (*Character Error Rate*, tras normalizar marcado) se mide solo en las 48 páginas con referencia; los tiempos locales son promedios por página y los de API son medianas con hasta tres trabajos en paralelo:

| Modelo / servicio | Dónde corre | Tiempo / pág | CER (48 refs) | Notas prácticas |
| --- | --- | ---: | ---: | --- |
| LightOnOCR-3-4B (grounding) | Spark GPU | 126.83 s | 3.824% | Mejor en identificadores (535/562), pero >4 años para el archivo |
| LlamaParse Agentic | API | 4.70 s (med.) | 3.816% | Empata a LightOn; a precio de lista serían ~$13,044 USD |
| LlamaParse Cost Effective | API | 4.70 s (med.) | 5.281% | Más barato (~$3,913 USD a lista), pero pierde en tablas difíciles |
| OCRia-1 4B (GGUF Q8, serial) | Spark GPU | 47.87 s | 4.256% | Buen piso de calidad, pero ~578 días para el millón |
| GLM-OCR (con PP-DocLayoutV3) | Spark GPU | 21.87 s | 11.487% | Demasiado error en páginas complejas |
| PaddleOCR-VL 1.8 (custom) | Spark GPU | 14.84 s | 23.801% | Sin rectificación geométrica del SDK; pobre en escaneos viejos |
| Pleias OCR (28.3M ONNX) | Spark GPU / CPU | 0.42 s / 0.93 s | 18.38% / 17.93% | Volaba, licencia MIT, pero muy ruidoso para transcribir |
| OCRia Nano 1.5 (LiteParse) | Spark CPU | 1.06 s | 19.29% | Rápido en CPU, pero 20.9% de error incluso en prosa |

También probamos OCRia-1 4B en BF16 vía llama.cpp, pero iba a 84.8 s/pág y con peor CER (4.449%), así que lo cancelamos a las 81 páginas.

El resultado de esta ronda fue bastante crudo: **los modelos rápidos (Pleias y Nano) tenían 18–19% de error**, y **los modelos locales precisos (LightOn y OCRia-1) tardaban entre 48 y 127 segundos por página**. Pagar la API completa para todo el archivo tampoco era el plan (aunque sí tenemos 20,000 créditos gratuitos al mes en LlamaCloud que luego nos servirían para otra cosa).

Ningún modelo funcionaba «tal cual» a la velocidad que necesitábamos. Tocaba escoger el mejor candidato local optimizable ([OCRia-1](https://huggingface.co/llamaindex/OCRia-1), un modelo de 4B parámetros) y ver hasta dónde podíamos empujar el stack completo alrededor de él. *(Nota pendiente: OCRia-1 tiene una licencia personalizada tipo OpenRAIL-M que permite investigación y benchmarks locales, pero tendremos que revisarla antes de publicar o usar en producción).*

## Las optimizaciones: de 47.87 s a 4.19 s por página

Cada cambio se probó sobre las mismas 100 imágenes y revisando escaneos a ojo, porque el CER promedio esconde muy bien las tablas rotas y los números cambiados.

### 1. Voltear las páginas antes de leerlas (y reciclar a Pleias)

La mejora más agradecida ni siquiera fue de velocidad. Al revisar por qué OCRia-1 perdía tanto en las páginas difíciles, nos topamos con una tarifa celular de 1999 escaneada de lado (`1999-p48-difficult`). Cuando el modelo la leía acostada pasaban dos desastres: en Q8 mezclaba las tablas y ubicaba **0 de 12** precios muestreados en su fila y columna correcta; en BF16 y en nuestra primera prueba con vLLM entraba en un bucle infinito escribiendo `<td></td><td></td>...` hasta agotar los 32K tokens de contexto.

Hicimos una prueba directa sobre esa página: girar la hoja completa 90 grados en sentido horario contra recortar cada tabla a mano. Girando la hoja entera, el modelo colocó **12 de 12** precios en la celda correcta; los recortes quedaron en 11 de 12 y rompían el contexto entre encabezados y tarifas.

![Comparación de la tarifa del 4 de enero de 1999: escaneo original de lado vs rotado 90 grados antes del OCR](/images/posts/ocr-historico/tarifa-1999-orientacion.jpg)

La sorpresa vino al buscar cómo automatizar ese giro sin pagar otro modelo pesado en GPU: **Pleias**, el modelo que acabábamos de descartar para transcribir porque tenía 18% de CER, trae un detector de orientación chiquito en ONNX que corre rapidísimo en CPU. Su detector estándar acertó 99 de las 100 páginas del benchmark; al combinarlo con una regla de votación girando la imagen en cuatro ángulos (0°, 90°, 180°, 270°), llegó a **100/100**. Luego validamos esa misma regla a ciegas en **70 ediciones nuevas** (una por cada año entre 1930 y 1999) con etiquetas visuales congeladas antes de correr el script: **70/70 aciertos**, aunque esa muestra solo trajo dos páginas de lado y ninguna completamente al revés, así que los giros de 180° todavía necesitan más pruebas.

En el camino también agregamos un freno de seguridad en la generación: si el modelo emite 64 `<td></td>` seguidos, cortamos la respuesta, la marcamos como rechazada y el lote sigue sin trabarse.

### 2. Concurrencia en llama.cpp: ayuda, pero no alcanza

En `llama.cpp` con GGUF Q8, pasar de una página a la vez a 8 y luego a 16 slots concurrentes bajó el tiempo amortizado de **47.87 s a 19.74 s (C8) y 18.75 s (C16)**, sin empeorar el CER (4.242%). Probamos especulación por n-gramas y no aportó nada (47.70 s vs 47.43 s en 16 páginas). Bajar a 18.75 s seguía significando unos **226 días** continuos para el millón. Estábamos todavía lejos de «semanas».

### 3. Pasar a vLLM nativo, FP8 selectivo y CUDA graphs

El primer gran salto vino al salir de GGUF y servir OCRia-1 nativamente en **vLLM (`0.34.1`)** con atención Triton, grafos CUDA de decodificación (`FULL_DECODE_ONLY`) y 24 a 32 solicitudes concurrentes.

Aquí cuidamos qué cuantizar: dejamos el codificador visual intacto en **BF16** y aplicamos cuantización **FP8 en línea únicamente a las 64 capas MLP** del modelo de lenguaje. Probamos extender FP8 también a proyecciones de atención (128 matrices): raspó menos de un segundo (9.60 s vs 10.41 s en C24), pero subió el CER (4.066% vs 3.841%) y perdió identificadores exactos. Quedarnos con MLP-FP8 nos dejó en **10.41 s/pág en C24** (3.841% CER) y **10.14 s/pág en C32**.

### 4. Decodificación especulativa con MTP

Siguiendo la pista del artículo técnico de LlamaIndex sobre su stack de inferencia, probamos un reempaquetado comunitario de OCRia-1 que agrega un cabezal **MTP** (*Multi-Token Prediction*). Antes de usarlo verificamos tensor por tensor que los 724 tensores base fueran idénticos byte por byte al checkpoint oficial, con solo 15 tensores BF16 adicionales para el cabezal borrador.

Probamos profundidad de borrador desde `K=1` hasta `K=5` y concurrencia de 24 a 48 slots. El punto óptimo quedó en **K3 con 32 slots**: aceptó el 85.6% de los tokens propuestos (medido en K3 C24) y bajó la lectura a resolución completa a **6.61 s/pág** (3.988% CER, 529/562 identificadores y 1,226/1,291 celdas). Subir a 40 o 48 slots apenas movió el reloj a 6.38 y 6.35 s, y subir a K4 o K5 hizo caer la aceptación sin ganar velocidad.

### 5. ¿Y si sumábamos la MacBook Pro M3 Pro?

Cuando la Spark rondaba los 6.6–6.8 s/pág (~526 páginas por hora), probamos si nuestra MacBook Pro M3 Pro (36 GB de memoria unificada) podía trabajar como segundo nodo independiente para rebasar juntos las 720 páginas por hora. Probamos tanto `llama.cpp` sobre Metal (Q8: 168.51 s/pág serial, 142.37 s en C2) como MLX en 8 y 4 bits sobre un subconjunto común de 16 páginas.

El mejor resultado conectado a corriente fue **MLX a 4 bits con 4 slots en paralelo: 63.44 s/pág** (56.75 páginas/hora, 8.650% CER en esas 16). Era apenas el 29% de lo que hacía falta para cerrar la brecha. Decidimos no complicar la operación repartiendo lotes entre máquinas y dejar la Mac como tercera opinión manual para páginas difíciles.

### 6. Tope de tokens visuales sin degradar los escaneos

Perfilando dónde se iba el tiempo en vLLM vimos que el codificador visual consumía cerca de **1.86 s/pág** a resolución completa, frente a **0.49 s/pág** si acotábamos la entrada visual.

En vez de achicar nuestros PNG a 300 DPI (que queremos conservar fieles para auditoría y reintentos), probamos limitar únicamente el parámetro `mm_processor_kwargs` de vLLM en la primera pasada: 6,144, 5,120, 4,608 y **4,096 tokens de imagen**. Con el tope en 4,096 bajamos a **4.19 s/pág** en las 100 páginas (859 páginas/hora, **3.844% CER**). En el holdout de 70 ediciones nuevas promedió **3.63 s/pág**.

Así quedó la escalera completa de velocidad sobre el mismo conjunto de 100 imágenes:

| Etapa de optimización en la DGX Spark | Segundos / pág | CER (48 refs) | Proyección bruta (1.04M págs) |
| --- | ---: | ---: | --- |
| LightOnOCR-3-4B (punto de partida preciso) | 126.83 s | 3.824% | ~4.2 años |
| OCRia-1 Q8 GGUF, serial | 47.87 s | 4.256% | ~578 días (1.6 años) |
| OCRia-1 Q8 GGUF, 16 concurrentes | 18.75 s | 4.242% | ~226 días |
| OCRia-1 vLLM, MLP-FP8 + CUDA graphs (C32) | 10.14 s | 4.019% | ~122 días |
| + MTP K3 a resolución completa (C32) | 6.61 s | 3.988% | ~80 días |
| + Tope de 4,096 tokens visuales (C32) | **4.19 s** | **3.844%** | **~51 días (~7 semanas)** |

*(En las pruebas de vLLM ya está activa la corrección de orientación en 5 de las 100 páginas, así que la mejora de CER frente a GGUF no se debe solo a FP8. Las proyecciones brutas son GPU continua, sin contar renderizado, reintentos ni revisión).*

Eso sí: bajar a 4,096 tokens no salió gratis. Aunque el CER global se veía incluso mejor (empujado en gran parte por una sola página de 1950), la recuperación de identificadores cayó de **529/562 a 521/562**, y al comparar 4K contra resolución completa en las 70 ediciones del holdout aparecieron **34 páginas con diferencias en números**. Por eso no podíamos dejar el modelo corriendo en 4K sin un sistema alrededor.

## Cómo armamos el pipeline completo

Con la inferencia ya debajo de 5 segundos, diseñamos un flujo de Fase 1 pensado para combinar velocidad con trazabilidad:

1. **Preparación en CPU con hashes congelados:** `pdftoppm` renderiza cada página a 300 DPI, se guarda el SHA-256 de la imagen y Pleias en CPU calcula si hace falta girarla. Si hay rotación, se guarda aparte el archivo rotado y su propio hash; el original nunca se pisa.
2. **Un solo motor vLLM para dos resoluciones:** En la primera versión del pipeline levantábamos el motor dos veces (una a 4K y otra a resolución completa para reintentos), perdiendo casi minuto y medio en cada lote de 100 páginas. Luego cargamos OCRia-1 **una sola vez a resolución completa** y pasamos el límite de 4,096 tokens únicamente en los requests de la primera pasada. Comprobamos en 105 páginas que producía exactamente los mismos textos y tamaños de prompt, ahorrando 89 segundos por corrida.
3. **Triaje automático y reintentos acotados al 5%:** Terminada la pasada rápida, un coordinador determinista inspecciona cada borrador buscando salidas truncadas o con ciclos de celdas vacías, pasajes largos duplicados (agregamos este detector después de descubrir que K3 a resolución completa había repetido en silencio toda una resolución legal de 1975), fechas inválidas, anomalías en referencias legales y tablas muy densas. Hasta el **5% de las páginas** con más riesgo pasan en automático a una segunda lectura local a resolución completa en el mismo motor caliente.
4. **Controles ciegos y revisión por densidad numérica:** Para no cegarnos revisando solo lo que nuestras reglas sospechan, el pipeline elige de forma determinista **1 página de control cada 100** y marca además para revisión manual el 13% superior de páginas no alertadas con mayor densidad de dígitos. *(Antes evaluamos correr Pleias en CPU también para cruzar números contra OCRia; en el holdout empató exactamente con simplemente ordenar por densidad de dígitos, con 7 desacuerdos extra cada uno, así que elegimos la opción que cuesta cero inferencia).*
5. **Segunda opinión con API, nunca votación por mayoría:** Para probar si LlamaParse Agentic servía como árbitro, corrimos un piloto controlado de 100 páginas (30 en caché + 70 del holdout, consumiendo 700 de nuestros 20,000 créditos mensuales gratuitos con un ledger SQLite que reserva el crédito antes de cada envío). Descubrimos que **votar 2 contra 1 es peligroso**: en una página del 7 de mayo de 1960, tanto Spark 4K como Agentic pusieron el intervalo `66—67` en el renglón `1288` cuando en el escaneo pertenece al `1289` (el reintento local a resolución completa sí acertó). En cambio, en una página de 1999, Agentic respetó el «trasmitió» impreso donde Spark lo modernizó a «transmitió». Por eso el pipeline nunca sobrescribe borradores ni vota: conserva todas las versiones enlazadas al escaneo original, clasifica discrepancias por severidad (rojo/naranja/amarillo) y deja las páginas candidatas a API en una lista de espera (`api-hold.json`) con gasto cero hasta que haya autorización explícita.
6. **Aislamiento en una DGX Spark compartida:** Como la misma máquina sirve nuestro chat diario de DOF-RAG en TensorFold, cada corrida de OCR vive en un servicio `systemd` acotado en memoria y sin swap que pausa TensorFold, ejecuta el lote y, pase lo que pase, restaura y verifica la salud del servicio en `ExecStopPost`.

## Probando todo junto en 1,000 páginas (21 ediciones completas)

El 24 de diciembre corrimos el pipeline completo sobre **21 ediciones matutinas enteras** (tres por década, de 1931 a 1994, sin repetir ninguna edición de pruebas anteriores). Al tomar ejemplares de principio a fin entraron índices, balances, tarifas, mapas y hojas casi en blanco. *(Un sesgo importante de esta muestra: la edición del 2 de agosto de 1994 sola tiene 280 páginas, así que la corrida mide el comportamiento real del sistema, no un promedio parejo de los 70 años).*

### Lo que tardó

| Tramo del proceso | Segundos / pág de entrada |
| --- | ---: |
| Primera pasada en 4K (10 lotes de 100 páginas) | 3.99 s |
| + 50 reintentos a resolución completa (12.71 s c/u) + conciliación | **4.63 s** |
| + Arranque del motor, comprobaciones y armado de reportes | 4.76 s |
| + Tiempo activo de preparación en CPU (renderizado + orientación) | **5.37 s** |

La GPU promedió unos **47.3 W** en las muestras tomadas durante el lote y la memoria disponible nunca bajó de 59.5 GiB.

La preparación en CPU nos dio un buen aviso de ingeniería antes de escalar: arrancamos con 6 procesos en paralelo y, al llegar a la página 676 (341 segundos), el consumo de RAM ya tocaba los 17.5 GiB cerca de nuestro tope. Detuvimos ese servicio, verificamos los hashes de las 676 páginas completas y terminamos las 324 restantes con **3 procesos que se reciclan cada 90 páginas**: el pico bajó a **5.5 GiB**. De las 1,000 páginas, solo una necesitó rotación de 90° (`02081994-MAT-p0044`).

### Qué salió bien y qué siguió fallando

La primera pasada produjo **997 borradores en Markdown**. Tres páginas agotaron el límite de 24,576 tokens y pasaron de inmediato al bloque de 50 reintentos:

- **`31101984-MAT-p0061`** falló en los dos intentos: primero repitió encabezados `№` y a resolución completa empezó a inventar texto judicial repetitivo sobre una tabla muy borrosa. Es la única página de las mil que quedó sin borrador.
- **`31101984-MAT-p0012`** terminó bien técnicamente en el reintento, pero al abrir el escaneo las columnas de fracciones arancelarias siguen con separadores e importes revueltos.
- **`02081991-MAT-p0049`** es el ejemplo más claro de por qué «terminó sin error» no significa «está bien». Es el balance general de una empresa al 31 de marzo de 1990. En el reintento el modelo terminó en 898 tokens, pero **omitió el subtotal del activo circulante (`22’587,911,938.56`) y repitió el importe de depósitos en garantía (`15’791,450.00`) del lado del pasivo**.

![Balance general publicado el 2 de agosto de 1991 (página 49): el reintento a resolución completa omitió el subtotal del circulante y duplicó un importe del lado del pasivo](/images/posts/ocr-historico/balance-1991-p49.jpg)

También aparecieron casos silenciosos que las reglas actuales no marcaron como error: tres páginas casi vacías de noviembre de 1985 devolvieron literalmente `NO_CONTENT_HERE` (habrá que confirmar en el escaneo que realmente estén en blanco), y las páginas 41 a 43 del 2 de agosto de 1994 contienen mapas que el modelo resumió con una descripción breve.

Al cierre, las 1,000 páginas quedaron repartidas así en el índice de revisión:

| Estado en la cola | Páginas |
| --- | ---: |
| Sin verificación independiente ni alerta por reglas | 741 |
| Marcadas para revisión manual | 201 |
| En espera de autorización para segunda opinión en API | 58 |

En esta corrida gastamos **0 créditos de API** (las 58 páginas en espera costarían unos 580 créditos al precio de 10/pág e incluyen las 10 páginas de control) y todavía no promovimos ninguna página al repositorio definitivo del corpus.

## Qué sigue

Pasar de proyecciones de más de un año a **4.63 s de GPU (5.37 s con CPU)** ya vuelve viable procesar el millón de páginas en casa. Pero todavía no podemos decir que tenemos «≤5 segundos por página *aceptada*», porque faltan tres cosas concretas antes de soltar el archivo entero:

1. **Traslapar CPU y GPU:** si los 3 procesos reciclados de renderizado y orientación preparan el siguiente lote de 100 páginas mientras vLLM procesa el actual, el tiempo total por entrada debería bajar de 5.37 s a algo muy cercano a los 4.7 s.
2. **Auditar una muestra aleatoria de las 741 páginas sin alertas:** revisar solo las páginas marcadas nos dice cuántos errores atrapamos, no cuántos se colaron en silencio. Necesitamos abrir una muestra reproducible contra los PDF originales para medir falsos negativos y tiempo real de revisión humana.
3. **Cerrar el ciclo con la API y el repositorio de corpus:** autorizar el envío de las 58 páginas en espera para ver cuánto aporta realmente Agentic en ediciones completas, resolver la revisión de licencia de OCRia-1 y empezar a versionar los borradores inmutables (separados de futuras correcciones humanas) en nuestro repositorio `dof-ocr-corpus`.

Todos los reportes, manifiestos, intentos fallidos y el índice de revisión de las 1,000 páginas quedaron congelados en `dof-rag/var/ocr100-v1/pipeline-1000-v1/` y documentados en `dof-rag/docs/ocr-phase1.md`.
