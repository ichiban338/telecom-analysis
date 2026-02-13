# 📊 Análisis ConnectaTel - Comportamiento de Clientes en Telecomunicaciones

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

---

## 🎯 **Objetivo del Proyecto**

Este proyecto analiza el comportamiento de uso de clientes de **ConnectaTel**, una empresa de telecomunicaciones con operaciones en **México y Colombia**, durante el año 2024.

### **Objetivos principales:**

1. **Identificar patrones de uso** de llamadas y mensajes por diferentes segmentos de clientes
2. **Detectar comportamientos atípicos** que puedan indicar fraude, errores de registro o usuarios VIP
3. **Comprender cómo varía el uso** según edad y tipo de plan contratado
4. **Generar insights accionables** para optimizar la oferta comercial y diseñar nuevos planes

### **Resultados esperados:**

- Segmentación clara de clientes por edad y nivel de uso
- Identificación de oportunidades de upselling y retención
- Recomendaciones específicas para mejorar la satisfacción del cliente
- Propuestas de nuevos planes basados en datos reales

---

## 📂 **Datasets Utilizados**

El análisis utiliza **3 fuentes de datos** complementarias:

### **1. `plans.csv` - Catálogo de Planes**
Información sobre los planes disponibles y sus características.

| Columna | Tipo | Descripción | Ejemplo |
|---------|------|-------------|---------|
| `plan_name` | string | Nombre del plan | "Surf", "Ultimate" |
| `usd_monthly_pay` | float | Precio mensual en USD | 25.00 |
| `minutes_included` | int | Minutos de voz incluidos | 500 |
| `messages_included` | int | Mensajes SMS incluidos | 50 |
| `mb_per_month_included` | int | Megabytes de datos incluidos | 15728 (≈15GB) |
| `usd_per_minute` | float | Costo por minuto adicional | 0.03 |
| `usd_per_message` | float | Costo por mensaje adicional | 0.03 |
| `usd_per_gb` | float | Costo por GB adicional | 10.00 |

**Registros:** 2 planes

---

### **2. `users_latam.csv` - Información de Clientes**
Datos personales y de registro de cada usuario.

| Columna | Tipo | Descripción | Ejemplo |
|---------|------|-------------|---------|
| `user_id` | int | Identificador único del usuario | 1001 |
| `first_name` | string | Nombre del cliente | "Juan" |
| `last_name` | string | Apellido del cliente | "García" |
| `age` | int | Edad del cliente | 35 |
| `reg_date` | date | Fecha de registro | "2023-05-12" |
| `churn_date` | date | Fecha de cancelación (si aplica) | "2024-08-20" |
| `city` | string | Ciudad de residencia | "Ciudad de México" |
| `plan` | string | Plan contratado | "Surf" |

**Registros:** ~5,000 usuarios  
**Periodo:** 2015-2024

---

### **3. `usage.csv` - Detalle de Uso**
Registro de todas las llamadas y mensajes realizados.

| Columna | Tipo | Descripción | Ejemplo |
|---------|------|-------------|---------|
| `id` | int | Identificador de la transacción | 50001 |
| `user_id` | int | ID del usuario (FK a users) | 1001 |
| `call_date` | date | Fecha de la actividad | "2024-03-15" |
| `duration` | float | Duración en minutos (solo llamadas) | 12.5 |
| `message_date` | date | Fecha del mensaje | "2024-03-15" |
| `message_length` | int | Longitud del mensaje en caracteres | 45 |

**Registros:** ~20,000 transacciones  
**Tipos:** Llamadas (type="call") y Mensajes (type="text")  
**Periodo:** 2024

**Nota importante:** `duration` es nulo cuando `type="text"`, y `length` es nulo cuando `type="call"`. Esto es un comportamiento esperado y válido.

---

## 🔄 **Etapas del Análisis Realizadas**

El análisis sigue una metodología estructurada en **8 pasos**:

### **Paso 1: 📥 Cargar y Explorar**
- Importación de librerías (`pandas`, `numpy`, `seaborn`, `matplotlib`)
- Carga de los 3 archivos CSV
- Exploración inicial con `.head()`, `.info()`, `.shape`
- Identificación de tipos de datos y estructura

