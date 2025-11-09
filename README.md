# Telecom App Project

This project demonstrates a **microservices-based Telecom application** with **Customer Service** and **Billing Service**. It includes a **CI/CD pipeline using Jenkins** and uses **Docker containers** for service deployment. The project is integrated with GitHub for version control and automated builds.

---

## Table of Contents

- [Project Overview](#project-overview)  
- [Microservices](#microservices)  
- [Prerequisites](#prerequisites)  
- [Project Setup](#project-setup)  
- [Docker Setup](#docker-setup)  
- [Running Services Locally](#running-services-locally)  
- [Jenkins CI/CD Pipeline](#jenkins-cicd-pipeline)  
- [Testing Services](#testing-services)  
- [GitHub Integration](#github-integration)  
- [Full Setup Commands](#full-setup-commands)  

---

## Project Overview

This project consists of two services:

1. **Customer Service** (`customer-service`)  
   - Maintains customer information.  
   - Provides APIs to get customer data.  

2. **Billing Service** (`billing-service`)  
   - Calculates bills based on customer status.  
   - Calls Customer Service API to retrieve customer data.  

The services communicate over HTTP using REST APIs.

---

## Microservices

### Customer Service

- Port: `5000`  
- API Endpoints:
  - `GET /customers` → List all customers
  - `GET /customers/<id>` → Get a specific customer

### Billing Service

- Port: `5001`  
- API Endpoints:
  - `GET /bill/<customer_id>` → Get the bill for a customer

---

## Prerequisites

Before starting, ensure the following are installed:

- [Docker](https://www.docker.com/get-started)  
- [Docker Compose](https://docs.docker.com/compose/install/)  
- [Git](https://git-scm.com/downloads)  
- [Jenkins](https://www.jenkins.io/download/)  
- [Python 3.9+](https://www.python.org/downloads/)  
- [ngrok](https://ngrok.com/) (for exposing Jenkins to GitHub webhook)

---

## Project Setup

1. Clone the GitHub repository:

```bash
git clone https://github.com/hmankitha/Telecom-app-project.git
cd Telecom-app-project

    Verify the project structure:

Telecom-app-project/
├── customer-service/
│   ├── app.py
│   └── requirements.txt
├── billing-service/
│   ├── app.py
│   └── requirements.txt
├── docker-compose.yml
└── README.md

Docker Setup
Build Docker Images

docker-compose -f docker-compose.yml build

Start Services in Detached Mode

docker-compose -f docker-compose.yml up -d

Stop Services

docker-compose -f docker-compose.yml down

Check Running Containers

docker ps

Running Services Locally

    Customer Service:

curl http://localhost:5000/customers
curl http://localhost:5000/customers/1

    Billing Service:

curl http://localhost:5001/bill/1

Jenkins CI/CD Pipeline
Jenkins Setup

    Run Jenkins in Docker:

docker run -d -p 8080:8080 -p 50000:50000 --name jenkins \
-v jenkins_home:/var/jenkins_home \
-v /var/run/docker.sock:/var/run/docker.sock \
jenkins/jenkins:lts

    Open Jenkins via browser:

http://localhost:8080

    Unlock Jenkins using the initial admin password:

sudo cat jenkins_home/secrets/initialAdminPassword

    Install recommended plugins and create your admin user.

Jenkins Pipeline (Declarative)

Pipeline script for the project:

pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = "telecom-app"
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/hmankitha/Telecom-app-project.git'
            }
        }

        stage('Build & Start Services') {
            steps {
                sh '''
                docker-compose -f docker-compose.yml down
                docker-compose -f docker-compose.yml build
                docker-compose -f docker-compose.yml up -d
                '''
            }
        }

        stage('Test Customer Service') {
            steps {
                sh 'sleep 5 && curl -s http://localhost:5000/customers/1'
            }
        }

        stage('Test Billing Service') {
            steps {
                sh 'sleep 5 && curl -s http://localhost:5001/bill/1'
            }
        }
    }

    post {
        always {
            echo "Pipeline finished."
        }
        failure {
            echo "Something went wrong! Check logs."
        }
    }
}

    Save this as Jenkinsfile in the repository root.

    Configure a GitHub webhook to trigger the pipeline on push.

Testing Services

    Ensure containers are running:

docker ps

    Test Customer Service:

curl http://localhost:5000/customers/1

    Test Billing Service:

curl http://localhost:5001/bill/1

GitHub Integration

    Set up a GitHub repository:

        URL: https://github.com/hmankitha/Telecom-app-project.git

    Push code to GitHub:

git add .
git commit -m "Initial commit"
git push origin main

    Configure GitHub webhook:

        URL: http://<ngrok-generated-url>/github-webhook/

        Content type: application/json

        Trigger: Just the push event

    Jenkins will automatically trigger the pipeline on push.

Full Setup Commands (From Scratch)
1. Docker Services

# Build images
docker-compose -f docker-compose.yml build

# Start services
docker-compose -f docker-compose.yml up -d

# Stop services
docker-compose -f docker-compose.yml down

# List running containers
docker ps

2. Jenkins in Docker

docker pull jenkins/jenkins:lts

docker run -d -p 8080:8080 -p 50000:50000 --name jenkins \
-v jenkins_home:/var/jenkins_home \
-v /var/run/docker.sock:/var/run/docker.sock \
jenkins/jenkins:lts

# Access Jenkins
http://localhost:8080

# Get initial admin password
sudo cat jenkins_home/secrets/initialAdminPassword

3. ngrok Setup (Expose Jenkins for GitHub webhook)

# Authenticate ngrok
ngrok authtoken 35EWynJ1rFkprIrTqWIwlqVn83U_4iR8b4YALi98DmwxpVE4S

# Start tunnel
ngrok http 8080

    Copy the Forwarding URL (e.g., https://ungored-hyperpersonally-edison.ngrok-free.dev)

    Use it as the Webhook URL in GitHub.

4. GitHub Commands

git clone https://github.com/hmankitha/Telecom-app-project.git
cd Telecom-app-project

# Make changes, e.g., update README
echo "# Test update" >> README.md

git add README.md
git commit -m "Test Jenkins webhook trigger"

# Pull remote changes first (if required)
git pull origin main --rebase

# Push changes
git push origin main

    Jenkins pipeline will run automatically after the push.

Notes

    Ensure ports 5000, 5001, and 8080 are free before running Docker and Jenkins.

    All microservices are containerized, and Jenkins handles CI/CD automatically.

    This setup works fully locally, without AWS or cloud services.

Author

Ankitha H M
DevOps & Microservices Enthusiast
