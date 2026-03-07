# 📊 Telecom X — Análisis de Evasión de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Notebook-Google%20Colab-orange?logo=googlecolab)
![Status](https://img.shields.io/badge/Status-Completo-brightgreen)
![Alura](https://img.shields.io/badge/Challenge-Alura%20LATAM-blueviolet)

---

## 📌 Descripción del Proyecto

Este proyecto forma parte del **Challenge de Data Science de Alura LATAM**, y tiene como objetivo analizar el comportamiento de los clientes de **Telecom X** para identificar los factores que influyen en la **evasión de clientes (churn)** — es decir, cuando un cliente cancela o abandona el servicio.

El análisis busca responder la pregunta:  
> **¿Por qué los clientes se van, y qué características los distinguen de quienes se quedan?**

---

## 🗂️ Estructura del Notebook

El análisis está organizado en 4 secciones principales:

| Sección | Descripción |
|--------|-------------|
| 📌 **Extracción** | Carga del dataset en formato JSON anidado desde el repositorio oficial de Alura |
| 🔧 **Transformación** | Limpieza, corrección de tipos, tratamiento de nulos y creación de nuevas variables |
| 📊 **Carga y Análisis** | Análisis exploratorio de datos (EDA) con visualizaciones por segmento |
| 📄 **Informe Final** | Hallazgos clave, tablas de churn por variable y conclusiones accionables |

---

## 📁 Dataset

- **Fuente:** [Repositorio oficial Alura LATAM](https://github.com/alura-cursos/challenge2-data-science-LATAM)
- **Formato:** JSON anidado (`TelecomX_Data.json`)
- **Total de registros:** 7,267 clientes
- **Registros para análisis:** 7,032 (tras limpieza)
- **Clientes sin etiqueta (para predecir):** 224
- **Variable objetivo:** `Churn` (Yes / No)

### Columnas del dataset

| Categoría | Variables |
|----------|-----------|
| **Cliente** | `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure` |
| **Teléfono** | `PhoneService`, `MultipleLines` |
| **Internet** | `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| **Cuenta** | `Contract`, `PaperlessBilling`, `PaymentMethod`, `Monthly`, `Total`, `Daily_Charges` |

---

## 🔧 Tecnologías Utilizadas

- **Lenguaje:** Python 3
- **Entorno:** Google Colab
- **Librerías:**

```python
pandas       # Manipulación de datos
numpy        # Operaciones numéricas
matplotlib   # Visualización
seaborn      # Visualización estadística