### **Paso 2: 🔍 Identificación de Problemas de Calidad**
- **Valores nulos:** Conteo y proporción por columna
- **Sentinels:** Detección de valores centinela (-999, "?")
- **Fechas inválidas:** Identificación de años fuera de rango (<2015, >2024)
- **Resumen estadístico:** `.describe()` para detectar anomalías

### **Paso 3: 🧹 Limpieza Básica de Datos**
- Reemplazo de sentinels:
  - `age = -999` → reemplazado por mediana
  - `city = "?"` → marcado como `pd.NA`
- Conversión de fechas a tipo `datetime`
- Marcado de fechas imposibles como `pd.NaT`
- Validación de nulos estructurales en `usage`

### **Paso 4: 📊 Summary Statistics de Uso por Usuario**
- **Agrupación:** Consolidar `usage` por `user_id`
  - Total de mensajes por usuario
  - Total de llamadas por usuario
  - Total de minutos de llamada
- **Join:** Combinar con datos de `users` para crear `user_profile`
- **Estadísticas descriptivas:** Media, mediana, min, max, percentiles
- **Análisis categórico:** Distribución de planes

### **Paso 5: 📉 Visualización de Distribuciones y Outliers**
- **Histogramas:** Distribución de edad, mensajes, llamadas, minutos
  - Identificación de sesgo (skewness)
  - Detección visual de outliers
- **Boxplots:** Visualización de valores atípicos
  - Por columna: age, cant_mensajes, cant_llamadas, cant_minutos_llamada
- **Método IQR:** Cálculo de límites superior e inferior
  - Decisión: ¿mantener o eliminar outliers?

### **Paso 6: 👥 Segmentación de Clientes**
- **Segmentación por Uso:**
  - Bajo uso: <5 llamadas Y <5 mensajes
  - Uso medio: 5-10 llamadas Y 5-10 mensajes
  - Alto uso: >10 llamadas O >10 mensajes
- **Segmentación por Edad:**
  - Joven: <30 años
  - Adulto: 30-59 años
  - Adulto Mayor: 60+ años
- **Visualización:** Countplots por segmento
- **Análisis cruzado:** Segmento vs Plan

### **Paso 7: 💡 Insight Ejecutivo para Stakeholders**
- Resumen de problemas de calidad de datos
- Comportamiento por segmento de edad
- Comportamiento por nivel de uso
- Patrones críticos identificados
- Recomendaciones accionables (corto, mediano, largo plazo)
- Proyección de impacto financiero

### **Paso 8: 🚀 Publicación en GitHub**
- Preparación del notebook final
- Creación de README completo
- Documentación de reproducibilidad

---

## 🖥️ **Cómo Ejecutar el Notebook**

Tienes **3 opciones** para ejecutar el análisis:

---

### **Opción 1: Google Colab (Recomendado - No requiere instalación)**

1. **Abre el notebook en Google Colab:**
   
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ichiban338/connectatel-analysis/blob/main/S7_ConnectaTel_Analysis.ipynb)

2. **Sube los datasets:**
   - Click en el ícono de carpeta 📁 en el panel izquierdo
   - Click en "Upload to session storage"
   - Sube los 3 archivos CSV: `plans.csv`, `users_latam.csv`, `usage.csv`

3. **Ejecuta todas las celdas:**
   - Menú: `Runtime` → `Run all`
   - O presiona `Ctrl + F9` (Windows) / `Cmd + F9` (Mac)

4. **Visualiza los resultados:**
   - Los gráficos se mostrarán inline
   - Los insights ejecutivos aparecerán en markdown

**Ventajas:** 
- ✅ No requiere instalación local
- ✅ Funciona en cualquier navegador
- ✅ GPU gratis disponible (no necesaria para este proyecto)

---

### **Opción 2: Jupyter Notebook Local**

1. **Clona el repositorio:**
```bash
   git clone https://github.com/ichiban338/connectatel-analysis.git
   cd connectatel-analysis
```

2. **Crea un entorno virtual (recomendado):**
```bash
   python -m venv venv
   
   # En Windows:
   venv\Scripts\activate
   
   # En Mac/Linux:
   source venv/bin/activate
```

3. **Instala las dependencias:**
```bash
   pip install -r requirements.txt
```

4. **Asegúrate de que los datasets están en la carpeta correcta:**
```
   connectatel-analysis/
   ├── data/
   │   ├── plans.csv
   │   ├── users_latam.csv
   │   └── usage.csv
   └── notebooks/
       └── S7_ConnectaTel_Analysis.ipynb
```

