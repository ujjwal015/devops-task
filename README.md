# DevOps Pipeline Project

## Overview
This project demonstrates a basic DevOps pipeline including CI/CD, Docker, and Infrastructure as Code.

## Tech Stack
- Node.js
- Docker
- GitHub Actions
- Terraform

## Application
A simple Express.js application running on port 3000.

## Docker
Build and run:
docker build -t devops-app .
docker run -p 3000:3000 devops-app

## CI/CD
GitHub Actions pipeline includes:
- Code checkout
- Dependency installation
- Application run
- Docker build

##Infrastructure (Terraform)
Terraform configuration is provided to create an AWS EC2 instance.

## Future Improvements
- Add monitoring (Prometheus & Grafana)
- Deploy to AWS EC2
- Add automated testing
