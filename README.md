# ConnectaTel – Análisis de clientes

## Objetivo del proyecto
Evaluar el comportamiento de los clientes de ConnectaTel (datos hasta 2024) para limpiar los datos, detectar uso atípico, crear segmentos de clientes y proponer mejoras a los planes.

## Datasets utilizados
1. plans.csv: planes actuales (precio, minutos, GB y mensajes incluidos).
2. users_latam.csv: clientes (edad, ciudad, fecha de registro, plan, churn).
3. usage.csv: uso real (llamadas y mensajes).

## Etapas del análisis
1. Carga y exploración de los datos.
2. Calidad de datos:nulos, sentinels y fechas imposibles.
3. Limpieza de los datos.
4. Resumen de uso por usuario.
5. Distribuciones y outliers.
6.Segmentación por edad y nivel de uso.
7. Insight ejecutivo y recomendaciones.

## Cómo ejecutar el notebook
Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Wyswe47KADmpz5bj7C_f_U7hYF-gkT1P?usp=sharing)

O:

1. Abre el archivo `.ipynb` en GitHub
2. Haz clic en **Open in Colab**

## 📘 Cómo reproducir el análisis

1. Abre `telecom-analysis.ipynb`
2. Ejecuta las celdas en orden
3. El notebook carga automáticamente el dataset desde `/data/` o desde un enlace público (según corresponda)

## Guía de reproducción
1. Guía de reproducción
2. Abre el notebook.
3. Revisa que las rutas de los CSV sean correctas.
4. Ejecuta las celdas en orden, de arriba hacia abajo.
