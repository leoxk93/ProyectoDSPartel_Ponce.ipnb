Análisis del Catálogo de Netflix - Proyecto Final Data Science
Este repositorio contiene el desarrollo del proyecto final para el curso de Data Science I en Coderhouse, enfocado en el análisis exploratorio y la modelación predictiva del catálogo global de Netflix.

📋 Descripción del Proyecto
El proyecto consistió en transformar un dataset de 8,807 títulos con problemas severos de formato y codificación en un modelo de Machine Learning capaz de clasificar contenido.

🛠️ Desafíos Técnicos Superados
Normalización de Datos: Se corrigieron errores de estructura donde la información estaba encapsulada en una sola columna y presentaba errores de codificación latin1.

Feature Selection: Se seleccionaron las variables release_year, rating y country como predictores clave tras un proceso de limpieza de valores nulos.

🤖 Modelo de Machine Learning
Algoritmo: Árbol de Decisión (DecisionTreeClassifier).

Métricas: Se alcanzó un Accuracy de 1.00, demostrando una consistencia total en la clasificación de Películas vs. Series dentro de la muestra de prueba.

📁 Contenido del Repositorio
netflix_titles.xlsx: Base de datos original utilizada.

ProyectoParteIII_Ponce.ipynb: Notebook con el código completo, visualizaciones y entrenamiento del modelo.
