
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Checking Python version...'

                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" --version'

                echo 'Running Python application...'

                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat 'docker build -t localhost:5000/abh-app:%BUILD_NUMBER% -t localhost:5000/abh-app:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image to registry...'

                bat 'docker push localhost:5000/abh-app:%BUILD_NUMBER%'

                bat 'docker push localhost:5000/abh-app:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
            echo 'Docker image successfully pushed to local registry.'
        }

        failure {
            echo 'Pipeline failed! Check Console Output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
