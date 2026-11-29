# 🛡️ SOC Incident Intelligence & Operational Analytics Dashboard

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/marisolriveraslrzn/NOMBRE_DE_TU_REPO/blob/main/SOC_Incident_Dashboard.ipynb)

---

## 📌 Resumen Ejecutivo

En un **Centro de Operaciones de Seguridad (SOC)**, la visibilidad temprana de las amenazas y los tiempos de respuesta determinan el impacto real de un incidente. Este proyecto implementa un **pipeline de datos end-to-end** que simula la operación diaria de un equipo Blue Team: desde la generación y almacenamiento estructurado de eventos de seguridad en una base de datos relacional (**SQLite**), hasta la visualización de KPIs ejecutivos en **Power BI** y la auditoría de rendimiento de consultas.

### 🎯 Problema Operativo Resuelto
Los equipos de ciberseguridad generan miles de alertas diariamente (*alert fatigue*). Sin un sistema analítico consolidado, resulta complejo:
* Priorizar incidentes *Críticos* y *Altos* frente al ruido operativo cotidiano.
* Auditar la carga de trabajo y eficiencia de cierre entre analistas de nivel L1 y L2.
* Detectar patrones geográficos y picos temporales según el vector de ataque.
* Reducir cuellos de botella y optimizar el **MTTR (Mean Time To Resolve)**.

---

## 🖼️ Vista Previa del Dashboard

![Dashboard SOC Preview](dashboard_preview.png)

---

## 🏗️ Arquitectura del Pipeline de Datos

El flujo técnico está dividido en tres capas desacopladas:

| Capa | Herramienta | Descripción Técnica y Lógica de Negocio |
| :--- | :--- | :--- |
| **1. Ingesta y Simulación** | `Python` (`random`, `pandas`, `datetime`) | Generación reproducible (`seed=42`) de 120 incidentes sintéticos con correlación geográfica por vector de ataque, distribución ponderada de severidad (30% Baja, 40% Media, 20% Alta, 10% Crítica) y SLAs diferenciados. |
| **2. Persistencia y Auditoría** | `SQLite` & `SQL` | Creación de la tabla relacional `incidentes` y ejecución de consultas analíticas (`GROUP BY`, `CASE WHEN`, promedios) para validar indicadores antes de la exportación. |
| **3. Inteligencia Visual (BI)** | `Power BI Desktop` | Conexión al dataset limpio (`incidentes_powerbi.csv`), modelado geoespacial (latitud/longitud), plantilla reutilizable (`.pbit`) y auditoría de tiempos de carga (`PowerBIPerformanceData.json`). |

---

## 📂 Estructura del Repositorio

```text
├── 📄 README.md                     # Documentación técnica del proyecto
├── 📓 SOC_Incident_Dashboard.ipynb  # Notebook de Python + SQL (ejecutable en Colab)
├── 📊 incidentes_powerbi.csv        # Dataset exportado y limpio para visualización
├── 📐 dashboard_soc_incidentes.pbit # Plantilla (Template) de Power BI Desktop
├── ⚡ PowerBIPerformanceData.json   # Métricas de rendimiento del Analizador de Power BI
└── 🖼️ dashboard_preview.png         # Captura en alta resolución del tablero final
