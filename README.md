# DevOps CI/CD Automation Project

## Project Overview
This project demonstrates an automated CI/CD pipeline using Jenkins, GitHub, and Docker.

The pipeline automates the process of retrieving source code, building the application, and deploying it using Docker.

## Technologies Used
- Git
- GitHub
- Jenkins
- Docker
- HTML
- CSS

## Architecture

## Project Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[Jenkins CI/CD Pipeline]
    C --> D[Source Code Checkout]
    D --> E[Build Application]
    E --> F[Docker Image]
    F --> G[Docker Container]
    G --> H[Running Web Application]

## CI/CD Workflow

1. Developer pushes code to GitHub.
2. Jenkins checks the GitHub repository.
3. Jenkins pipeline starts automatically when changes are detected.
4. Jenkins builds the application.
5. Docker creates the application image.
6. Application runs inside a Docker container.

## Key Features

- Automated CI/CD pipeline
- GitHub source code management
- Docker containerization
- Jenkins pipeline automation
- Automated source code monitoring

## Learning Outcomes

- Understanding CI/CD concepts
- Jenkins pipeline configuration
- Git and GitHub integration
- Docker image creation
- Container management