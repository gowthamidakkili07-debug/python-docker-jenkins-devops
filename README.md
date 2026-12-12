# Python Application with Docker and Jenkins CI/CD on AWS EC2

## Project Overview

This project demonstrates an automated CI/CD pipeline for a Python Flask application using Jenkins, Docker, GitHub, Docker Hub, and AWS EC2.

Whenever new code is pushed to GitHub, Jenkins automatically detects the change, runs tests, builds a Docker image, pushes the image to Docker Hub, and deploys the updated application to an AWS EC2 instance.

## Technologies Used

- **Python Flask** – Web application
- **Git and GitHub** – Source code management
- **Jenkins** – CI/CD automation
- **Pytest** – Automated testing
- **Docker** – Application containerization
- **Docker Hub** – Docker image registry
- **AWS EC2** – Application hosting
- **Linux Ubuntu** – Development and server environment
- **Gunicorn** – Python application server
- **Cloudflare Tunnel** – Temporary public access to local Jenkins for GitHub webhook testing

## Architecture

GitHub → Jenkins → Automated Testing → Docker Build → Docker Hub → AWS EC2 → Live Application

## Application Features

- Flask-based Python web application.
- Automated application testing using Pytest.
- Docker image creation.
- Docker image publishing to Docker Hub.
- GitHub webhook integration with Jenkins.
- Automatic deployment to AWS EC2.
- Updated application versions deployed after GitHub pushes.

## CI/CD Pipeline Stages

1. **Checkout:** Jenkins retrieves the latest source code from GitHub.
2. **Verify Source:** Checks that required project files exist.
3. **Automated Test:** Creates a Python virtual environment, installs dependencies, and runs Pytest.
4. **Build Docker Image:** Builds a Docker image using the Dockerfile.
5. **Verify Docker Image:** Checks the generated Docker image.
6. **Push Image to Docker Hub:** Pushes the versioned image and `latest` tag.
7. **Deploy to EC2:** Connects to AWS EC2 through SSH, pulls the latest build image, replaces the existing container, and starts the updated application.

## GitHub Repository

https://github.com/gowthamidakkili07-debug/python-docker-jenkins-devops

## Docker Hub Repository

https://hub.docker.com/r/gowthamidakkili/python-devops-app
## Project Documentation

https://github.com/gowthamidakkili07-debug/python-docker-jenkins-devops/blob/main/Project%20Documentation_%20Python%20Application%20with%20Docker%20and%20Jenkins%20CI_CD.pdf

## Run the Application Locally

### 1. Clone the repository

```bash
git clone https://github.com/gowthamidakkili07-debug/python-docker-jenkins-devops.git
cd python-docker-jenkins-devops
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run automated tests

```bash
pytest -v
```

### 5. Start the application

```bash
python app.py
```

Open `http://localhost:5000` in your browser.

## Run with Docker

### 1. Build the Docker image

```bash
docker build -t python-devops-app .
```

### 2. Run the container

```bash
docker run -d --name python-devops-app -p 5000:5000 python-devops-app
```

Open `http://localhost:5000` in your browser.

## Jenkins and AWS Deployment

The Jenkins pipeline uses configured Jenkins credentials for Docker Hub authentication and SSH access to the EC2 instance.

Required configuration:

- Jenkins installed and configured.
- Docker CLI available to the Jenkins agent.
- GitHub repository connected to the Jenkins pipeline.
- GitHub webhook configured to trigger builds.
- Docker Hub credentials stored securely in Jenkins.
- EC2 SSH private key stored securely in Jenkins.
- Docker installed on the EC2 instance.
- EC2 security group configured to allow HTTP traffic on port 80 and restricted SSH access.

**Security note:** Never commit passwords, access tokens, or SSH private keys to GitHub. Store credentials securely in Jenkins.

## CI/CD Verification

The pipeline was tested successfully:

- GitHub push automatically triggered Jenkins.
- Automated tests passed.
- Docker image was built and pushed to Docker Hub.
- Updated image was deployed to AWS EC2.
- The live website displayed the updated application response after deployment.

## Learning Outcomes

Through this project, I gained hands-on experience with:

- Linux and Git commands.
- Python application development and testing.
- Docker image creation and container management.
- Jenkins pipeline creation using Jenkinsfile.
- GitHub webhook integration.
- Docker Hub image publishing.
- SSH-based deployment to AWS EC2.
- End-to-end CI/CD automation.

## Author

DevOps Learning Project – Python Application with Docker and Jenkins CI/CD
