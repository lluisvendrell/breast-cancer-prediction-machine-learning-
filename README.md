# Predicción de cáncer de mama con Machine Learning

Proyecto de clasificación desarrollado en Python con el conjunto de datos **Breast Cancer Wisconsin (Diagnostic)**. El objetivo es explorar los datos y comparar modelos que clasifiquen los diagnósticos como benignos o malignos.

> **Aviso:** este proyecto tiene fines educativos. No es una herramienta médica ni debe utilizarse para diagnosticar o tomar decisiones clínicas.

## Objetivos

- Explorar y comprender el conjunto de datos.
- Limpiar y preparar las variables.
- Comparar distintos algoritmos de clasificación.
- Evaluar los modelos con métricas adecuadas para un problema con clases desbalanceadas.
- Analizar los errores de clasificación.
- Interpretar las predicciones mediante SHAP.

## Dataset

Se utiliza el dataset [Breast Cancer Wisconsin (Diagnostic)](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data), descargado desde el notebook mediante KaggleHub.

La variable objetivo es `diagnosis`:
- `B`: diagnóstico benigno.
- `M`: diagnóstico maligno.

El notebook elimina las columnas identificativas o vacías que no se utilizan en el modelado.

## Contenido del proyecto

- `Breast_Cancer_Prediction_v4.ipynb`: notebook con el análisis exploratorio, preprocesamiento, entrenamiento, evaluación e interpretabilidad.
- `requirements.txt`: dependencias de Python.

## Metodología

1. **Análisis exploratorio (EDA):** estructura, calidad, distribuciones y correlaciones.
2. **Preprocesamiento:** limpieza y codificación de la variable objetivo.
3. **Separación de datos:** partición estratificada de entrenamiento y prueba.
4. **Pipeline:** selección de variables de baja variabilidad y correlación, escalado y clasificación. Los pasos se ajustan dentro de la validación para evitar *data leakage*.
5. **Comparación de modelos:** DummyClassifier, Regresión Logística, Random Forest y Gradient Boosting.
6. **Validación y selección:** validación cruzada estratificada repetida y selección basada en F2.
7. **Evaluación final:** métricas en test, matriz de confusión, curvas ROC y Precision-Recall, calibración e intervalos bootstrap.
8. **Interpretabilidad:** análisis SHAP de las variables que utiliza el modelo.
9. **Exportación:** guardado del pipeline y del umbral de decisión con Joblib.

## Cómo ejecutar el proyecto

El notebook está preparado para ejecutarse en **Google Colab**:

1. Descarga o clona este repositorio.
2. Abre `Breast_Cancer_Prediction_v4.ipynb` en Google Colab.
3. Ejecuta las celdas en orden, desde el principio.
4. Cuando KaggleHub lo solicite, sigue las instrucciones de autenticación de Kaggle si fueran necesarias.

También puedes instalar las dependencias en un entorno local:

```bash
pip install -r requirements.txt
```

Después, abre el notebook con Jupyter o VS Code.

## Tecnologías

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · SHAP · Joblib · KaggleHub

## Estado

Proyecto académico en desarrollo. Los resultados y conclusiones deben completarse después de ejecutar el notebook. No se incluyen métricas de rendimiento predeterminadas porque dependen de la ejecución del experimento.

## Autora

Añade aquí tu nombre o enlace a tu perfil de GitHub/LinkedIn si quieres mostrarlo.
