pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Fetch Code') {
            steps {
                checkout scm
                echo 'Source code fetched successfully'
            }
        }

        stage('Build') {
            steps {
                bat 'docker build -t myapp:latest .'
            }
        }

        stage('Test') {
            steps {
                bat 'docker run --rm myapp:latest nginx -t'
            }
        }

        stage('Deploy') {
            steps {
                bat 'docker rm -f myapp-container || exit /b 0'
                bat 'docker run -d --name myapp-container -p 8081:80 myapp:latest'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
    }
}
