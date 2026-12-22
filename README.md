# MLOps Pipeline — Iris Classification

Proyecto de Machine Learning Operations (MLOps) desarrollado en el Máster en Inteligencia Artificial de ICAI, Universidad Pontificia Comillas.

El proyecto implementa un flujo de trabajo de extremo a extremo para entrenar, versionar, desplegar y monitorizar un modelo de clasificación de flores Iris, utilizando herramientas de automatización, contenerización, seguridad y observabilidad.

## Características

- Versionado de código, datos y modelos con Git y DVC.
- Seguimiento de experimentos, parámetros y métricas con MLflow.
- Almacenamiento remoto de datos y modelos en DagsHub.
- Automatización del entrenamiento y despliegue mediante GitHub Actions.
- API REST de predicción desarrollada con Flask.
- Interfaz web interactiva desarrollada con Streamlit.
- Contenerización y despliegue local con Docker y Docker Compose.
- Despliegue en Kubernetes mediante Google Kubernetes Engine (GKE).
- Escaneo de vulnerabilidades de imágenes Docker con Trivy.
- Monitorización local con Prometheus y Grafana.
- Observabilidad en Google Cloud con Managed Prometheus, Cloud Monitoring y Cloud Logging.

## Stack tecnológico

| Área | Tecnologías |
|---|---|
| Machine Learning | Python 3.11, scikit-learn, Pandas, NumPy |
| Versionado | Git, GitHub, DVC |
| Experimentación | MLflow, DagsHub |
| CI/CD | GitHub Actions, CML |
| Backend | Flask |
| Frontend | Streamlit |
| Contenedores | Docker, Docker Compose, Docker Hub |
| Infraestructura cloud | Google Cloud, GKE, Artifact Registry |
| Orquestación | Kubernetes |
| Seguridad | Trivy |
| Observabilidad | Prometheus, Grafana, Cloud Monitoring, Cloud Logging |

## Arquitectura

```mermaid
flowchart TD
    A[GitHub] --> B[GitHub Actions]
    C[DVC / DagsHub] --> B
    B --> D[Entrenamiento Random Forest]
    D --> E[MLflow / DagsHub]
    D --> F[Modelo versionado con DVC]
    F --> G[Construcción de imágenes Docker]
    G --> H[Escaneo de seguridad con Trivy]
    H --> I[Artifact Registry]
    I --> J[Google Kubernetes Engine]
    K[Usuario] --> L[Streamlit]
    L --> M[API Flask]
    M --> N[Modelo Iris]
    J --> L
    J --> M
    M --> O[Prometheus]
    O --> P[Grafana / Cloud Monitoring]
```

## Modelo de Machine Learning

El modelo utiliza un Random Forest Classifier para clasificar flores Iris a partir de cuatro características:

- Longitud del sépalo.
- Anchura del sépalo.
- Longitud del pétalo.
- Anchura del pétalo.

Las posibles clases son:

| Clase | Especie |
|---|---|
| 0 | Iris Setosa |
| 1 | Iris Versicolor |
| 2 | Iris Virginica |

El entrenamiento utiliza un conjunto de entrenamiento del 70 % y un conjunto de prueba del 30 %, con una semilla fija para favorecer la reproducibilidad.

El número de árboles del Random Forest se configura mediante `params.yaml`.

## Estructura del repositorio

```text
mlops-practica-icai/
├── .github/
│   └── workflows/
│       ├── quickstart.yml
│       └── cml.yaml
├── .dvc/
│   └── config
├── data/
│   └── iris_dataset.csv.dvc
├── grafana-provisioning/
│   └── datasources/
│       └── prometheus.yaml
├── app.py
├── app_web.py
├── train.py
├── requirements.txt
├── params.yaml
├── dvc.yaml
├── dvc.lock
├── Dockerfile
├── Dockerfile.web
├── docker-compose.yml
├── api-deployment.yaml
├── api-service.yaml
├── web-deployment.yaml
├── web-service.yaml
├── pod-monitoring.yaml
├── prometheus.yaml
└── README.md
```

## Ejecución local con Docker Compose

La aplicación puede ejecutarse en local sin necesidad de configurar Google Cloud.

### Requisitos

- Git.
- Docker.
- Docker Compose.

### Clonar el repositorio

```bash
git clone https://github.com/javierahumada4/mlops-practica-icai.git
```

```bash
cd mlops-practica-icai
```

### Descargar las imágenes

```bash
docker compose pull
```

### Arrancar los servicios

```bash
docker compose up -d
```

Los servicios disponibles son:

| Servicio | URL |
|---|---|
| Streamlit | http://localhost:8501 |
| API Flask | http://localhost:5000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

Grafana utiliza inicialmente las credenciales de desarrollo `admin/admin`. Esta configuración está destinada exclusivamente a pruebas locales.

Para detener los servicios:

```bash
docker compose down
```

## API REST

