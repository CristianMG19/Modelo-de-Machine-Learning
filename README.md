
# Imputación de datos hidrometeorológicos con Random Forest

## Datos del proyecto

**Materia:** Ciencia de Datos  
**Profesor:** Zuriel Dathan Mora Félix   

**Alumnos:**
- Yael Aram Lugo Ojeda
- Medina González Cristian Roberto

## Descripción

Este proyecto consiste en completar los valores faltantes de un conjunto de datos hidrometeorológicos mediante un modelo de Machine Learning. Se utiliza Random Forest junto con IterativeImputer para estimar los datos faltantes de precipitación, evaporación, temperatura máxima y temperatura mínima.

## Objetivo

Construir y evaluar un modelo que permita estimar los valores faltantes a partir de los datos disponibles, considerando las relaciones entre las variables meteorológicas y su comportamiento estacional.

## Metodología

1. Carga y exploración del conjunto de datos.
2. Identificación de valores faltantes.
3. Generación de variables temporales.
4. Construcción y entrenamiento del modelo.
5. Validación mediante el ocultamiento de datos conocidos.
6. Evaluación mediante las métricas MSE, RMSE, MAE y R².
7. Imputación de los valores faltantes.
8. Visualización y comparación de los resultados.

## Herramientas utilizadas

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Archivos del repositorio

- `LlenadoConRF_documentacion_basica.ipynb`: código del proyecto.
- `25001.txt`: conjunto de datos hidrometeorológicos.
- `README.md`: documentación general del proyecto.

## Instalación

Instalar las librerías necesarias mediante el siguiente comando:

```bash
pip install numpy pandas matplotlib scikit-learn notebook
```

## Ejecución

1. Clonar o descargar el repositorio.
2. Instalar las librerías necesarias.
3. Colocar el archivo de datos en la misma carpeta que el notebook.
4. Abrir el notebook en Jupyter Notebook o Visual Studio Code.
5. Ejecutar las celdas en orden.

## Resultados

El modelo estima los valores faltantes del conjunto de datos. Las métricas de evaluación y las gráficas generadas permiten analizar el desempeño del modelo y comparar el comportamiento de las variables antes y después de la imputación.
