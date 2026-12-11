```groovy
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

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin

                        docker tag python-devops-app:${BUILD_NUMBER} $DOCKERHUB_USER/python-devops-app:${BUILD_NUMBER}
                        docker tag python-devops-app:${BUILD_NUMBER} $DOCKERHUB_USER/python-devops-app:latest

                        docker push $DOCKERHUB_USER/python-devops-app:${BUILD_NUMBER}
                        docker push $DOCKERHUB_USER/python-devops-app:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                withCredentials([sshUserPrivateKey(
                    credentialsId: 'ec2-ssh-key',
                    keyFileVariable: 'SSH_KEY',
                    usernameVariable: 'SSH_USER'
                )]) {
                    sh '''
                        ssh -i "$SSH_KEY" \
                            -o IdentitiesOnly=yes \
                            -o StrictHostKeyChecking=accept-new \
                            "$SSH_USER@52.72.147.31" \
                            "bash -s -- '${BUILD_NUMBER}'" <<'REMOTE'
                        set -e

                        IMAGE_TAG="$1"
                        IMAGE="gowthamidakkili/python-devops-app:$IMAGE_TAG"

                        sudo docker pull "$IMAGE"

                        sudo docker rm -f python-devops-app || true

                        sudo docker run -d \
                            --name python-devops-app \
                            -p 80:5000 \
                            --restart unless-stopped \
                            "$IMAGE"

                        echo "Application deployed successfully!"
                        REMOTE
                    '''
                }
            }
        }
    }
}
```