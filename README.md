# 📊 YouTube Channel Analytics Pipeline (AWS)

Este proyecto implementa un **pipeline de análisis de datos en AWS** para extraer métricas de canales de YouTube, almacenarlas históricamente en Amazon S3 y analizarlas mediante Amazon Athena.

El objetivo es **monitorear el crecimiento de canales de YouTube** (suscriptores, vistas y número de videos) y calcular variaciones porcentuales a lo largo del tiempo.

---

## 🧠 Arquitectura del proyecto

**Flujo general:**

1. Se consumen datos de la **YouTube Data API v3**
2. AWS Lambda procesa y normaliza la información
3. Los datos se almacenan en **Amazon S3**
4. Se consultan métricas históricas con **Amazon Athena**
5. Los resultados pueden ser usados para BI o dashboards

---

## 🧰 Tecnologías utilizadas

- AWS Lambda  
- Amazon S3  
- Amazon Athena  
- YouTube Data API v3  
- Python  
- Pandas  
- Boto3  
- SQL (Athena / Presto)

---

## 🔑 Configuración de la API de YouTube

Antes de ejecutar el pipeline:

1. Se crea un proyecto en **Google Cloud Console**
2. Se habilita **YouTube Data API v3**
3. Se genera una **API Key**
4. La API Key se almacena como **variable de entorno** en AWS Lambda

bash
APIKEY=your_youtube_api_key


## ⚙️ Extracción de datos con AWS Lambda

La función Lambda realiza las siguientes tareas:

    - Lee un archivo CSV desde S3 con los canales a analizar

    - Consulta la API de YouTube por cada canal

    - Extrae métricas clave:

        Suscriptores

        Total de vistas

        Número de videos

    - Genera un archivo CSV con fecha de ejecución

    - Guarda el resultado en S3 para análisis histórico

## 🗂️ Almacenamiento en Amazon S3

**Los datos se almacenan en S3 en formato CSV, permitiendo:**

    - Historial de métricas por fecha

    - Consultas eficientes con Athena

    - Integración futura con herramientas de BI

![Arquitectura del pipeline](assets/resultado_query.png)

## 👨‍💻 Autor

Isai Pérez

Data Engineer & Cloud Enthusiast