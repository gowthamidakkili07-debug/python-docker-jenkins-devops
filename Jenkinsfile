
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Source') {
            steps {
                sh 'test -f app.py'
                sh 'test -f Dockerfile'
                sh 'test -f test_app.py'
                echo 'Source files verified successfully!'
            }
        }

        stage('Automated Test') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                    .venv/bin/pytest -v
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python-devops-app:${BUILD_NUMBER} .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images python-devops-app'
                echo 'Docker image built successfully!'
            }
        }
    }
}

