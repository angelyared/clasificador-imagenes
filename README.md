# Clasificador de imágenes: taza, lápiz y celular

Proyecto de tercer parcial para clasificar tres categorías de objetos mediante TensorFlow y MobileNetV2 (transfer learning).

## Estado de ejecución

La versión anterior del proyecto se ejecutó correctamente en GitHub Actions. Esta versión actualiza la prueba final para que **descargue automáticamente cinco imágenes nuevas de Wikimedia Commons**, sin pedirte que selecciones o subas archivos manualmente.

## Dataset y evaluación

- Clases: taza, lápiz y celular.
- Dataset de entrenamiento: imágenes de Wikimedia Commons.
- El cuaderno registra páginas de origen, autoría y licencia en `creditos_dataset.csv`.
- Modelo: MobileNetV2 preentrenado en ImageNet, con la base congelada y una capa clasificadora nueva.
- Tamaño de entrada: 224 × 224.
- Entrenamiento con separación de entrenamiento y validación.
- Se generan curvas de exactitud/pérdida, matriz de confusión y reporte de clasificación.

## Ejecutar en Google Colab

[**Abrir el notebook directamente en Google Colab**](https://colab.research.google.com/github/angelyared/clasificador-imagenes/blob/main/Clasificador_Imagenes.ipynb)

1. Abre el notebook.
2. Selecciona **Entorno de ejecución → Ejecutar todas**.
3. Espera a que termine la descarga del dataset y el entrenamiento.
4. La sección de prueba descarga automáticamente cinco imágenes externas nuevas (dos tazas, dos lápices y un celular), las muestra y predice su clase.
5. Se genera `predicciones_cinco_imagenes.csv` con clase buscada, predicción, confianza y enlace de origen.
6. La última sección genera y descarga `resultados_clasificador.zip`.

No necesitas cargar imágenes manualmente.

## Archivos generados

- `Clasificador_Imagenes.ipynb`: notebook de entrenamiento y evaluación.
- `clasificador_objetos.keras`: modelo entrenado.
- `grafica_entrenamiento.png`: curvas de exactitud y pérdida.
- `matriz_confusion.png`: matriz de confusión.
- `creditos_dataset.csv`: fuentes y licencias del dataset.
- `predicciones_cinco_imagenes.csv`: resultados de las cinco imágenes externas.
- `resultados_clasificador.zip`: paquete de resultados.

## Nota sobre las imágenes

El profesor autorizó el uso de imágenes de Internet para este proyecto. Se utilizan fuentes de Wikimedia Commons y se conservan los datos de atribución disponibles. Las cinco imágenes de prueba se descargan por separado y se excluyen los archivos idénticos al dataset de entrenamiento.
