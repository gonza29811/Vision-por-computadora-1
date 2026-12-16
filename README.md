# Visión por Computadora I — Trabajos prácticos

Trabajos prácticos de **Visión por Computadora I**, Carrera de Especialización en Inteligencia Artificial (CEIA, FIUBA), 2026. Trabajos grupales de 3 personas, resueltos con **OpenCV** y **NumPy** sobre imágenes y video.

## Resumen de los trabajos

| TP | Tema | Técnicas | Resultado principal |
|----|------|----------|---------------------|
| [TP1](TP1) | Corrección de color e histogramas | White Patch, histogramas de intensidad | Corrección de iluminantes de color con un ajuste robusto por percentil; dos imágenes muy distintas con histogramas idénticos |
| [TP2](TP2) | Medición de enfoque en video | Transformada de Fourier, medida de enfoque (FM), ROI, Unsharp Masking | Detección del segmento de máximo enfoque de un video y prueba de realce de detalles |
| [TP 3](TP%203) | Detección de un logo con template matching | Template matching multiescala, supresión de no-máximos (NMS) | Detección del logo de una gaseosa en imágenes de distinta escala y con varias apariciones |

---

## TP1 — White Patch e histogramas

**Parte 1: White Patch.** Algoritmo de constancia de color que asume que el elemento más claro de la escena es blanco y corrige cada canal en consecuencia. Se aplicó a imágenes con tinte azul, verde y rojo.

- Funciona bien cuando existe una superficie clara en la escena y ningún canal está saturado.
- Falla cuando el canal del iluminante está saturado, o cuando el "blanco" queda definido por unos pocos píxeles aislados.
- **Corrección:** usar un **percentil** (por ejemplo, el 99) en lugar del máximo estricto, y se barrieron valores menores (90-95) para ver cómo recupera colores plausibles en las imágenes que fallaban.

**Parte 2: Histogramas.** Se compararon una imagen degradé (negro a blanco) y la foto de una flor, con media, desvío y rango idénticos. Sus histogramas resultan iguales bin a bin con cualquier cantidad de bins, porque una imagen es una permutación de los píxeles de la otra. Conclusión: el histograma ignora por completo la disposición espacial de los píxeles, por lo que dos imágenes visualmente distintas pueden tener el mismo histograma.

**Tecnologías:** Python · OpenCV · NumPy · Matplotlib

## TP2 — Medición de enfoque en video

**Problema:** determinar en qué tramo de un video la imagen está más enfocada, sin intervención manual.

**Enfoque:**

- Implementación de una **medida de enfoque (FM) basada en la Transformada de Fourier**, siguiendo el procedimiento de un paper.
- Prueba sobre un frame y luego sobre el video completo, calculando el FM de cada frame.
- Selección del **segmento continuo de máximo enfoque**, usando como referencia el 90 % del FM máximo, y verificación visual de los frames.
- **Segundo experimento con una ROI central proporcional**, comparando la medición sobre el frame completo contra la de la región central.
- **Punto extra:** *Unsharp Masking* (suavizado gaussiano combinado con la imagen original) aplicado solo cerca de los extremos del segmento enfocado, con un video comparativo lado a lado entre el original y el procesado.

**Archivos:** notebook, video de entrada (`focus_video.mov`) y video comparativo (`comparacion_original_vs_unsharp.mp4`).

**Tecnologías:** Python · OpenCV · NumPy · Matplotlib

## TP3 — Detección de un logo con template matching

**Problema:** encontrar el logotipo de una gaseosa dentro de un conjunto de imágenes, a partir de una imagen modelo (template).

**Enfoque:**

1. **Preparación del template:** recorte del margen blanco y ajuste a un ancho fijo.
2. **Template matching sobre una imagen de prueba**, notando que el método solo es invariante a desplazamientos y no al tamaño del logo.
3. **Búsqueda multiescala:** se repite el matching variando la escala y se elige la escala donde la métrica tiene su pico.
4. **Función de búsqueda** que recorre las escalas, aplica un umbral y devuelve cada detección con su bounding box y su nivel de confianza.
5. **Una detección por imagen** (la de mayor confianza) y **múltiples detecciones** en una imagen con varios logos.
6. **Supresión de no-máximos (NMS):** sin ella, cada logo aparece detectado muchas veces con cajas apiladas; con NMS se conserva una sola caja por logo.

**Tecnologías:** Python · OpenCV (`matchTemplate`) · NumPy · Matplotlib

---

## Estructura del repositorio

```
├── TP1/     # White Patch e histogramas: notebook, imágenes de entrada y carpeta white_patch
├── TP2/     # medición de enfoque: notebook y videos
└── TP 3/    # template matching: notebook, imágenes y template
```

## Cómo ejecutarlo

Los notebooks se abren en Jupyter o en Google Colab. Los archivos de entrada (imágenes y videos) están en cada carpeta; en Colab hay que subirlos a la sesión antes de ejecutar.

## Autoría

Trabajos presentados por **Gonzalo Rodríguez**, junto con Matías Bovio y Carmen Rodríguez.

**Mi aporte:** cada TP lo resolví de forma individual y luego se integró con los desarrollos de mis compañeros en la entrega grupal.
