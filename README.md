# Cloud Computing Assignment 2: Flask & MongoDB on Kubernetes

This repository contains the source code and configuration files for a multi-tier web application deployed on Kubernetes as part of the NYU Cloud Computing course.

The project demonstrates a full containerization and orchestration workflow using Docker and Minikube.

## Features Demonstrated
- **Docker Containerization**: The Flask application is packaged into a portable Docker image.
- **Kubernetes Deployment**: The application and database are deployed as pods, services, and deployments.
- **Persistent Storage**: MongoDB uses a PersistentVolumeClaim to ensure data is not lost.
- **Scaling**: The application tier can be scaled up or down with a single command.
- **Self-Healing**: Kubernetes automatically restarts pods that fail.
- **Zero-Downtime Rolling Updates**: The application can be updated to a new version without interrupting service.

## How to Run This Project

**Prerequisites:**
- Docker
- Minikube
- kubectl

**Instructions:**
1.  **Clone the repository:**
    ```
    git clone https://github.com/divitejokashyap1/nyu-cloud-assignment-2.git
    cd nyu-cloud-assignment-2
    ```
2.  **Start Minikube:**
    ```
    minikube start
    ```
3.  **Build the Docker image within Minikube's environment:**
    ```
    eval $(minikube docker-env)
    docker build -t tejokashyapdivi/flask-app:latest ./frontend
    ```
4.  **Deploy all Kubernetes resources:**
    ```
    kubectl apply -f ./other-scripts/
    ```
5.  **Access the application:**
    ```
    minikube service flask-service --url
    ```
