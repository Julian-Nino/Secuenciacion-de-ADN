# Simulación de un Modelo Oculto de Markov (HMM) para ADN

Este proyecto contiene un notebook de Jupyter (`index.ipynb`) que simula un Modelo Oculto de Markov (HMM) aplicado a la generación de secuencias de ADN. La simulación modela tres estados ocultos biológicos:

- Codificante
- No codificante
- Reguladora

Y las observaciones visibles son los cuatro nucleótidos:

- Adenina (A)
- Timina (T)
- Guanina (G)
- Citosina (C)

## 📌 Objetivo

El notebook explica y visualiza cómo una cadena de ADN observable puede ser generada por un proceso oculto que cambia entre regiones con distintas funciones biológicas. La idea principal es mostrar la relación entre:

- estados ocultos (función biológica)
- matriz de transición de estados
- matriz de emisión de nucleótidos
- secuencia observable resultante

## 🧪 Qué incluye el proyecto

- Planteamiento del problema y justificación biológica
- Definición y explicación de las matrices del HMM:
  - Probabilidades iniciales (`π`)
  - Matriz de transición (`A`)
  - Matriz de emisión (`B`)
- Código Python para simular el HMM
- Panel interactivo con `ipywidgets` para modificar probabilidades y ejecutar la simulación
- Visualizaciones de:
  - la matriz de transición
  - el contenido GC de la secuencia
  - la secuencia de estados ocultos generada
- Análisis y conclusiones sobre el comportamiento del modelo

## 🚀 Requisitos

Para ejecutar el notebook, necesitarás un entorno con Python y las siguientes librerías:

- `numpy`
- `matplotlib`
- `seaborn`
- `ipywidgets`

## ▶️ Cómo ejecutar

1. Abre el notebook `index.ipynb` en Jupyter Notebook o JupyterLab.
2. Ejecuta las celdas en orden.
3. En la sección interactiva, ajusta las matrices de transición y emisión.
4. Haz clic en **"Ejecutar Simulación"** para observar los resultados.

## 💡 Uso principal

El notebook permite:

- experimentar con diferentes probabilidades de transición entre estados
- visualizar cómo cambian las regiones codificantes, no codificantes y reguladoras
- observar cómo se traduce un modelo oculto en una secuencia visible de nucleótidos

## 📂 Archivos

- `index.ipynb`: notebook principal con la simulación, visualización y análisis.

## 📝 Conclusión

Este proyecto es una herramienta didáctica para entender cómo un HMM puede aplicarse a la bioinformática y a la interpretación de secuencias de ADN. Permite explorar el concepto de estados ocultos y observaciones, así como ver cómo los parámetros del modelo afectan los resultados.
