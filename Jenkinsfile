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
                sh 'pwd'
                sh 'ls -la'
                sh 'test -f app.py'
                sh 'test -f Dockerfile'
                echo 'Source files verified successfully!'
            }
        }
    }
}
