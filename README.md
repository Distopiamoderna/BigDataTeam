# Notebooks — Egresos hospitalarios en México (2024–2025)

En esta carpeta están los notebooks de Python con los que se procesaron los datos públicos de la DGIS (2024 y 2025) y se generaron los resultados de los capítulos 4 y 5 del proyecto.

Los archivos están numerados en el mismo orden en que aparecen en el reporte.

## Orden de ejecución y contenido

1. **`01_eda.ipynb`**  
   Carga e integración de los CSV originales de 2024 y 2025 (5.24 millones de registros), paso a formato Parquet y consultas con DuckDB. Incluye la revisión de calidad, manejo de códigos especiales (999, 99, 0), separación entre hospitalización ordinaria y corta estancia, y el análisis descriptivo por edad, sexo, diagnósticos CIE-10 y concentración por unidad médica.

2. **`02_modelado_variables_y_relaciones.ipynb`**  
   Filtrado de la población de modelado (hospitalización ordinaria entre 1 y 365 días), separación de variables disponibles al ingreso frente a variables de egreso para evitar fuga de datos, análisis de sensibilidad sobre la edad en menores de un año y cálculo de asociación entre variables (omega cuadrada ajustada).

3. **`03_modelado_preparacion_y_lineas_base.ipynb`**  
   Configuración de la validación temporal en bloques sobre los datos de 2024 y cálculo de los modelos de referencia: mediana global, mediana por diagnóstico y GLM Gamma.

4. **`04_modelado_modelos_avanzados.ipynb`**  
   Entrenamiento, ajuste de hiperparámetros y comparación de Random Forest y LightGBM (tanto para estimar la mediana como la media con objetivo Gamma), evaluados con MAE, RMSE, MAE logarítmico y sesgo por segmento de pacientes.

5. **`05_modelado_estancia_prolongada_interpretacion.ipynb`**  
   Modelo binario para estimar la probabilidad de que un ingreso supere el percentil 90 (P90) de su diagnóstico (AUC-ROC, AUC-PR y Brier score), junto con el análisis de importancia por permutación y valores SHAP.

6. **`06_inferencia_estancia_diagnosticos.ipynb`**  
   Estimación de medianas e intervalos de confianza al 95 % vía bootstrap para diagnósticos con al menos 500 egresos, pruebas de Kruskal-Wallis con tamaño del efecto y comparación de estancias entre 2024 y 2025.

7. **`07_movilidad_catclues_y_flujos.ipynb`**  
   Cruce de la base de egresos con el catálogo CATCLUES para identificar la entidad donde se brindó la atención y construir la matriz origen-destino de flujos interestatales.

8. **`08_movilidad_nivel_atencion_y_factores.ipynb`**  
   Desglose de la movilidad por nivel de atención hospitalaria (primero, segundo y tercer nivel) y modelo de regresión logística (odds ratios) para identificar qué entidades y diagnósticos concentran la atención fuera del estado de residencia.

Para crearlo y recuperar la carpeta `notebooks` al mismo tiempo: en la raíz de GitHub ve a **Add file** > **Create new file**, escribe `notebooks/README.md` en el campo de nombre, pega el texto y haz **Commit changes**. Después entras a `notebooks` y subes los 8 archivos `.ipynb`.