5. **Inicia Jupyter Notebook:**
```bash
   jupyter notebook
```

6. **Abre el notebook:**
   - En el navegador que se abre, navega a `notebooks/S7_ConnectaTel_Analysis.ipynb`
   - Click para abrir

7. **Ejecuta las celdas:**
   - `Cell` → `Run All`
   - O ejecuta celda por celda con `Shift + Enter`

---

### **Opción 3: Visual Studio Code (con extensión Jupyter)**

1. **Clona el repositorio** (igual que Opción 2)

2. **Abre el proyecto en VS Code:**
```bash
   code connectatel-analysis
```

3. **Instala la extensión Jupyter:**
   - Ctrl + Shift + X (abrir extensiones)
   - Busca "Jupyter"
   - Instala "Jupyter" de Microsoft

4. **Selecciona el intérprete de Python:**
   - Ctrl + Shift + P
   - Escribe "Python: Select Interpreter"
   - Selecciona el entorno virtual creado

5. **Abre el notebook:**
   - Navega a `notebooks/S7_ConnectaTel_Analysis.ipynb`
   - Click derecho → "Open With" → "Jupyter Notebook"

6. **Ejecuta:**
   - Click en "Run All" en la parte superior
   - O ejecuta celda por celda

---

## 📖 **Guía de Reproducción**

Sigue estos pasos para reproducir el análisis completo:

### **Prerequisitos:**
- Python 3.9 o superior
- Los 3 archivos CSV de datos
- Conexión a internet (para instalar librerías)

### **Pasos detallados:**

#### **1. Preparación del Entorno**
```bash
# Clonar repositorio
git clone https://github.com/ichiban338/connectatel-analysis.git
cd connectatel-analysis

# Crear entorno virtual
python -m venv venv
source venv/bin/activate  # Mac/Linux
# O en Windows: venv\Scripts\activate

# Instalar dependencias
pip install -r requirements.txt
```

#### **2. Verificar Estructura de Archivos**

Asegúrate de que tu carpeta se vea así:
```
connectatel-analysis/
│
├── data/
│   ├── plans.csv                    # 2 registros
│   ├── users_latam.csv             # ~5,000 usuarios
│   └── usage.csv                   # ~20,000 transacciones
│
├── notebooks/
│   └── S7_ConnectaTel_Analysis.ipynb
│
├── outputs/                        # Se crea automáticamente
│   ├── visualizations/
│   └── reports/
│
├── requirements.txt
└── README.md
```

#### **3. Ejecutar el Análisis**
```bash
# Iniciar Jupyter
jupyter notebook

# O si prefieres JupyterLab:
jupyter lab
```

Luego:
1. Abre `notebooks/S7_ConnectaTel_Analysis.ipynb`
2. Ejecuta todas las celdas en orden (`Cell` → `Run All`)
3. Espera 2-3 minutos a que termine

#### **4. Verificar Outputs**

Al finalizar, deberías tener:

✅ **Datos limpios:** 
- `users` con age sin sentinels
- `users` con fechas válidas
- `user_profile` con métricas agregadas

✅ **Visualizaciones:** 
- 4 histogramas (edad, mensajes, llamadas, minutos)
- 4 boxplots (detección de outliers)
- 2 countplots (segmentación)

✅ **Segmentaciones creadas:**
- Columna `grupo_uso` (Bajo/Medio/Alto uso)
- Columna `grupo_edad` (Joven/Adulto/Adulto Mayor)

✅ **Insights ejecutivos:**
- Análisis de problemas de datos
- Comportamiento por segmento
- Recomendaciones accionables

#### **5. Explorar Resultados**
```python
# En una celda nueva al final del notebook, puedes explorar:

# Ver distribución final de segmentos
print(user_profile['grupo_uso'].value_counts())
print(user_profile['grupo_edad'].value_counts())

# Análisis cruzado personalizado
pd.crosstab(user_profile['grupo_uso'], user_profile['plan'], normalize='columns')

# Exportar resultados
user_profile.to_csv('outputs/user_profile_segmented.csv', index=False)
```

---

## 🔧 **Solución de Problemas Comunes**

### **Error: "ModuleNotFoundError: No module named 'pandas'"**
**Solución:** Instala las dependencias
```bash
pip install -r requirements.txt
```

