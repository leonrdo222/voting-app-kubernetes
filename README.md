# Kubernetes Voting Application

A cloud-native, microservices-based voting application deployed on Kubernetes using Deployments and Services.  
This project demonstrates scalable application design, container orchestration, and hands-on Kubernetes operations in a local development environment.

---

## 📌 Project Overview

This project implements a distributed voting system composed of multiple loosely coupled microservices.  
Each component is containerized with Docker and orchestrated using Kubernetes, enabling scalability, resilience, and simplified lifecycle management.

The application follows modern cloud-native principles such as separation of concerns, service discovery, and self-healing infrastructure.

---

## 🏗 Architecture Diagram

**Kubernetes Voting Application – Microservices Architecture**

<img width="476" height="509" alt="Kubernetes Voting Application – Microservices Architecture" src="https://github.com/user-attachments/assets/350baf1e-1811-45a7-8802-18e5a3ff390d" />

---

## 🧩 Application Components

The system consists of the following services:

- **Vote App**  
  Frontend interface that allows users to cast votes.

- **Result App**  
  Frontend interface that displays voting results in real time.

- **Worker Service**  
  Background processor responsible for consuming votes from Redis and persisting them to the database.

- **Redis**  
  In-memory data store used as a message queue between the Vote App and the Worker.

- **PostgreSQL Database**  
  Persistent storage for vote records.

Each component runs in its own container and is managed by a dedicated Kubernetes Deployment.

---

## 🛠 Technologies Used

- Kubernetes
- Docker
- Minikube (local Kubernetes cluster)
- kubectl
- Redis
- PostgreSQL
- Python / Node.js (application services)

---

## 🚀 Deployment Strategy

- All application components are deployed using **Kubernetes Deployments**, providing:
  - Horizontal scalability
  - Self-healing through automatic pod replacement
  - Zero-downtime rolling updates

- Internal communication between services is handled via **ClusterIP Services**.

- External access to frontend services during local development is provided using **kubectl port-forward**, which works reliably on Windows environments running Minikube with the Docker driver.

---

## 📂 Repository Structure

.
├── deployments/
│ ├── vote-deployment.yaml
│ ├── result-deployment.yaml
│ ├── worker-deployment.yaml
│ ├── redis-deployment.yaml
│ └── db-deployment.yaml
│
├── services/
│ ├── vote-service.yaml
│ ├── result-service.yaml
│ ├── redis-service.yaml
│ └── db-service.yaml
│
├── README.md
└── .gitignore

yaml
Copy code

---

## ⚙️ Prerequisites

Ensure the following tools are installed on your system:

- Docker
- Minikube
- kubectl
- Git

---

## ▶️ How to Run Locally


```bash
minikube start --driver=docker
2. Deploy Kubernetes Resources
bash
Copy code
kubectl apply -f deployments/
kubectl apply -f services/
🌐 Access the Applications
Open two separate terminal windows and run the following commands:

### Vote Application
bash
Copy code
kubectl port-forward svc/vote 8080:8080
Result Application
bash
Copy code
kubectl port-forward svc/result 8081:8081
Then open your browser and visit:

Vote App: http://localhost:8080

Result App: http://localhost:8081

🔍 Verification Steps
Open the Vote App and submit votes.

Open the Result App.

Refresh the Result page and confirm votes are reflected correctly.

Successful updates confirm proper communication between all services.

🧠 Key Learnings
Kubernetes YAML strictness (indentation, casing, schema validation)

Difference between Pods and Deployments

Kubernetes Service types and access strategies

Debugging API version and selector mismatches

Handling Windows + Minikube networking limitations

Clean resource teardown and redeployment practices

🧹 Cleanup
To delete all deployed Kubernetes resources:

bash
Copy code
kubectl delete all --all
kubectl delete configmap --all
kubectl delete secret --all
To completely reset the Minikube cluster:

bash
Copy code
minikube delete
📈 Future Improvements
Add Ingress for unified application access

Implement Horizontal Pod Autoscaling (HPA)

Add liveness and readiness probes

Introduce a CI/CD pipeline for automated validation and deployment

Package manifests using Helm or Kustomize

👤 Author
Leonardo
Kubernetes & DevOps Enthusiast
