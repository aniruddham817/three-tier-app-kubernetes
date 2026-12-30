# Three-Tier Application on Kubernetes

A frontend, backend and database application deployed on Kubernetes, of the
type I worked on during my DevOps internship at Hisan Labs, Pune. It uses
Deployments, Services, ConfigMap, Secret, rolling updates and a Horizontal
Pod Autoscaler (HPA).

![Architecture](docs/screenshots/architecture.png)

## Architecture

- Frontend: Nginx serving a static page, exposed with a LoadBalancer Service.
- Backend: Python Flask API, internal ClusterIP Service, 2 replicas.
- Database: MySQL 8.4, internal ClusterIP Service.
- ConfigMap holds non-sensitive settings, Secret holds database credentials.
- HPA scales the backend from 2 to 6 pods when CPU crosses 70 percent.
- Rolling updates with maxUnavailable 0, so old pods keep serving traffic
  until new pods are ready.

## Build and push images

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

## Check rolling update and scaling

```bash
kubectl set image deployment/backend backend=aniruddham817/three-tier-backend:1.0.1
kubectl rollout status deployment/backend
kubectl get hpa backend-hpa --watch
```

## Honest note

The backend app was run and tested locally, and all Kubernetes YAML files were
parsed and checked for valid structure. This exact setup was not deployed on a
live cloud cluster from this repository; during my internship I worked with
the same Deployment, Service, HPA and rolling update concepts on real workloads.
The Secret file in this repo is only a placeholder example.
