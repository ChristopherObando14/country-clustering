# 🌍 Unsupervised Learning on Country Data

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> Segmentación de países mediante algoritmos de clustering no supervisado, aplicando K-Means, Clustering Aglomerativo, DBSCAN y Spectral Clustering sobre indicadores socioeconómicos globales.

---

## 📋 Tabla de Contenidos

- [Descripción del Proyecto](#-descripción-del-proyecto)
- [Dataset](#-dataset)
- [Metodología](#-metodología)
- [Resultados](#-resultados)
- [Estructura del Repositorio](#-estructura-del-repositorio)
- [Instalación y Uso](#-instalación-y-uso)
- [Tecnologías](#-tecnologías)
- [Autor](#-autor)

---

## 📌 Descripción del Proyecto

Este proyecto aplica técnicas de **aprendizaje no supervisado** para identificar grupos de países con perfiles socioeconómicos similares. A partir de variables como mortalidad infantil, PIB per cápita, esperanza de vida, inflación y comercio exterior, se construyen y comparan cuatro algoritmos de clustering con el objetivo de descubrir patrones ocultos en los datos.

**Objetivo principal:** Determinar cuál algoritmo de clustering segmenta de forma más coherente y útil a los 167 países del dataset, basándose en el coeficiente de silueta como métrica de evaluación.

---

## 📊 Dataset

| Campo | Detalle |
|---|---|
| **Fuente** | [Kaggle – Unsupervised Learning on Country Data](https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data) |
| **Registros** | 167 países |
| **Variables** | 9 indicadores socioeconómicos |
| **Valores nulos** | Ninguno |

### Variables del dataset

| Variable | Descripción |
|---|---|
| `child_mort` | Mortalidad infantil (por cada 1000 nacimientos) |
| `exports` | Exportaciones como % del PIB |
| `health` | Gasto en salud como % del PIB |
| `imports` | Importaciones como % del PIB |
| `income` | Ingreso neto per cápita |
| `inflation` | Tasa de inflación anual |
| `life_expec` | Esperanza de vida en años |
| `total_fer` | Tasa de fertilidad total |
| `gdpp` | PIB per cápita (USD) |

---

## 🔬 Metodología

### Parte 1 – Preprocesamiento

```
Carga de datos → Exploración → Detección de outliers → Normalización → Análisis de correlaciones
```

1. **Exploración inicial** – Revisión de estructura, tipos de datos y valores nulos.
2. **Visualización de distribuciones** – Histogramas con KDE para detectar asimetría y multimodalidad.
3. **Normalización** – `StandardScaler` para centrar cada variable (μ=0, σ=1).
4. **Detección de outliers** – Boxplots post-normalización; se decide conservarlos dado el tamaño del dataset (n=167).
5. **Matriz de correlación** – Heatmap para identificar multicolinealidad entre variables.

### Parte 2 – Clustering

Se evaluaron **4 algoritmos** con coeficiente de silueta como métrica principal:

| Algoritmo | Parámetro óptimo | Silhouette |
|---|---|---|
| **K-Means** | k = 5 | 0.309 |
| **Aglomerativo** | k = 2, linkage = average | 0.630 |
| **DBSCAN** | eps = 0.7, min_samples = 4 | — |
| **Spectral** | k = 2 | 0.299 |

---

## 📈 Resultados

### 🏆 Mejor modelo: Clustering Aglomerativo (k=2, linkage=average)
- Coeficiente de silueta de **0.63**, el más alto entre los cuatro métodos.
- Identifica claramente dos grupos: países con perfiles excepcionales (outliers globales) vs. el resto del mundo.

### Perfiles K-Means (k=5)
- **Cluster 0** – Países altamente globalizados: exportaciones e importaciones ~5σ sobre la media, ingresos y PIB per cápita elevados.
- **Cluster 1** – Países en desarrollo: alta mortalidad infantil, alta fertilidad, bajos ingresos.
- **Cluster 2** – Economías emergentes con indicadores de salud intermedios.
- **Cluster 3** – Países con inflación extrema o inestabilidad económica.
- **Cluster 4** – Naciones con perfil equilibrado y comercio moderado.

### DBSCAN
- Identifica dos núcleos densos más un grupo de "ruido", útil para detectar outliers geopolíticos.
- Alta sensibilidad a los parámetros `eps` y `min_samples`.

---

## 📁 Estructura del Repositorio

```
country-clustering/
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb   # Limpieza, EDA y normalización
│   └── 02_clustering_analysis.ipynb  # K-Means, Aglomerativo, DBSCAN, Spectral
│
├── data/
│   └── country_data_preprocessed.csv # Dataset normalizado (generado por notebook 1)
│
├── requirements.txt                  # Dependencias del proyecto
├── .gitignore                        # Archivos excluidos del control de versiones
└── README.md                         # Este archivo
```

---

## ⚙️ Instalación y Uso

### 1. Clonar el repositorio

```bash
git clone https://github.com/ChristopherObando14/country-clustering.git
cd country-clustering
```

### 2. Crear entorno virtual e instalar dependencias

```bash
python -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Ejecutar los notebooks en orden

```bash
jupyter notebook
```

> ⚠️ Ejecutar primero `01_data_preprocessing.ipynb`, ya que genera el archivo `country_data_preprocessed.csv` que necesita el segundo notebook.

---

## 🛠 Tecnologías

| Librería | Uso |
|---|---|
| `pandas` | Manipulación de datos |
| `numpy` | Operaciones numéricas |
| `matplotlib` / `seaborn` | Visualización |
| `scikit-learn` | Modelos de clustering y métricas |
| `kagglehub` | Descarga del dataset |

---

## 👤 Autor

**Christopher Andres Obando Rivera**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/christopher-obando-rivera/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat&logo=github)](https://github.com/ChristopherObando14)