La API Flask proporciona dos endpoints principales:

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/predict` | Realiza una predicción |
| GET | `/metrics` | Expone métricas de Prometheus |

### Ejemplo de predicción

```bash
curl -X POST -H "Content-Type: application/json" -d '{"features": [5.1, 3.5, 1.4, 0.2]}' http://localhost:5000/predict
```

Ejemplo de respuesta:

```json
{
  "prediction": 0,
  "species": "setosa"
}
```

## Desarrollo y entrenamiento del modelo

### Crear el entorno Python

```bash
conda create --name mlops python=3.11 -y
```

```bash
conda activate mlops
```

```bash
python -m pip install -r requirements.txt
```

### Recuperar los datos versionados

El proyecto utiliza DVC con almacenamiento remoto en DagsHub.

```bash
dvc pull
```

Si el almacenamiento requiere autenticación, será necesario configurar las credenciales de DagsHub localmente. Las credenciales nunca deben añadirse al repositorio.

### Ejecutar el pipeline

```bash
dvc repro
```

### Visualizar las etapas del pipeline

```bash
dvc dag
```

### Consultar las métricas

```bash
dvc metrics show
```

El entrenamiento genera los siguientes archivos, gestionados mediante DVC:

- `model.pkl`: modelo entrenado.
- `confusion_matrix.png`: matriz de confusión.
- `mlflow_metrics.json`: métricas de evaluación.

## Seguimiento de experimentos

MLflow permite registrar y comparar diferentes ejecuciones del entrenamiento.

En cada experimento se registran:

- Número de estimadores del Random Forest.
- Accuracy del modelo.
- Modelo entrenado.
- Matriz de confusión.

El servidor remoto de experimentos se encuentra en DagsHub:

[Consultar experimentos y datos en DagsHub](https://dagshub.com/javierahumada4/mlops-practica-icai)

La conexión remota se configura mediante las variables de entorno:

- `MLFLOW_TRACKING_URI`
- `MLFLOW_TRACKING_USERNAME`
- `MLFLOW_TRACKING_PASSWORD`

## Automatización CI/CD

GitHub Actions automatiza el flujo de entrenamiento y despliegue mediante el workflow `.github/workflows/cml.yaml`.

El proceso está dividido en dos jobs:

### Train and Report

1. Descargar el código del repositorio.
2. Instalar las dependencias de Python.
3. Recuperar los datos versionados con DVC.
4. Instalar CML.
5. Ejecutar el pipeline mediante `dvc repro`.
6. Registrar los resultados del entrenamiento en MLflow.

### Deploy to GKE

1. Autenticarse en Google Cloud.
2. Recuperar los artefactos versionados con DVC.
3. Construir las imágenes Docker de la API y la web.
4. Escanear las imágenes con Trivy.
5. Publicar las imágenes en Artifact Registry.
6. Aplicar los manifiestos de Kubernetes.
7. Configurar la recopilación de métricas mediante PodMonitoring.

El job de despliegue recupera el modelo referenciado en `dvc.lock`. Para publicar una nueva versión del modelo es necesario actualizar los artefactos y su correspondiente versionado con DVC.

[Consultar ejecuciones de GitHub Actions](https://github.com/javierahumada4/mlops-practica-icai/actions)

## Seguridad de contenedores

Las imágenes Docker se analizan utilizando Trivy antes de publicarse en Artifact Registry.

El workflow está configurado para:

- Analizar las imágenes de la API y del frontend.
- Detectar vulnerabilidades de severidad crítica.
- Interrumpir el pipeline si se detectan vulnerabilidades críticas.

Las credenciales de acceso a los servicios externos se gestionan mediante secretos de GitHub Actions.

## Despliegue en Kubernetes

La aplicación se ha desplegado en Google Kubernetes Engine con dos deployments y dos servicios.

- **API Flask:** servicio interno de tipo ClusterIP.
- **Streamlit:** servicio externo de tipo LoadBalancer.
- **PodMonitoring:** recurso encargado de configurar la recopilación de métricas del modelo.

Para reproducir el despliegue en otro proyecto de Google Cloud, es necesario adaptar las rutas de las imágenes en los manifiestos a su correspondiente Artifact Registry.

## Observabilidad

La API incorpora un endpoint `/metrics` mediante la biblioteca `prometheus-client`.

La métrica personalizada:

```promql
iris_prediction_count_total
```

registra el número de predicciones realizadas para cada especie.

### Monitorización local

Prometheus recopila las métricas de la API y Grafana permite visualizarlas mediante consultas PromQL.

```promql
sum by (species) (iris_prediction_count_total)
```

### Monitorización en Google Cloud

Google Cloud Managed Service for Prometheus recopila las métricas del modelo mediante el recurso `PodMonitoring`.

Cloud Monitoring permite crear visualizaciones del número de predicciones por especie, mientras que Cloud Logging permite consultar los registros y las peticiones HTTP de la aplicación.

## Recursos del proyecto

- [GitHub](https://github.com/javierahumada4/mlops-practica-icai)
- [DagsHub — Datos, modelos y experimentos](https://dagshub.com/javierahumada4/mlops-practica-icai)
- [Docker Hub — Imagen de la API](https://hub.docker.com/r/javierahumada4/mlops-api)
- [Docker Hub — Imagen de la interfaz web](https://hub.docker.com/r/javierahumada4/mlops-web)

## Autor y agradecimientos

**Javier Ahumada**

Proyecto académico desarrollado en el Máster en Inteligencia Artificial de ICAI, Universidad Pontificia Comillas, en el marco de la asignatura de Ingeniería de Modelos.

El proyecto parte del repositorio original proporcionado por el profesor [@juanviz](https://github.com/juanviz), sobre el que se han desarrollado las prácticas de MLOps, automatización CI/CD, despliegue, seguridad y observabilidad.

**Repositorio original del profesor:**
[juanviz/mlops-practica-icai](https://github.com/juanviz/mlops-practica-icai)
