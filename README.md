# 🐕 Animal Bites EDA - Análisis de Mordidas de Animales con Pruebas de Rabia

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.1.4-green.svg)](https://pandas.pydata.org/)

Análisis Exploratorio de Datos (EDA) completo del dataset de mordidas de animales de Louisville, Kentucky, que incluye información sobre pruebas de rabia, vacunación, especies y patrones temporales (1985-2017).

![Dashboard Preview](outputs/eda_visualizations.png)

## 📋 Tabla de Contenidos

- [Descripción](#-descripción)
- [Dataset](#-dataset)
- [Instalación](#-instalación)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Uso](#-uso)
- [Resultados Principales](#-resultados-principales)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Visualizaciones](#-visualizaciones)
- [Contribuciones](#-contribuciones)

## 📖 Descripción

Este proyecto realiza un análisis exploratorio exhaustivo de **9,003 registros** de mordidas de animales registrados entre 1985 y 2017 en Louisville, Kentucky. El análisis incluye:

- ✅ **Limpieza y preparación de datos** (manejo de nulos, duplicados, outliers)
- 📊 **Análisis estadístico descriptivo** completo
- 📈 **15+ visualizaciones interactivas**
- 🔍 **Detección de outliers** y valores anómalos
- 🧪 **Análisis de resultados de pruebas de rabia**
- 📅 **Análisis de patrones temporales** y estacionalidad
- 🗺️ **Análisis geográfico** por código postal
- 📑 **Reporte PDF profesional**

## 📦 Dataset

**Fuente:** [Kaggle - Animal Bites Dataset](https://www.kaggle.com/datasets/rtatman/animal-bites)

**Características:**
- 📊 **9,003 registros** originales → **8,604 registros limpios**
- 📅 **Período:** 1985-2017 (análisis enfocado en 2009-2017)
- 📍 **Ubicación:** Louisville, Kentucky, USA
- 🔬 **Incluye:** Pruebas de rabia, vacunación, especies, ubicación

### Variables Principales

| Columna | Descripción | Tipo | Nulos |
|---------|-------------|------|-------|
| `bite_date` | Fecha del incidente | datetime | 3.5% |
| `SpeciesIDDesc` | Especie del animal (DOG, CAT, BAT, etc.) | categórica | 1.3% |
| `BreedIDDesc` | Raza del animal | categórica | 58.2% |
| `GenderIDDesc` | Género del animal | categórica | 28.1% |
| `vaccination_yrs` | Años desde última vacunación | numérica | 58.5% |
| `victim_zip` | Código postal de la víctima | categórica | 20.4% |
| `WhereBittenIDDesc` | Ubicación de la mordida (BODY/HEAD) | categórica | 6.8% |
| `ResultsIDDesc` | Resultado prueba de rabia | categórica | 82.9% |

## 🚀 Instalación

### Requisitos Previos

- Python 3.8 o superior
- pip (gestor de paquetes)
- Git

### Paso 1: Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/animal-bites-eda.git
cd animal-bites-eda
```

### Paso 2: Crear y Activar Entorno Virtual

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Paso 3: Instalar Dependencias

```bash
pip install -r requirements.txt
```

### Paso 4: Descargar el Dataset

1. Descarga el dataset original desde [Kaggle](https://www.kaggle.com/datasets/rtatman/animal-bites)
2. Coloca `Health_AnimalBites.csv` en la carpeta `dataset/`

**Alternativamente**, usa el dataset limpio ya incluido:
- `dataset/processed/Health_AnimalBites_CLEAN.csv`

## 📁 Estructura del Proyecto

```
animal-bites-eda/
│
├── dataset/
│   ├──── Health_AnimalBites.csv                 # Dataset original (no incluido en repo)
│   └── processed/
│       └── Health_AnimalBites_CLEAN.csv         # Dataset limpio
│
├── notebooks/
│   └── EDA_AnimalBites.ipynb                    # Jupyter Notebook interactivo
│
├── report/
│   └── EDA_AnimalBites_Report.pdf               # Reporte ejecutivo en PDF
│
├── outputs/
│   └── eda_visualizations.png                   # Visualizaciones de los graficos
│
├── requirements.txt                              # Dependencias del proyecto
├── .gitignore                                    # Archivos ignorados
├── README.md                                     # Este archivo
```

## 💻 Uso

### Opción 1: Jupyter Notebook (⭐ Recomendado)

```bash
# Activar entorno virtual
source venv/Scripts/activate  # o venv\Scripts\activate en Windows

# Abrir: notebooks/EDA_AnimalBites.ipynb
```

El notebook incluye:
- 📊 Exploración paso a paso
- 🎨 Visualizaciones
- 🧹 Proceso de limpieza documentado
- 📈 Análisis estadístico detallado

### Opción 2: Revisar Reporte PDF

Abre directamente: `outputs/EDA_AnimalBites_Report.pdf`

## 📊 Resultados Principales

### 🔑 Hallazgos Clave

#### Distribución de Especies
| Especie | Casos | Porcentaje |
|---------|-------|------------|
| 🐕 Perros | 7,029 | 79.1% |
| 🐱 Gatos | 1,568 | 17.4% |
| 🦇 Murciélagos | 237 | 2.6% |
| 🦝 Mapaches | 27 | 0.3% |
| 🐴 Otros | 24 | 0.3% |

#### Top 5 Razas Identificadas
1. **Pit Bull** - 29.3% (1,102 casos)
2. **Pastor Alemán** - 8.7% (327 casos)
3. **Labrador Retriever** - 6.7% (253 casos)
4. **Boxer** - 4.8% (181 casos)
5. **Chihuahua** - 4.4% (165 casos)

#### 🔬 Análisis de Rabia

| Resultado | Casos | Porcentaje |
|-----------|-------|------------|
| No testeado | 7,460 | 82.9% |
| UNKNOWN | 1,240 | 13.8% |
| NEGATIVE | 299 | 3.3% |
| **POSITIVE** | **4** | **0.04%** |

#### ⚠️ HALLAZGO CRÍTICO: Murciélagos
Los murciélagos presentan la **tasa más alta de rabia positiva**:
- 3 casos positivos de 180 testeados = **1.67%**
- 🚨 **Requiere protocolos especiales de manejo**

#### 📅 Estacionalidad

**Pico de incidentes:** Primavera-Verano

| Mes | Casos | Categoría |
|-----|-------|-----------|
| Mayo | 945 | 🔴 Muy Alto |
| Junio | 920 | 🔴 Muy Alto |
| Julio | 894 | 🟠 Alto |
| Abril | 847 | 🟠 Alto |
| Agosto | 860 | 🟠 Alto |

**60% de los incidentes ocurren entre marzo-agosto**

#### 🗺️ Top Zonas Geográficas

| Código Postal | Casos |
|---------------|-------|
| 40272 | 376 |
| 40291 | 368 |
| 40216 | 362 |
| 40215 | 356 |
| 40214 | 348 |

### 📊 Calidad de Datos

| Métrica | Valor Original | Después de Limpieza |
|---------|----------------|---------------------|
| Total registros | 9,003 | 8,604 |
| Valores nulos | 40.4% | <5% |
| Duplicados | 49 | 0 |
| Fechas inválidas | ~50 | 0 |
| Período | 1985-2017 | 2009-2017 |

## 🎨 Visualizaciones

El proyecto genera **9 visualizaciones** 

**Ver todas las visualizaciones:** `outputs/eda_visualizations.png`

## 🔍 Preguntas de Investigación Propuestas

1. **¿La vacunación reduce el riesgo de rabia?**
   - Análisis: Solo 2 animales vacunados dieron negativo vs 297 no vacunados

2. **¿Existen patrones geográficos?**
   - Ciertos códigos postales concentran >4% de casos

3. **¿Sesgo de reporte en razas?**
   - Pit Bulls: ¿incidencia real o sobre-reporte?

4. **¿Influencia climática en estacionalidad?**
   - Correlación con temperaturas de Louisville

5. **¿Predicción de brotes?**
   - Modelos de series temporales para forecasting

## 🤝 Contribuciones

Las contribuciones son bienvenidas! Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### Ideas para Contribuir

- 🗺️ Análisis geoespacial con mapas interactivos
- 🤖 Modelos de ML para predicción de rabia
- 📊 Dashboards adicionales (Tableau, Streamlit)
- 📈 Análisis de series temporales (ARIMA, Prophet)
- 🌐 API REST para consultas
- 🔍 Tests unitarios

## 👤 Autor

**Raúl Machaca**  
- GitHub: [@RaulCtm](https://github.com/RaulCtm)  
- LinkedIn: [Raúl Machaca](https://www.linkedin.com/in/raulmachaca/)

## 🙏 Agradecimientos

- Dataset original: [Kaggle - Animal Bites](https://www.kaggle.com/datasets/rtatman/animal-bites)
- Louisville Metro Health Department
- Comunidad de Data Science

## 📚 Referencias

- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Seaborn Gallery](https://seaborn.pydata.org/examples/index.html)

---

⭐ Si este proyecto te fue útil, por favor dale una estrella!

**Keywords:** #DataScience #EDA #Python #Pandas #DataVisualization #AnimalBites #PublicHealth #Rabies #DataAnalysis