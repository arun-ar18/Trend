AWS DevOps Implementation – Trend Application

Project Overview

This project demonstrates an end-to-end DevOps implementation for deploying the Trend React application using Docker, Jenkins, AWS, Kubernetes, Terraform, Prometheus and Grafana.

The application is containerized using Docker, deployed to Amazon EKS, and automated through a Jenkins CI/CD pipeline integrated with GitHub.

Technology Stack

| Category | Tools |
|---|---|
| Version Control | Git, GitHub |
| Containerization | Docker, Docker Hub |
| CI/CD | Jenkins, GitHub Webhooks |
| Cloud Platform | AWS |
| Infrastructure | Terraform |
| Container Orchestration | Amazon EKS, Kubernetes |
| Monitoring | Prometheus, Grafana |
| Metrics | Metrics Server |

Application Deployment

- Created a Docker image using Nginx Alpine.
- Copied production-ready files from the `dist/` directory into the Nginx web server.
- Published Docker images to Docker Hub.
- Deployed the application to Amazon EKS.
- Configured Kubernetes Deployment and LoadBalancer Service.
- Configured two application replicas.

CI/CD Pipeline – Jenkins

The Jenkins declarative pipeline automates the following stages:

1. Checkout source code from GitHub.
2. Build Docker image.
3. Authenticate with Docker Hub using Jenkins credentials.
4. Push Docker images to Docker Hub.
5. Update AWS EKS kubeconfig.
6. Deploy the latest build to Kubernetes.
7. Verify the Kubernetes deployment and rollout status.

GitHub Webhooks trigger Jenkins automatically when changes are pushed to the repository.

AWS Infrastructure

- AWS EC2 instance hosting Jenkins.
- Amazon EKS cluster: `trend-eks-cluster`.
- AWS Region: `eu-north-1`.
- Two worker nodes.
- Terraform used for infrastructure provisioning.
- IAM role-based AWS access.

Kubernetes Deployment

Kubernetes resources used:

- Deployment: `trend-deployment`
- Service: `trend-service`
- Replicas: 2
- Container image: `arunar86/trend-app`

The application is exposed through an AWS LoadBalancer.

Monitoring – Prometheus and Grafana

Prometheus and Grafana were deployed to the Kubernetes cluster using Helm.

Metrics Server was also configured to provide Kubernetes resource utilization metrics.

Grafana Dashboard

Dashboard name: Trend Kubernetes Monitoring Dashboard

The dashboard contains five monitoring panels:

1. Kubernetes Node CPU Usage (%)
2. Kubernetes Node Memory Usage (%)
3. Kubernetes Running Pods
4. Trend Application Pod CPU Usage
5. Trend Application Pod Memory Usage

Prometheus collects metrics from Kubernetes nodes and application containers. Grafana visualizes these metrics through monitoring dashboards.

Monitoring Architecture

Kubernetes Cluster → Prometheus → Grafana Dashboard

Metrics Server provides additional Kubernetes CPU and memory utilization information through the Metrics API.

Deployment Verification

The following commands were used to verify the deployment:

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get services
kubectl top nodes
kubectl top pods -A
```

Project Outcomes

- Automated Docker image building and publishing.
- Implemented Jenkins CI/CD with GitHub Webhook integration.
- Successfully deployed the Trend application to AWS EKS.
- Configured Kubernetes application replicas and LoadBalancer access.
- Implemented Prometheus and Grafana monitoring.
- Created a five-panel Kubernetes monitoring dashboard.

Author

GitHub: https://github.com/arun-ar18

Project Screenshots

The following screenshots demonstrate the implementation, deployment, CI/CD automation, and monitoring of the Trend application.

1. GitHub Repository

![GitHub Repository](screenshots/1.%20GitHub-Repository.png)

2. Docker Hub – Image Tags

![Docker Hub Image Tags](screenshots/2.%20DockerHub-Image-Tags.png)

3. Jenkins – Pipeline Stages

![Jenkins Pipeline Stages](screenshots/3.%20Jenkins-Pipeline-Stages.png)

4. Jenkins – Build Verification

Build Verification – Screenshot 1**

![Jenkins Build Verification](<screenshots/4.1 Jenkins build verification.png>)

Build Verification – Screenshot 2**

![Jenkins Build Verification](<screenshots/4.2 Jenkins build verification.png>)

5. GitHub Webhook Integration

![GitHub Webhook Success](screenshots/5.%20GitHub-Webhook-Success.png)

6. AWS EKS – Cluster and Worker Nodes

![AWS EKS Cluster](<screenshots/6. AWS-EKS-Cluster-Nodes.png>)

7. AWS LoadBalancer Details

![Trend LoadBalancer](<screenshots/7. Trend LoadBalancer details.png>)

8. Grafana – Kubernetes Monitoring Dashboard

Dashboard Overview – Screenshot 1

![Grafana Dashboard](<screenshots/8.1 Grafana dashboard.png>)

Dashboard Overview – Screenshot 2

![Grafana Dashboard](<screenshots/8.2 Grafana dashboard.png>)

9. Live Trend Application

![Live Trend Application](<screenshots/9. Live Trend Application.png>)
