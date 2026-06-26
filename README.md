# Backend Challenge – Matrix Operations Deployed in Kubernetes using CircleCi/CICD 

![Go](https://img.shields.io/badge/Go-1.20+-blue.svg)
![Docker](https://img.shields.io/badge/Docker-Enabled-blue.svg)
![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-green.svg)
![Helm](https://img.shields.io/badge/Helm-Deployed-orange.svg)
![CI/CD](https://img.shields.io/badge/CI%2FCD-CircleCI-brightgreen.svg)

---

## 📌 Overview

This project is a **production-ready Go microservice** that processes matrix data from CSV uploads and exposes REST endpoints for matrix operations.

While fulfilling the backend challenge requirements, this solution has been **extended to demonstrate real-world engineering practices**, including:

- CI/CD automation using CircleCI  
- Containerization with Docker  
- Kubernetes orchestration via AWS EKS  
- Helm-based deployment strategy  

---

## 🧠 Supported Operations

Given a square matrix CSV:

``` id="pi1d36"
1,2,3
4,5,6
7,8,9
```

| Operation   | Endpoint     | Output |
|------------|-------------|--------|
| Echo       | `/echo`     | Original matrix |
| Invert     | `/invert`   | Transposed matrix |
| Flatten    | `/flatten`  | Single row |
| Sum        | `/add`      | 45 |
| Multiply   | `/multiply` | 362880 |

---

## 🏗️ Architecture

``` id="arch001"
GitHub → CircleCI → Docker Build → Container Registry → Helm → AWS EKS → LoadBalancer URL
```

---

## 📂 Project Structure

``` id="8cdb5n"
.
├── main.go                # Entry point (HTTP server & handlers)
├── main_test.go           # Unit Test
├── matrix.csv             # Sample input file
├── helm/                  # Helm chart for Kubernetes deployment
├── .circleci/             # CircleCI pipeline configuration
├── Dockerfile             # To build Docker image in CI
├── static/                # Web application UI
└── README.md
```

---

## ⚙️ Local Setup (Optional)

### Prerequisites
- Go 1.20+
- Download this project from Google-Drive or Github

## Run locally - From project root directory

### Download Dependencies
```bash id="u1eyjd1"
go mod tidy
```

### Run Unit tests
```bash id="u1eyjd3"
go test -v ./...
```

### Run Go Application
```bash id="u1eyjd2"
go run .
```

### Test endpoint
```bash id="6vxo9u"
mac:
    curl -F 'file=@<path-of-the-file>/matrix.csv' "http://localhost:8080/echo"

windows:
    curl -X POST -F "file=@<path-of-the-file>\matrix.csv" "http://k8s-default-matrixse-380769645e-830362ed4fae9db2.elb.us-east-2.amazonaws.com/add"
```

---

## 🌐 API Usage

All endpoints:
``` id="8ia0m5"
POST multipart/form-data
Key: file
Value: CSV file
```

# ☁️ CI/CD Pipeline (CircleCI → EKS)

This project includes a **fully automated CI/CD pipeline**:


## 🚀 Live Deployment 
Instead of running locally, the service is deployed on AWS EKS.
``` id="6kicyj2"
http://k8s-default-matrixse-380769645e-830362ed4fae9db2.elb.us-east-2.amazonaws.com/m
```

## Test From UI (Recommended Testing Method)
http://k8s-default-matrixse-380769645e-830362ed4fae9db2.elb.us-east-2.amazonaws.com/ui

## Test With CURL
``` id="6kicyj3"
curl -F 'file=@matrix.csv' "http://k8s-default-matrixse-380769645e-830362ed4fae9db2.elb.us-east-2.amazonaws.com/flatten"
```
---

## ⚠️ Validation & Error Handling

- Input must be a **square matrix**  
- Values must be **integers**  

## All Resources to Test

- Pull Docker Image from Docker-hub & Run With Docker:
    Docker hub: https://hub.docker.com/r/narsi24/matrix-service
- Download HTML file for a Local Web application and open in Browser:
    Github: https://github.com/narsi97/matrix-service/blob/main/static/index.html
- Access FE Application API Deployed in EKS via Browser:
    http://k8s-default-matrixse-380769645e-830362ed4fae9db2.elb.us-east-2.amazonaws.com/ui
- Download and Setup from Github:
    git clone https://github.com/narsi97/matrix-service.git
- Explore Application's CI/CD in Circle-CI
    https://app.circleci.com/projects/github/narsi97/matrix-service
---