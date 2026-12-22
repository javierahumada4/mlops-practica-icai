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
    C --> G[Construcción de imágenes Docker]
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
├── .gitignore
├── .dockerignore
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

### Comprobar los contenedores

```bash
docker compose ps
```

Los servicios disponibles son:

| Servicio | URL |
|---|---|
| Streamlit | http://localhost:8501 |
| API Flask | http://localhost:5000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

Grafana utiliza inicialmente las credenciales de desarrollo `admin/admin`. Esta configuración está destinada exclusivamente a pruebas locales y no debe exponerse a Internet.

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

### Consultar las métricas

```bash
curl http://localhost:5000/metrics
```

## Desarrollo y entrenamiento del modelo

### Requisitos

- Python 3.11.
- Conda o un entorno virtual equivalente.
- Git.
- Cuenta de DagsHub para utilizar el almacenamiento y seguimiento remoto.

### Crear el entorno Python

```bash
conda create --name mlops python=3.11 -y
```

```bash
conda activate mlops
```

### Instalar las dependencias

```bash
python -m pip install -r requirements.txt
```

```bash
python -m pip check
```

El fichero `requirements.txt` contiene las dependencias principales fijadas en versiones compatibles para favorecer la reproducibilidad del entorno.

## Versionado de datos y modelos con DVC

El proyecto utiliza DVC para gestionar el conjunto de datos Iris y los artefactos generados durante el entrenamiento.

El almacenamiento remoto se encuentra en DagsHub.

### Recuperar los datos y modelos versionados

```bash
dvc pull
```

### Configurar las credenciales de DagsHub

Si DagsHub requiere autenticación para acceder al almacenamiento remoto, puede configurarse un token de acceso de forma local:

```bash
read -s -p "Token de DagsHub: " DAGSHUB_API_KEY
```

```bash
dvc remote modify dagshub --local access_key_id "$DAGSHUB_API_KEY"
```

```bash
dvc remote modify dagshub --local secret_access_key "$DAGSHUB_API_KEY"
```

```bash
dvc pull
```

La opción `--local` almacena las credenciales en `.dvc/config.local`, que nunca debe subirse al repositorio.

### Configurar un repositorio propio de DagsHub

Para reproducir el proyecto utilizando un fork y un almacenamiento remoto propio:

1. Crear un fork del repositorio en GitHub.
2. Conectar el fork con DagsHub.
3. Descargar los datos y artefactos del repositorio original.
4. Actualizar la dirección del almacenamiento remoto DVC.

```bash
dvc remote modify dagshub endpointurl https://dagshub.com/TU_USUARIO/mlops-practica-icai.s3
```

5. Configurar las credenciales del repositorio propio.
6. Subir los datos y modelos al nuevo almacenamiento remoto.

```bash
dvc push
```

## Pipeline de entrenamiento

El pipeline está definido mediante los archivos:

- `dvc.yaml`: etapas y dependencias del pipeline.
- `params.yaml`: hiperparámetros del modelo.
- `dvc.lock`: versiones de las dependencias y artefactos.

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

### Comprobar el estado del pipeline

```bash
dvc status
```

El entrenamiento genera los siguientes archivos, gestionados mediante DVC:

| Archivo | Descripción |
|---|---|
| `model.pkl` | Modelo entrenado |
| `confusion_matrix.png` | Matriz de confusión |
| `mlflow_metrics.json` | Métricas de evaluación |

DVC permite detectar cambios en los datos, el código o los parámetros y volver a ejecutar las etapas necesarias del pipeline.

Para modificar el número de estimadores del Random Forest, basta con editar `params.yaml` y ejecutar nuevamente el pipeline.

### Publicar una nueva versión del modelo

```bash
dvc repro
```

```bash
dvc push
```

```bash
git add params.yaml dvc.lock
```

```bash
git commit -m "Update trained model"
```

```bash
git push
```

## Seguimiento de experimentos con MLflow

MLflow permite registrar y comparar diferentes ejecuciones del entrenamiento.

