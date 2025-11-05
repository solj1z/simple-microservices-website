# Simple Microservices Website using Kubernetes & Nginx

This project demonstrates a **microservices-based static website** deployed on a **multi-node Kubernetes cluster** (1 master node and 2 worker nodes).  
Each page of the website (`/`, `/about`, `/contact`, `/help`) runs as a separate microservice behind an Nginx Ingress Controller.

---

## Overview

The project is designed to show how multiple independent services can run under one domain name, each handling its own route through the Ingress.  
It demonstrates **path-based routing**, **independent Deployments**, and **zero-downtime updates** using ConfigMaps.

| Page       | URL Path  | Service Name       |
|-------------|------------|-------------------|
| Home        | `/`        | `home-service`    |
| About       | `/about`   | `about-service`   |
| Contact     | `/contact` | `contact-service` |
| Help        | `/help`    | `help-service`    |

---

## Key Features

- Deployed on a **multi-node Kubernetes cluster** (1 control plane + 2 workers)
- **Path-based routing** via Nginx Ingress Controller  
- **Independent Deployments and Services** for each microservice  
- **ConfigMaps** hold static HTML pages (no need to rebuild Docker images for changes)  
- **Rolling updates** ensure zero downtime when updating HTML content  
- Demonstrates practical Kubernetes resource organization in a real cluster setup  

---

## Project Structure

simple-microservices-website/
│
├── all-configmaps.yaml # Contains all HTML pages as ConfigMaps
├── all-deployments.yaml # All Deployments for each page
├── all-svs.yaml # All Services
├── ingress.yaml # Ingress configuration (path routing)
└── README.md # Documentation


---

## Deployment Instructions

### 1. Install Nginx Ingress Controller

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx

### 2. Apply Configuration Files
kubectl apply -f all-configmaps.yaml
kubectl apply -f all-deployments.yaml
kubectl apply -f all-services.yaml
kubectl apply -f ingress.yaml

---

Once deployed, visit:

http://<INGRESS_IP>/
http://<INGRESS_IP>/about
http://<INGRESS_IP>/contact
http://<INGRESS_IP>/help

If using Minikube or a local setup:

minikube service ingress-nginx-controller -n ingress-nginx --url

## Technologies Used

--> Kubernetes

--> Nginx Ingress Controller

--> Helm

--> ConfigMaps

--> Microservices Architecture

## What This Project Demonstrates

--> Running multiple services on a distributed Kubernetes cluster

--> Path-based routing with Nginx Ingress

--> Managing static content with ConfigMaps

--> Independent Deployments with shared access under one URL

--> Realistic environment with master and worker nodes
