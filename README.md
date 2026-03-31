# Dockerized Node.js App Deployment on AWS using Terraform

## Project Overview

This project demonstrates how to deploy a simple Node.js application on an AWS EC2 instance using Docker and Terraform.

The workflow of this project is:

1. Create a simple Node.js application
2. Containerize the app using Docker
3. Push the Docker image to Docker Hub
4. Provision AWS infrastructure using Terraform
5. Launch an EC2 instance
6. Install Docker automatically on EC2 using user data
7. Pull the Docker image from Docker Hub
8. Run the application container on port 80
9. Access the application using the EC2 public IP

---

## Project Structure

```bash
git/
├── Dockerfile
├── .dockerignore
├── index.html
├── package.json
├── server.js
└── terraform/
    ├── main.tf
    └── variables.tf