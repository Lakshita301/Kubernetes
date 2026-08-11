# Kubernetes Container Orchestration — Robots City

## Overview

A hands-on Kubernetes mini project that simulates managing a "city" of containerized applications using core Kubernetes primitives — namespaces, pods, deployments, services, and rolling updates — deployed locally via **Minikube**.

Docker solves the "works on my machine" problem by packaging applications with their dependencies into portable images. But once an application needs to run at scale, across many machines, with zero-downtime updates and self-healing, container orchestration becomes essential. This project explores **Kubernetes (k8s)** as the solution to that problem — automating deployment, scaling, updates, and availability of containerized workloads across a cluster.

## Concept Mapping

To make the core Kubernetes concepts intuitive, this project models a Kubernetes cluster as a city:

| Kubernetes Concept | City Analogy |
|---|---|
| Cluster | The entire city |
| Namespace | Districts of the city |
| Pod | Citizens |
| Deployment | Factories that produce citizens |
| Scaling | Growing the population |
| Rolling Update | Renovating the city without evacuating it |
| Service | Roads connecting citizens |
| Port Forwarding | Tunnels for temporary access |
| Watch Mode | City surveillance cameras |
| Logs | Citizens' diaries |

## Prerequisites

* Docker installed and running
* Minikube installed
* `kubectl` CLI configured

```bash
minikube start
```

## Project Structure

```text
kubernetes-robots-city/
├── PES2UG23CS301/
│   ├── html/
│   │   └── index.html
│   ├── Dockerfile
│   ├── nginx-pes2ug23cs301.yaml
│   └── pes2ug23cs301-service.yaml
└── README.md
```

## What This Project Covers

### 1. Namespaces
Namespaces partition a single cluster into isolated virtual sub-clusters, similar to how districts partition a city. Resource names are unique within a namespace but not across namespaces.

```bash
kubectl create namespace <namespace-name>
kubectl get namespaces
kubectl config set-context --current --namespace=<namespace-name>
```

### 2. Pods
The smallest deployable unit in Kubernetes — a logical wrapper around one or more containers that are scheduled together and share storage/network resources.

```bash
kubectl run <pod-name> \
  --image=nginx \
  --restart=Never \
  --image-pull-policy=Never

kubectl get pods -n <namespace-name>
kubectl describe pod <pod-name> -n <namespace-name>
kubectl delete pod <pod-name>
```

### 3. Watch Mode
Live-streams changes to cluster resources in real time — useful for observing pod lifecycle events during deployments and troubleshooting.

```bash
kubectl get pods -w
```

### 4. Logs
View container stdout/stderr output, including crash diagnostics.

```bash
kubectl logs <pod-name>
```

### 5. Deployments & ReplicaSets
A Deployment manages a ReplicaSet, which in turn ensures a specified number of pod replicas are always running — providing self-healing and reliability beyond a single pod.

```bash
kubectl create deployment <deployment-name> \
  --image=nginx \
  --image-pull-policy=Never

kubectl get deployments -n <namespace-name>
```

### 6. Scaling
Adjust the number of running replicas to handle changes in load.

```bash
kubectl scale deployment <deployment-name> --replicas=5
kubectl scale deployment <deployment-name> --replicas=3
```

### 7. Rolling Updates
Gradually replace old pods with new ones (e.g. on image update) with zero downtime, and roll back if something breaks.

```bash
kubectl get rs,po
kubectl set image deployment/<deployment-name> nginx=nginx:1.25
kubectl rollout undo deployment/<deployment-name>
kubectl rollout history deployment <deployment-name>
```

### 8. Custom Docker Image + YAML Manifests
Instead of chaining imperative commands, Kubernetes resources (pods, deployments, services) can be declared in `.yaml` manifest files with three key sections: **metadata**, **spec**, and **status** (auto-managed by Kubernetes for self-healing).

Build the image inside Minikube's Docker daemon so it's available to the cluster without needing a registry:

```bash
eval $(minikube docker-env)
docker build -t <custom-image-name>:1.0 .
```

Example deployment manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-custom
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: <custom-image-name>:1.0
          imagePullPolicy: Never
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f nginx-deployment.yaml -n <namespace-name>
kubectl get deployments -n <namespace-name>
```

### 9. Services
Pods are ephemeral — their IPs change when they're rescheduled. A Service provides a stable network endpoint in front of a group of pods, matched via labels and selectors.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: <namespace-name>
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f service.yaml
kubectl get services
kubectl describe service nginx-service
kubectl get endpoints nginx-service
```

Even after deleting and replacing pods, the Service's ClusterIP remains constant — only the underlying pod endpoints change.

### 10. Port Forwarding
Temporarily expose a pod/service/deployment on a local port for testing, without making it publicly accessible.

```bash
kubectl port-forward deployment/nginx-custom 8080:80
```

Then visit: `http://localhost:8080`

### 11. Cleanup
Tearing down a namespace removes every resource created within it.

```bash
kubectl delete namespace <namespace-name>
kubectl get ns
```

## Key Takeaways

* Kubernetes automates what would otherwise require manual, error-prone container management across many machines.
* Namespaces provide logical isolation within a single cluster.
* Deployments and ReplicaSets ensure application reliability through self-healing and scaling.
* Rolling updates enable zero-downtime releases with easy rollback.
* Services decouple stable networking from the ephemeral nature of pods.
* Declarative YAML manifests are the standard, reproducible way to manage Kubernetes resources at scale.

## Source Code

The full solution, including manifests and configuration files, is available on GitHub.
