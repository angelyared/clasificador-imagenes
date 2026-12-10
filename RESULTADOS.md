# Resultados de evaluación

## Configuración
- Arquitectura: MobileNetV2 con pesos preentrenados de ImageNet.
- Tamaño de entrada: 224 × 224 píxeles.
- Épocas ejecutadas: 10.
- Dataset: 119 imágenes.
- Entrenamiento: 96 imágenes.
- Validación: 23 imágenes.

## Distribución del dataset

| Clase | Imágenes totales |
|---|---:|
| Celular | 29 |
| Lápiz | 45 |
| Taza | 45 |
| **Total** | **119** |

## Métricas de validación

- Exactitud global: **91.30%** (21 predicciones correctas de 23).
- Promedio macro F1: **0.88**.
- Promedio ponderado F1: **0.91**.

| Clase | Precisión | Recall | F1-score | Soporte |
|---|---:|---:|---:|---:|
| Celular | 0.83 | 0.83 | 0.83 | 6 |
| Lápiz | 0.80 | 0.80 | 0.80 | 5 |
| Taza | 1.00 | 1.00 | 1.00 | 12 |

## Matriz de confusión

Filas = clase real; columnas = clase predicha.

| Real \ Predicha | Celular | Lápiz | Taza |
|---|---:|---:|---:|
| Celular | 5 | 1 | 0 |
| Lápiz | 1 | 4 | 0 |
| Taza | 0 | 0 | 12 |

## Interpretación

El modelo clasificó correctamente 21 de las 23 imágenes de validación. Los 2 errores fueron una imagen de celular clasificada como lápiz y una imagen de lápiz clasificada como celular. Las 12 imágenes de taza se clasificaron correctamente.

La exactitud es prometedora, pero debe interpretarse con cautela: el conjunto de validación es pequeño (23 imágenes) y las clases están desbalanceadas (29 imágenes de celular frente a 45 de cada una de las otras clases). Una evaluación con más imágenes independientes permitiría estimar mejor la capacidad de generalización.

## Observación sobre la descarga

Wikimedia Commons respondió con HTTP 429 durante las búsquedas de imágenes de celulares. Por eso se descargaron 29 imágenes de esa clase, en lugar de las 45 planeadas. El entrenamiento se completó con las 119 imágenes disponibles.

## Prueba interactiva

La celda para cargar cinco fotografías nuevas no se ejecutó en GitHub Actions, porque requiere interacción del usuario en Google Colab. No se reportan predicciones de esas cinco imágenes.
