# Predicción de cancelación de clientes — Interconnect

**Proyecto final de Ciencia de Datos | TripleTen | 2026**

## Objetivo

Identificar patrones asociados a la cancelación de servicios de telecomunicaciones y comparar modelos de clasificación binaria para orientar posibles estrategias de retención.

## Datos y preparación

Cuatro tablas: contratos (7,043 registros), datos personales (7,043), internet (5,517) y teléfono (6,361). Se integraron por `customerID`, conservando todos los contratos. La variable objetivo `Churn` identifica cancelaciones históricas. Se utilizó una partición estratificada 60/20/20 para entrenamiento, validación y prueba.

## Modelos y resultados

Se compararon regresión logística, Random Forest y CatBoost. Se seleccionó regresión logística balanceada con `C=10` de acuerdo con el AUC-ROC de validación.

| Métrica final (prueba) | Resultado |
| --- | ---: |
| AUC-ROC | **0.8288** |
| Recall | **0.8102** |
| Precision | **0.5101** |
| Accuracy | **0.7431** |

Matriz de confusión de prueba: VN = 744, FP = 291, FN = 71, VP = 303.

## Alcance y limitaciones

Es un trabajo académico de análisis histórico, **no un modelo desplegado**. Antes de utilizarlo para predecir cancelaciones futuras se necesitaría una fecha de corte consistente, nuevas validaciones de fuga de información y evaluación temporal. La precisión implica un número importante de falsas alarmas.

[Consultar el notebook](notebooks/interconnect_customer_churn.ipynb). El archivo conserva el código y los resultados del proyecto, pero se retiraron de la copia pública los comentarios del revisor y las salidas almacenadas con filas individuales de clientes.

Los CSV originales proceden del entorno de aprendizaje de TripleTen y **no se distribuyen** en este repositorio. Para ejecutarlo localmente se requieren copias autorizadas de esos datos y adaptar las rutas originales.
