## Kubernetes Python API Demo with Dynatrace Monitoring

Overview

This repository demonstrates how to deploy and test a Python-based API within a Kubernetes environment while integrating application and infrastructure monitoring using Dynatrace.

The project is designed as a simple, reproducible example to help you:

Deploy a containerized Python API to Kubernetes
Expose and test API endpoints
Enable observability with Dynatrace for performance monitoring, tracing, and metrics
Architecture

The setup consists of the following components:

Python API: A lightweight REST API (e.g., Flask or FastAPI)
Docker: Containerizes the application
Kubernetes: Orchestrates deployment, scaling, and networking
Dynatrace: Provides monitoring, distributed tracing, and performance insights
Prerequisites

Before getting started, ensure you have:

A running Kubernetes cluster (e.g., Minikube, EKS, GKE, or AKS)
kubectl configured to access your cluster
Docker installed and running
A Dynatrace environment with an API token and tenant URL
Basic knowledge of Kubernetes resources (Pods, Deployments, and Services)

## Deployment

Follow these instructions:

In the Dynatrace web UI, go to Deploy Dynatrace → Start Installation, then select Kubernetes
Create tokens and assign a namespace
Modify dynakube.yaml with your configuration
Create a Dynatrace cluster:
kind create cluster --name dt-cluster
Create the namespace:
kubectl create namespace dynatrace
Create a label (recommended):
kubectl label namespace default dynatrace.com/monitoring=true
Create a Kubernetes secret using the tokens you previously created:

kubectl -n dynatrace create secret generic dynakube \
  --from-literal="apiToken=<YOUR_API_TOKEN>" \
  --from-literal="dataIngestToken=<YOUR_DATA_INGEST_TOKEN>"

Install Dynatrace Operator:
kubectl apply -f https://github.com/Dynatrace/dynatrace-operator/releases/latest/download/kubernetes.yaml


License
This project is licensed under the MIT License.
