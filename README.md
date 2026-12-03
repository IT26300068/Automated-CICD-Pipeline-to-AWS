Automated CI/CD Pipeline to AWS
Overview
This project demonstrates how to automate the testing, building, and deployment of a Python Flask application using GitHub Actions, Docker, and AWS EC2. The goal is to reduce manual deployment tasks and create a reliable software delivery workflow.
Technologies Used
- Python and Flask
- GitHub Actions
- Docker and Docker Hub
- AWS EC2
- Linux
- Pytest
- Git and GitHub
Project Features
- Containerized Python Flask application
- Automated application testing using Pytest
- Automated Docker image building and publishing to Docker Hub
- Commit-based Docker image versioning
- Secure credential management using GitHub Secrets
- AWS EC2 deployment as the target environment
CI/CD Workflow
1. Source code is pushed to GitHub.
2. GitHub Actions runs automated application tests.
3. If the tests pass, a Docker image is built.
4. The image is tagged and pushed to Docker Hub.
5. The intended deployment stage pulls the updated image and runs the application on AWS EC2.
Project Structure
.github/
  workflows/
    cicd.yml
app.py
test_app.py
Dockerfile
requirements.txt
.gitignore
README.md
