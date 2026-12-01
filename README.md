# Detección y Reconocimiento de Señales de Tráfico mediante Segmentación de Color Adaptativa y Deep Learning

Implementación en Python de un sistema completo de detección y clasificación de señales de tráfico de prohibición, basado en el artículo *"Road Traffic Sign Detection and Recognition using Adaptive Color Segmentation and Deep Learning"*.

El sistema combina técnicas clásicas de procesamiento digital de imágenes (segmentación en espacio HSV, umbralización local adaptativa optimizada mediante Imagen Integral, morfología binaria y Transformada Circular de Hough) con una Red Neuronal Convolucional (CNN) entrenada sobre el conjunto de datos alemán de señales de tráfico.



## Autores

* **Alberto López López**
* **Rafael Martín Del Pino**
* **Antonio Trujillo Ramos**



## Arquitectura del Sistema

El flujo de procesamiento está dividido en tres módulos secuenciales:

1. **Módulo de Detección:**
   * Conversión del espacio de color de BGR a **HSV** para desacoplar la crominancia de las variaciones de iluminación.
   * **Umbralización local adaptativa** sobre el canal de saturación ($S$) acelerada en tiempo constante mediante **Imagen Integral** y operaciones matriciales vectorizadas, combinada con filtrado angular del rojo en el canal de tono ($H$).
   * Limpieza de ruido mediante operaciones morfológicas (**apertura** y **clausura** con elemento estructurante elíptico) y suavizado gaussiano.
   * Localización de candidatos circulares mediante la **Transformada Circular de Hough** basada en gradiente.

2. **Módulo de Validación:**
   * Filtrado geométrico y de proporciones sobre las regiones de interés (ROI) detectadas para descartar falsos positivos del fondo antes de la clasificación.

3. **Módulo de Reconocimiento:**
   * Clasificación de las señales de prohibición validadas mediante una **Red Neuronal Convolucional (CNN)** implementada en PyTorch.

## Tecnologías y Dependencias

* **Python 3.x**
* **OpenCV** (`opencv-python`): procesamiento de imágenes, conversión HSV, morfología y Hough.
* **NumPy**: cálculo vectorizado e imagen integral.
* **PyTorch** (`torch`, `torchvision`): definición, entrenamiento e inferencia de la CNN.
* **Matplotlib**: visualización de etapas intermedias y resultados.

## Datasets Utilizados

* **GTSDB (*German Traffic Sign Detection Benchmark*):** utilizado para la evaluación y ajuste de parámetros del módulo de detección en escenas reales.
* **GTSRB (*German Traffic Sign Recognition Benchmark*):** utilizado para el entrenamiento y validación de la CNN en las clases de señales de prohibición.


## Referencia Principal

* R. KhabiriKhatiri, I. Abd Latiff, A. S. Mohamad et al., *"Road Traffic Sign Detection and Recognition using Adaptive Color Segmentation and Deep Learning"*, IEEE.