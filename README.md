# Automated CI/CD Pipeline to AWS

## Overview

This project demonstrates the automation of testing, building, and deploying a Python Flask application using GitHub Actions, Docker, and AWS EC2. The goal is to reduce manual deployment tasks and improve software delivery efficiency.

## Technologies Used

- Python and Flask
- GitHub Actions
- Docker
- Docker Hub
- AWS EC2
- Linux
- Pytest
- Git and GitHub

## Project Features

- Containerized Python Flask application.
- Automated application testing using Pytest.
- Automated Docker image building and tagging.
- Automatic image publishing to Docker Hub.
- Secure credential management using GitHub Secrets.
- AWS EC2 as the deployment environment.
- Version control using Git and GitHub.

## CI/CD Workflow

1. Source code is pushed to GitHub.
2. GitHub Actions automatically triggers the pipeline.
3. Application dependencies are installed.
4. Automated application tests are executed.
5. A Docker image is built if all tests pass.
6. The Docker image is tagged and pushed to Docker Hub.
7. The intended deployment stage pulls the updated image
   and runs the application on AWS EC2.

## Project Structure

.github/
    workflows/
        cicd.yml
app.py
test_app.py
Dockerfile
requirements.txt
.gitignore
README.md
