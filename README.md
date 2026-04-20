# Kubernetes Python API Demo with Dynatrace Monitoring

## Overview

This repository demonstrates how to deploy and test a Python-based API within a Kubernetes environment, along with integrating application and infrastructure monitoring using Dynatrace.

The project is designed as a simple, reproducible example to help you:

* Deploy a containerized Python API to Kubernetes
* Expose and test API endpoints
* Enable observability with Dynatrace for performance monitoring, tracing, and metrics

## Architecture

The setup consists of the following components:

* **Python API**: A lightweight REST API (e.g., Flask or FastAPI)
* **Docker**: Containerizes the application
* **Kubernetes**: Orchestrates deployment, scaling, and networking
* **Dynatrace**: Provides monitoring, distributed tracing, and performance insights

---

## Prerequisites

Before getting started, ensure you have:

* A running Kubernetes cluster (e.g., Minikube, EKS, GKE, AKS)
* `kubectl` configured to access your cluster
* Docker installed and running
* A Dynatrace environment with API token and tenant URL
* Basic knowledge of Kubernetes resources (Pods, Deployments, Services)

Once deployed, Dynatrace provides:

* **Request tracing** across services
* **CPU/memory metrics** for pods and nodes
* **Service flow visualization**
* **Error rate and response time analysis**

You can explore:

* Service performance dashboards
* Distributed traces for API calls
* Kubernetes workload health

## License
This project is licensed under the MIT License.

## Contributing
Contributions are welcome! Please open an issue or submit a pull request with improvements or fixes.
