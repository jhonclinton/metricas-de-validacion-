# Modelos de Clustering Lineales y No Lineales: Análisis Comparativo y Métricas de Validación

Este repositorio contiene el desarrollo del Laboratorio de Aprendizaje No Supervisado. El objetivo principal es comprender, implementar y evaluar el comportamiento de arquitecturas de clustering de naturaleza lineal y no lineal aplicadas sobre conjuntos de datos con diferentes distribuciones geométricas y espaciales.

---

## 📌 Estructura del Repositorio
* `actividad_4 (1).ipynb`: Cuaderno de Jupyter (`Google Colab`) con el código fuente en Python, preprocesamiento, análisis de sensibilidad de hiperparámetros y visualización de fronteras de decisión.
* `README.md`: Documentación técnica del proyecto, análisis metodológico e interpretación de métricas de validación.

---

## 📊 1. Fundamento Matemático de las Métricas de Validación

El rendimiento de los algoritmos de clustering se evalúa mediante dos enfoques complementarios basados en la presencia o ausencia de etiquetas de referencia (*ground truth*):

### A. Métricas de Validación Externa (Conocimiento de la Clase Real)
Se emplean cuando el conjunto de datos cuenta con etiquetas preexistentes. Miden el grado de concordancia matemática entre la partición predicha por el modelo y las clases reales de la naturaleza.

1. **Adjusted Rand Index (ARI)**:
   * **Definición**: Evalúa todos los pares de elementos distribuidos en el dataset y calcula la proporción de decisiones correctas de agrupamiento (co-asignación), aplicando una corrección matemática por la probabilidad de aciertos al azar.
   * **Rango**: $[-1.0, 1.0]$. Un valor de $1.0$ representa una coincidencia geométrica idéntica; $0.0$ denota un comportamiento puramente aleatorio.
2. **V-Measure**:
   * **Definición**: Es la media armónica ponderada entre la **Homogeneidad** (cada clúster contiene observaciones de una sola clase real) y la **Completitud** (todos los miembros de una clase real están mapeados dentro del mismo clúster). Se fundamenta en la entropía de la información.
   * **Rango**: $[0.0, 1.0]$. Donde $1.0$ representa un acoplamiento perfecto de la información estructural.

### B. Métricas de Validación Interna (Evaluación Intrínseca del Espacio)
Se aplican de forma "ciega" frente a las etiquetas. Analizan únicamente las características geométricas intrínsecas del espacio de características escalado.

1. **Silhouette Score (Coeficiente de Silueta)**:
   * **Definición**: Cuantifica qué tan similar es un objeto a su propio clúster (**cohesión**) en comparación con otros clústeres contiguos (**separación**).
   * **Rango**: $[-1.0, 1.0]$. Valores cercanos a $1.0$ demuestran que los puntos están altamente compactados dentro de su grupo y aislados de agrupaciones vecinas.
2. **Davies-Bouldin Index (DBI)**:
   * **Definición**: Calcula la razón promedio de la dispersión interna de cada clúster frente a la separación euclidiana entre sus centros geométricos.
   * **Criterio**: **Menor es mejor**. Un valor más cercano a $0.0$ indica que los clústeres son altamente compactos y están óptimamente distanciados entre sí.
3. **Elbow Method (Método del Codo)**:
   * **Definición**: Herramienta analítica visual que grafica la Inercia o Suma de Cuadrados Intra-clúster (WCSS) frente al incremento del número de clústeres ($K$). El número óptimo se localiza en el punto de inflexión ("codo") donde la tasa de decremento de la inercia se desacelera.

---

## 🧬 2. Clasificación y Naturaleza Geométrica de los Modelos

En este laboratorio se analizan y contrastan tres arquitecturas fundamentales:

| Algoritmo | Naturaleza | Principio Operativo | Limitación Geométrica |
| :--- | :--- | :--- | :--- |
| **K-Means** | **Lineal / Convexa** | Basado en prototipos centrados. Minimiza la distancia euclidiana intra-clúster trazando diagramas de Voronoi. | Solo es capaz de trazar fronteras de decisión rectas e hiperplanos convexos. Asume clústeres esféricos. Falla ante formas curvas o entrelazadas. |
| **DBSCAN** | **No Lineal** | Basado en densidad local. Conecta puntos contiguos que superan un umbral de densidad en un radio determinado ($\epsilon$). | Altamente dependiente del ajuste fino de sus hiperparámetros. No puede capturar clústeres con densidades muy variables, pero se adapta a cualquier forma curva. |
| **Spectral Clustering**| **No Lineal** | Basado en Teoría de Grafos y Álgebra Lineal. Proyecta la conectividad local a un espacio de menor orden usando los autovectores de la matriz Laplaciana. | Requiere especificar el número de clústeres de antemano y es sensible a la calibración del kernel de afinidad (`gamma`). |

---

## 📈 3. Análisis de Comportamiento por Conjunto de Datos

### A. Dataset IRIS (Estructura Lineal / Mixta)
* **Comportamiento**: Presenta tres clases de flores, donde una de ellas es perfectamente separable de manera lineal, mientras que las otras dos muestran un ligero solapamiento en el espacio multidimensional.
* **Resultados**: **K-Means** logra un desempeño regular-alto debido a que los grupos tienen una tendencia convexa. **DBSCAN** aísla eficientemente la clase separable, pero requiere un ajuste preciso de `eps` para no fusionar las dos clases solapadas en un solo bloque o considerarlas ruido. **Spectral Clustering** segmenta adecuadamente la conectividad espectral del espacio multidimensional transformado.

### B. Dataset MOONS (Estructura No Lineal Entrelazada)
* **Comportamiento**: Consta de dos figuras curvas en forma de media luna entrelazadas con un nivel de ruido gaussiano añadido ($\sigma = 0.08$).
* **Resultados**: **K-Means** falla críticamente; debido a su incapacidad de curvar su frontera, corta las dos lunas transversalmente por la mitad para intentar crear sub-bloques esféricos. Por el contrario, **DBSCAN** (calibrado mediante el análisis de sensibilidad) y **Spectral Clustering** logran un **ARI y V-Measure de 1.0 perfectos**, adaptando sus fronteras a la trayectoria de densidad densidad-sinusoidal.
* **El fenómeno de la Silueta**: En este dataset, el Silhouette Score de los modelos perfectos (DBSCAN/Spectral) se mantiene moderadamente bajo (~0.38). Esto demuestra el **sesgo geométrico** de la métrica: la silueta evalúa distancias en línea recta hacia un centro, penalizando las "puntas" de las lunas por estar lejos de su centroide geométrico y cerca del lomo del grupo vecino, evidenciando que las métricas internas no son confiables ante distribuciones complejas.

### C. Dataset CIRCLES (Estructura No Lineal Concéntrica)
* **Comportamiento**: Consiste en un anillo circular interno envuelto concéntricamente por un anillo externo más grande.
* **Resultados**: **K-Means** colapsa por completo dividiendo el plano por la mitad con una línea recta (mezclando el círculo interno y externo en ambas mitades), ya que los centros geométricos de ambos anillos se localizan exactamente en el mismo punto de origen. **DBSCAN** y **Spectral Clustering** resuelven la concentricidad con precisión absoluta ($1.0$ en métricas externas), interpretando la continuidad interna de cada anillo como un componente conexo disjunto.

---

## 🛠️ Requisitos de Ejecución

Para clonar este repositorio y reproducir los experimentos, instale las siguientes dependencias esenciales en su entorno de Python:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
