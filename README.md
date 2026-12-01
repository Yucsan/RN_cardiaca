# ❤️ Predicción de mortalidad cardíaca con una red neuronal

[English version](README.en.md)

Clasificación binaria sobre 299 historiales clínicos (298 tras descartar una fila con nulos). Lo más importante del proyecto es la **auditoría de los datos**.

## El hallazgo: fuga de información
`tension` y `fumador` determinan por completo `fallecimiento` en este dataset: cada una de sus categorías corresponde a un único resultado. Con ellas el modelo llegaba a un 100 % irreal, así que se eliminaron antes de entrenar.

![Correlaciones](images/correlaciones.png)

## Proceso
1. Unificación de valores inconsistentes (`Si`/`Sí`/`1`, `Hombre`/`Man`/`masculino`)
2. Detección y eliminación de variables con fuga
3. División estratificada 80/20 y `StandardScaler` ajustado solo con train
4. Red de una capa oculta de 24 neuronas (ReLU) y salida sigmoide, 289 parámetros
5. Pesos de clase para compensar el desbalanceo (32 % de fallecidos)
6. Umbral de 0,35 para dar prioridad al recall

## Resultados (60 pacientes)
| Umbral | Accuracy | Precisión (fallecido) | Recall (fallecido) |
|---|---|---|---|
| 0,50 | 76,7 % | – | – |
| 0,35 | 73,3 % | 0,57 | 0,68 |

Con el umbral de 0,35 se detectan 13 de los 19 fallecidos.

![Matriz de confusión](images/matriz_confusion_test.png)

## Limitaciones
- El conjunto de test también se usó en `EarlyStopping`, por lo que las métricas pueden ser optimistas.
- `seguimiento` (duración del seguimiento) puede no conocerse al hacer una predicción real.
- La muestra es pequeña. Es un proyecto educativo, **no una herramienta clínica**.

## Ejecución
El notebook está preparado para Google Colab: ejecútalo y sube `historial_clinico.csv` cuando lo pida.
