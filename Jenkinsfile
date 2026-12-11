
pipeline {
    agent any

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
                echo 'Docker image built successfully'
            }
        }

        stage('Test') {
            steps {
                bat 'docker image inspect myapp:latest'
                echo 'Build test completed'
            }
        }

        stage('Deploy') {
            steps {
                bat 'docker rm -f myapp-container'
                bat 'docker run -d --name myapp-container -p 8081:80 myapp:latest'
                echo 'Application deployed successfully'
            }
        }
    }
}
