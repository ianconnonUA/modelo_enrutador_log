# Modelo Enrutador (Segmentado) con 100% de Datos

Este repositorio contiene el pipeline de limpieza y el entrenamiento del **Modelo Enrutador (Segmentado por Tipo de Alojamiento)** utilizando el **100% de los datos** (sin submuestreo) del dataset de búsquedas de Despegar en Río de Janeiro.

## Estructura del Proyecto

* **`data/raw/`**: Carpeta donde deben colocarse los archivos CSV crudos (`Rio.csv` y `hoteles.csv`). Estos archivos están en el `.gitignore` debido a su gran tamaño y no se suben al repositorio.
* **`data/`**: Carpeta donde se guardarán los conjuntos de entrenamiento, validación y prueba procesados en formato `.rds`.
* **`models/`**: Carpeta donde se guardarán los modelos entrenados y los nombres de las columnas en formato `.model` y `.rds`.
* **`scripts/`**:
  * **`01_limpieza_y_seleccion.R`**: Script que realiza la carga de los CSVs crudos, la limpieza de datos, la agrupación de amenities por categoría conceptual y la partición disjunta de los conjuntos de datos utilizando el **100% de los registros**.
  * **`02_modelo_enrutador_log.R`**: Script que entrena 3 regresores XGBoost especializados e independientes para cada segmento de mercado (`Estandar`, `Lujo_Resort` y `Boutique_Informal`) utilizando una transformación de target logarítmica y evaluando finalmente sobre el conjunto de test ciego en dólares reales.
* **`amenities_descriptions.csv`**: Archivo de referencia para mapear e indexar las categorías conceptuales de las amenidades.

---

## Instrucciones para Ejecutar el Proyecto

Para entrenar y evaluar el modelo con el 100% de los datos:

1. **Descargar los datos crudos** y colocar los archivos `Rio.csv` y `hoteles.csv` dentro de la carpeta `data/raw/`.
2. **Ejecutar el script de limpieza:**
   Ejecuta el script `scripts/01_limpieza_y_seleccion.R` en R o RStudio para realizar el preprocesamiento de los datos y generar los conjuntos `train_data.rds`, `val_data.rds` y `test_data.rds` en la carpeta `data/`.
3. **Ejecutar el script de entrenamiento:**
   Ejecuta el script `scripts/02_modelo_enrutador_log.R` para entrenar los 3 modelos especializados XGBoost. Al finalizar, verás las métricas finales globales de RMSE y MAE calculadas sobre el conjunto de test.
4. **Modelos guardados:**
   Los modelos resultantes se guardarán en la carpeta `models/` listos para ser consumidos o desplegados.
