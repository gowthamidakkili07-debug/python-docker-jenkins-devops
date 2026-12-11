pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code is available in the workspace.'
            }
        }

        stage('Build Information') {
            steps {
                echo 'Python Docker Jenkins project'
                sh 'python3 --version'
                sh 'ls -la'
            }
        }
    }
}
