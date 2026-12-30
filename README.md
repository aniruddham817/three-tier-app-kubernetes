# Three-Tier Application on Kubernetes

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5) ![Docker](https://img.shields.io/badge/Docker-Container-2496ED) ![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1) ![Nginx](https://img.shields.io/badge/Nginx-Frontend-009639) ![Python](https://img.shields.io/badge/Python-Flask-3776AB)

A frontend, backend and database application deployed on Kubernetes, of the type I worked on during my DevOps internship at Hisan Labs, Pune. It uses Deployments, Services, ConfigMap, Secret, rolling updates and a Horizontal Pod Autoscaler (HPA) for zero-downtime releases and automatic scaling.

![Architecture](docs/screenshots/architecture.png)

## Features

- Three tiers running as separate Deployments: Nginx frontend, Flask backend API, MySQL database
- Frontend exposed through a LoadBalancer Service, backend and database on internal ClusterIP Services
- ConfigMap for non-sensitive settings, Secret for database credentials
- Horizontal Pod Autoscaler scaling the backend from 2 to 6 pods at 70 percent CPU
- Rolling updates with maxUnavailable 0, so old pods keep serving traffic until new pods are ready

## Tech Stack

| Tier | Technology |
| --- | --- |
| Frontend | Nginx serving a static page |
| Backend | Python Flask API, 2 replicas |
| Database | MySQL 8.4 |
| Orchestration | Kubernetes Deployments, Services, ConfigMap, Secret, HPA |
| Containers | Docker |

## Architecture

- Frontend: Nginx serving a static page, exposed with a LoadBalancer Service.
- Backend: Python Flask API, internal ClusterIP Service, 2 replicas.
- Database: MySQL 8.4, internal ClusterIP Service.
- ConfigMap holds non-sensitive settings, Secret holds database credentials.
- HPA scales the backend from 2 to 6 pods when CPU crosses 70 percent.
- Rolling updates with maxUnavailable 0 for zero-downtime releases.

## Screenshots

Backend API running locally, verified with curl:

![Backend running](docs/screenshots/backend-running.png)

All Kubernetes manifests validated:

![Manifests validated](docs/screenshots/manifests-validated.png)

## Prerequisites

- Docker installed and a Docker Hub account
- A Kubernetes cluster (minikube, kind, or a cloud cluster) with kubectl configured
- Metrics server installed in the cluster for the HPA to read CPU usage

## Build and Push Images

```bash
docker build -t aniruddham817/three-tier-frontend:1.0.0 ./frontend
docker build -t aniruddham817/three-tier-backend:1.0.0 ./backend
docker push aniruddham817/three-tier-frontend:1.0.0
docker push aniruddham817/three-tier-backend:1.0.0
```

## Deploy

```bash
cp k8s/secret.example.yaml k8s/secret.yaml   # put real values, do not commit
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/database.yaml
kubectl apply -f k8s/backend.yaml
kubectl apply -f k8s/frontend.yaml
kubectl apply -f k8s/hpa.yaml
kubectl get pods,svc,hpa
```

## Check Rolling Update and Scaling

```bash
kubectl set image deployment/backend backend=aniruddham817/three-tier-backend:1.0.1
kubectl rollout status deployment/backend
kubectl get hpa backend-hpa --watch
```

## Run the Backend Locally

```bash
pip install -r backend/requirements.txt
python backend/app.py
# open http://localhost:5000/health
```

## Project Structure

```text
.
├── frontend/                 # Nginx static frontend + Dockerfile
├── backend/                  # Flask API + Dockerfile
├── k8s/
│   ├── configmap.yaml
│   ├── secret.example.yaml   # Placeholder, copy to secret.yaml
│   ├── database.yaml         # MySQL Deployment + Service
│   ├── backend.yaml          # Backend Deployment + Service
│   ├── frontend.yaml         # Frontend Deployment + Service
│   └── hpa.yaml              # Horizontal Pod Autoscaler
└── docs/screenshots/         # Architecture diagram and run screenshots
```

## Honest Note

The backend app was run and tested locally, and all Kubernetes YAML files were parsed and validated, as shown in the screenshots above. This exact setup was not deployed on a live cloud cluster from this repository; during my internship I worked with the same Deployment, Service, HPA and rolling update concepts on real workloads. The Secret file in this repo is only a placeholder example.

## Author

**Aniruddha Mule** — DevOps Engineer

- LinkedIn: https://www.linkedin.com/in/aniruddha9/
- GitHub: https://github.com/aniruddham817
- Portfolio: https://aniruddha.online
- Blog: https://devopswithaniruddha.hashnode.dev/
