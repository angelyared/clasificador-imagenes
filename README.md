# Clasificador de imágenes: taza, lápiz y celular

Proyecto de tercer parcial para clasificar tres categorías de objetos mediante TensorFlow y MobileNetV2 (transfer learning).

## Estado de ejecución

El notebook se ejecutó correctamente en GitHub Actions el 10 de diciembre de 2026. El modelo entrenado y los resultados se encuentran en el artefacto **resultados-clasificador** de la [ejecución completada](https://github.com/angelyared/clasificador-imagenes/actions/runs/48439125196).

## Dataset y evaluación

- Clases: taza, lápiz y celular.
- Imágenes descargadas: 119 (45 taza, 45 lápiz y 29 celular).
- División: 96 imágenes para entrenamiento y 23 para validación.
- Modelo: MobileNetV2 preentrenado en ImageNet, con la base congelada y una capa clasificadora nueva.
- Entrenamiento: 10 épocas.
- Exactitud de validación: **91.30% (21 aciertos de 23 imágenes)**.
- Consulta el archivo `RESULTADOS.md` para el reporte por clase y la matriz de confusión.

El conjunto se obtuvo de Wikimedia Commons. Las fuentes, autoría y licencias registradas están en `creditos_dataset.csv`. La descarga fue limitada por una respuesta HTTP 429, por lo que la clase celular quedó con menos imágenes que las otras dos.

## Ejecutar en Google Colab

[**Abrir el notebook directamente en Google Colab**](https://colab.research.google.com/github/angelyared/clasificador-imagenes/blob/main/Clasificador_Imagenes.ipynb)

El notebook incluye una prueba automática con cinco imágenes externas nuevas y genera `predicciones_cinco_imagenes.csv`. También conserva una celda opcional para subir cinco fotografías manualmente desde Colab.

1. Abrir `Clasificador_Imagenes.ipynb` en Google Colab.
2. Ejecutar las celdas en orden.
3. Revisar la cuadrícula del dataset y las métricas.
4. En la sección de prueba, cargar cinco imágenes nuevas para obtener predicciones.
5. Descargar `resultados_clasificador.zip`.

## Archivos generados

El artefacto de GitHub Actions contiene:
- `Clasificador_Imagenes_ejecutado.ipynb`: notebook con las salidas de ejecución.
- `clasificador_objetos.keras`: modelo entrenado.
- `grafica_entrenamiento.png`: curvas de exactitud y pérdida.
- `matriz_confusion.png`: matriz de confusión.
- `creditos_dataset.csv`: fuentes y licencias.
- `resultados_clasificador.zip`: paquete de resultados.

La prueba interactiva con cinco fotografías cargadas por el usuario no se ejecutó en GitHub Actions; se puede realizar al abrir el notebook en Colab.
