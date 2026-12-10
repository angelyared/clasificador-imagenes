# Clasificador de imágenes: taza, lápiz y celular

Proyecto de tercer parcial para clasificar tres categorías de objetos mediante TensorFlow y MobileNetV2 (transfer learning).

## Ejecutar en Google Colab
1. Abrir `Clasificador_Imagenes.ipynb` en Google Colab.
2. En **Entorno de ejecución → Cambiar tipo de entorno de ejecución**, seleccionar GPU si está disponible.
3. Ejecutar todas las celdas en orden.
4. La sección de descarga consulta Wikimedia Commons y organiza las imágenes en `dataset/taza`, `dataset/lapiz` y `dataset/celular`.
5. Revisar la cuadrícula de imágenes; eliminar imágenes incorrectas antes de entrenar.
6. Entrenar el modelo y revisar la gráfica de exactitud y la matriz de confusión.
7. En la sección de prueba, cargar cinco fotografías nuevas que no pertenezcan al conjunto descargado.
8. La última sección descarga `resultados_clasificador.zip`.

## Dataset y licencias
Las imágenes se consultan en Wikimedia Commons. El cuaderno registra páginas de origen, autoría y licencia en `creditos_dataset.csv`. Comprueba las atribuciones concretas de cada archivo antes de redistribuirlo.

**Importante:** este conjunto utiliza imágenes de Internet y no cumple la condición de “TUS fotos” de la rúbrica original. Tampoco se deben presentar predicciones o métricas hasta que el cuaderno se haya ejecutado realmente.

## Resultados
La exactitud, la matriz de confusión, el modelo `.keras` y las cinco predicciones se producen durante la ejecución de Colab. No hay resultados precargados ni porcentajes ficticios.