### **Error: "FileNotFoundError: [Errno 2] No such file or directory: 'plans.csv'"**
**Solución:** Verifica que los archivos CSV estén en la carpeta `data/`
```bash
ls data/  # Mac/Linux
dir data\  # Windows
```

### **Error: "ValueError: Could not convert object to NumPy datetime"**
**Solución:** Usa `pd.NaT` en lugar de `pd.NA` para columnas datetime
```python
users.loc[condicion, 'reg_date'] = pd.NaT  # ✅ Correcto
# NO: users.loc[condicion, 'reg_date'] = pd.NA  # ❌ Error
```

### **Los gráficos no se muestran**
**Solución:** Agrega al inicio del notebook:
```python
%matplotlib inline
```

### **Error de memoria en Google Colab**
**Solución:** El proyecto usa <500MB RAM, pero si hay problemas:
- Runtime → Factory reset runtime
- O usa Colab Pro (gratis no debería tener problemas)

---

## 📊 **Resultados Esperados**

Al completar la reproducción, obtendrás:

### **Métricas Clave:**
- ~5% de datos requieren limpieza
- 3 segmentos por edad con patrones claros
- 3 segmentos por uso con diferencias significativas
- 384 usuarios identificados para upselling
- ~40% de usuarios en riesgo de churn

### **Visualizaciones:**
- Distribuciones de uso por segmento
- Identificación visual de outliers
- Comparaciones entre planes

### **Insights Accionables:**
- Programa VIP para top 5% clientes
- Plan Joven para <30 años
- Plan Senior para 60+ años
- Campaña de reactivación para bajo uso

### **Proyección Financiera:**
- ROI 1,166% en primer año
- $3.1M revenue incremental anual
- Inversión requerida: $246K

---

## 📞 **Soporte**

¿Problemas al reproducir el análisis?

1. **Revisa la sección de Solución de Problemas** arriba
2. **Abre un Issue:** [GitHub Issues](https://github.com/ichiban338/connectatel-analysis/issues)
3. **Contacto directo:** alonsoesteban338@gmail.com

---

## 🤝 **Contribuciones**

¡Las contribuciones son bienvenidas! Si quieres mejorar el análisis:

1. Fork el repositorio
2. Crea una branch (`git checkout -b feature/mejora`)
3. Commit tus cambios (`git commit -m 'Agrega nueva segmentación'`)
4. Push a la branch (`git push origin feature/mejora`)
5. Abre un Pull Request

---

## 📝 **Licencia**

Este proyecto está bajo la Licencia MIT. Ver [LICENSE](LICENSE) para más detalles.

---

## 👤 **Autor**

**Juan Esteban Agudelo Alonso**  
Data Analyst | Business Intelligence Specialist

📧 Email: alonsoesteban338@gmail.com  
💼 LinkedIn: [linkedin.com/in/juan-esteban-agudelo-alonso](https://www.linkedin.com/in/juan-esteban-agudelo-alonso/)  
🐙 GitHub: [@ichiban338](https://github.com/ichiban338)  

---

## 🙏 **Agradecimientos**

- **ConnectaTel** por proporcionar los datos para el análisis
- **TripleTen** por la estructura metodológica del proyecto
- Comunidad de **Stack Overflow** y **Pandas** por el soporte continuo

---

## 📚 **Recursos Adicionales**

- [Documentación de Pandas](https://pandas.pydata.org/docs/)
- [Seaborn Gallery](https://seaborn.pydata.org/examples/index.html)
- [Guía de Análisis Exploratorio de Datos](https://towardsdatascience.com/exploratory-data-analysis-8fc1cb20fd15)

---

## 🔄 **Historial de Versiones**

- **v1.0.0** (Febrero 2026) - Análisis inicial completo
  - Limpieza de datos
  - Segmentación de clientes
  - Insights ejecutivos
  - Recomendaciones de negocio

---

**⭐ Si este proyecto te resultó útil, considera darle una estrella en GitHub!**

---

**Última actualización:** Febrero 2026  
**Versión:** 1.0.0
```

---

## 📋 **BONUS: Descripción corta para GitHub (About Section)**
```
📱 Análisis completo de comportamiento de clientes en telecomunicaciones (México/Colombia). Incluye limpieza de datos, segmentación por edad y uso, detección de outliers, y recomendaciones accionables que generan ROI 1,166%. Python | Pandas | Seaborn | EDA | Business Intelligence