En cada experimento se registran:

- Número de estimadores del Random Forest.
- Accuracy del modelo.
- Modelo entrenado.
- Matriz de confusión.

El servidor remoto de experimentos se encuentra en DagsHub:

[Consultar experimentos y datos en DagsHub](https://dagshub.com/javierahumada4/mlops-practica-icai)

### Configurar MLflow remoto

```bash
read -p "Usuario de DagsHub: " DAGSHUB_USER
```

```bash
export MLFLOW_TRACKING_URI="https://dagshub.com/$DAGSHUB_USER/mlops-practica-icai.mlflow"
```

```bash
export MLFLOW_TRACKING_USERNAME="$DAGSHUB_USER"
```

```bash
read -s -p "Token de DagsHub: " MLFLOW_TRACKING_PASSWORD
```

```bash
export MLFLOW_TRACKING_PASSWORD
```

### Ejecutar un experimento

```bash
python train.py --n_estimators 100
```

```bash
python train.py --n_estimators 200
```

Los resultados pueden consultarse y compararse desde la interfaz de MLflow en DagsHub.

## Construcción de imágenes Docker

Además de utilizar las imágenes publicadas en Docker Hub, es posible construirlas directamente desde el código fuente.

Antes de construir la imagen de la API, es necesario recuperar o generar el fichero `model.pkl`.

```bash
dvc pull
```

### Construir la imagen de la API

```bash
docker build -t javierahumada4/mlops-api:latest .
```

### Construir la imagen de la interfaz web

```bash
docker build -t javierahumada4/mlops-web:latest -f Dockerfile.web .
```

### Ejecutar las imágenes recién construidas

```bash
docker compose up -d --pull never --force-recreate
```

Para publicar las imágenes en una cuenta propia de Docker Hub, deben adaptarse las etiquetas de las imágenes y sus referencias en `docker-compose.yml`.

## Configuración de Google Cloud

Para reproducir el despliegue en Kubernetes es necesario disponer de:

- Una cuenta de Google Cloud.
- Un proyecto con facturación habilitada.
- Google Kubernetes Engine.
- Artifact Registry.
- Cloud Monitoring.
- Cloud Logging.
- Cloud Shell o Google Cloud CLI.

### Configurar el proyecto

```bash
export PROJECT_ID="tu-proyecto-gcp"
```

```bash
gcloud config set project "$PROJECT_ID"
```

### Habilitar las APIs

```bash
gcloud services enable container.googleapis.com artifactregistry.googleapis.com monitoring.googleapis.com logging.googleapis.com
```

### Crear una cuenta de servicio

Desde IAM y administración de Google Cloud, crear una cuenta de servicio para automatizar el despliegue mediante GitHub Actions.

En el entorno de prácticas se utilizaron los siguientes roles:

| Rol | Identificador |
|---|---|
| Kubernetes Engine Admin | `roles/container.admin` |
| Artifact Registry Administrator | `roles/artifactregistry.admin` |
| Logging Admin | `roles/logging.admin` |
| Monitoring Admin | `roles/monitoring.admin` |

Estos permisos corresponden al entorno académico. En un entorno de producción deben aplicarse permisos de mínimo privilegio.

Generar una clave JSON de la cuenta de servicio y almacenarla como secreto de GitHub Actions.

### Crear el clúster GKE

```bash
gcloud container clusters create mlops-gke-cluster --zone us-central1-a --num-nodes 2
```

### Obtener las credenciales del clúster

```bash
gcloud container clusters get-credentials mlops-gke-cluster --zone us-central1-a
```

### Comprobar los nodos

```bash
kubectl get nodes
```

### Habilitar Cloud Logging

```bash
gcloud container clusters update mlops-gke-cluster --zone=us-central1-a --logging=SYSTEM,WORKLOAD
```

### Habilitar Managed Prometheus

```bash
gcloud container clusters update mlops-gke-cluster --enable-managed-prometheus --zone us-central1-a
```

La cuenta de servicio utilizada por los nodos debe disponer de permisos para descargar imágenes de Artifact Registry y enviar métricas y registros a Google Cloud.

Las rutas de las imágenes definidas en `api-deployment.yaml` y `web-deployment.yaml` deben adaptarse al ID del proyecto de Google Cloud que se esté utilizando.

El proyecto utiliza direcciones `gcr.io` respaldadas por Artifact Registry.

## Configuración de GitHub Actions

Para reproducir el entrenamiento y despliegue automatizado, es necesario habilitar GitHub Actions en el repositorio o fork.

La configuración de credenciales se realiza desde:

**Settings → Secrets and variables → Actions**

### Repository secrets

| Secreto | Descripción |
|---|---|
| `DAGSHUB_USERNAME` | Nombre de usuario de DagsHub |
| `DAGSHUB_API_KEY` | Token de acceso de DagsHub |
| `MLFLOW_TRACKING_URI` | URL del servidor remoto de MLflow |
| `GCP_SA_KEY` | Contenido completo del JSON de la cuenta de servicio de Google Cloud |

La dirección del servidor MLflow sigue este formato:

```text
https://dagshub.com/TU_USUARIO/mlops-practica-icai.mlflow
```

### Repository variables

| Variable | Descripción | Valor de ejemplo |
|---|---|---|
| `GCP_PROJECT_ID` | ID del proyecto de Google Cloud | `tu-proyecto-gcp` |
| `GKE_CLUSTER` | Nombre del clúster Kubernetes | `mlops-gke-cluster` |
| `GKE_ZONE` | Zona del clúster | `us-central1-a` |

Las credenciales deben almacenarse exclusivamente como secretos y configuraciones locales, nunca directamente en el código fuente.

## Automatización CI/CD

GitHub Actions automatiza el flujo de entrenamiento y despliegue mediante el workflow `.github/workflows/cml.yaml`.

El workflow se activa con eventos push y pull request, con restricciones para evitar utilizar los secretos en pull requests procedentes de forks externos.

El proceso está dividido en dos jobs:

### Train and Report

1. Descargar el código del repositorio.
2. Configurar Python 3.11.
3. Instalar las dependencias.
4. Recuperar los datos versionados con DVC.
5. Instalar CML.
6. Ejecutar el pipeline mediante `dvc repro`.
7. Registrar los resultados de los entrenamientos ejecutados en MLflow.

### Deploy to GKE

1. Autenticarse en Google Cloud.
2. Configurar Google Cloud CLI y kubectl.
3. Obtener las credenciales del clúster.
4. Recuperar los artefactos versionados con DVC.
5. Construir la imagen Docker de la API.
6. Analizar la imagen con Trivy.
7. Publicar la imagen en Artifact Registry.
8. Construir y analizar la imagen del frontend.
9. Publicar la imagen del frontend.
10. Aplicar los manifiestos de Kubernetes.
11. Configurar la recopilación de métricas mediante PodMonitoring.

El job de despliegue recupera el modelo referenciado en `dvc.lock`. Para publicar una nueva versión del modelo es necesario subir sus artefactos mediante DVC y actualizar el fichero de bloqueo en Git.

[Consultar ejecuciones de GitHub Actions](https://github.com/javierahumada4/mlops-practica-icai/actions)

## Seguridad de contenedores

Las imágenes Docker se analizan utilizando Trivy antes de publicarse en Artifact Registry.

El workflow está configurado para:

- Analizar la imagen de la API.
- Analizar la imagen del frontend.
- Detectar vulnerabilidades de severidad crítica.
- Interrumpir el pipeline si se detectan vulnerabilidades críticas.
- Evitar el despliegue de imágenes que no superen el control de seguridad.

Las credenciales de acceso a servicios externos se gestionan mediante secretos de GitHub Actions.

Los ficheros de credenciales y los archivos temporales de autenticación deben excluirse de Git y del contexto de construcción de Docker.

## Despliegue en Kubernetes

La aplicación se ha desplegado en Google Kubernetes Engine con dos deployments y dos servicios.

| Recurso | Función |
|---|---|
| `mlops-api-deployment` | Despliegue de la API Flask |
| `mlops-api-service` | Servicio interno de tipo ClusterIP |
| `mlops-web-deployment` | Despliegue de Streamlit |
| `mlops-web-service` | Servicio externo de tipo LoadBalancer |
| `mlops-api-pod-monitor` | Recopilación de métricas de la API |

La API permanece accesible exclusivamente dentro del clúster, mientras que la interfaz web se expone mediante un balanceador de carga.

### Comprobar el despliegue

```bash
kubectl get deployments
```

```bash
kubectl get pods
```

```bash
kubectl get services
```

La aplicación web es accesible mediante la dirección `EXTERNAL-IP` del servicio `mlops-web-service`.

## Observabilidad

La API incorpora un endpoint `/metrics` mediante la biblioteca `prometheus-client`.

La métrica personalizada:

```promql
iris_prediction_count_total
```

registra el número de predicciones realizadas para cada especie.

### Monitorización local

Prometheus recopila periódicamente las métricas de la API Flask.

Grafana se conecta automáticamente a Prometheus mediante la configuración incluida en `grafana-provisioning/datasources/prometheus.yaml`.

Ejemplo de consulta para visualizar el número de predicciones por especie:

```promql
sum by (species) (iris_prediction_count_total)
```

### Monitorización en Google Cloud

Google Cloud Managed Service for Prometheus recopila las métricas del modelo mediante el recurso `PodMonitoring`.

El recurso está configurado para acceder al endpoint `/metrics` de la API cada 30 segundos.

### Comprobar PodMonitoring

```bash
kubectl get podmonitoring
```

```bash
kubectl describe podmonitoring mlops-api-pod-monitor
```

Las métricas pueden consultarse en Cloud Monitoring mediante PromQL.

Para estimar el número de predicciones realizadas durante la última hora:

```promql
sum by (species) (increase(iris_prediction_count_total[1h]))
```

### Registros de la aplicación

Los registros de la API pueden consultarse directamente desde Kubernetes:

```bash
kubectl logs -l app=mlops-api
```

También pueden consultarse desde Cloud Logging utilizando el siguiente filtro:

```text
resource.type="k8s_container"
labels."k8s-pod/app"="mlops-api"
severity>=INFO
```

## Gestión de costes

El despliegue en Google Cloud puede generar costes asociados al clúster Kubernetes, balanceadores de carga, almacenamiento de imágenes y servicios de observabilidad.

Para realizar pruebas sin utilizar infraestructura cloud, el proyecto puede ejecutarse íntegramente en local mediante Docker Compose y las imágenes publicadas en Docker Hub.

Cuando no se necesite el entorno cloud, deben revisarse o eliminarse los recursos que puedan seguir generando costes.

## Recursos del proyecto

- [GitHub — Código fuente](https://github.com/javierahumada4/mlops-practica-icai)
- [GitHub Actions — CI/CD](https://github.com/javierahumada4/mlops-practica-icai/actions)
- [DagsHub — Datos, modelos y experimentos](https://dagshub.com/javierahumada4/mlops-practica-icai)
- [Docker Hub — Imagen de la API](https://hub.docker.com/r/javierahumada4/mlops-api)
- [Docker Hub — Imagen de la interfaz web](https://hub.docker.com/r/javierahumada4/mlops-web)

## Autor y agradecimientos

**Javier Ahumada**

Proyecto académico desarrollado en el Máster en Inteligencia Artificial de ICAI, Universidad Pontificia Comillas, en el marco de la asignatura de Ingeniería de Modelos.

El proyecto parte del repositorio original proporcionado por el profesor [@juanviz](https://github.com/juanviz), sobre el que se han desarrollado las prácticas de MLOps, automatización CI/CD, despliegue, seguridad y observabilidad.

**Repositorio original del profesor:**

[juanviz/mlops-practica-icai](https://github.com/juanviz/mlops-practica-icai)
