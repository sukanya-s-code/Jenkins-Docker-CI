
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"

        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"

        DOCKER = "C:\\Program Files\\Docker\\Docker\\resources\\bin\\docker.exe"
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

                bat '"%PYTHON%" --version'

                echo 'Running Python application...'

                bat '"%PYTHON%" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Checking Docker version...'

                bat '"%DOCKER%" --version'

                echo 'Checking Docker Engine...'

                bat '"%DOCKER%" info'

                echo 'Building Docker image...'

                bat '"%DOCKER%" build -t localhost:5000/abh-app:%BUILD_NUMBER% -t localhost:5000/abh-app:latest .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image to local registry...'

                bat '"%DOCKER%" push localhost:5000/abh-app:%BUILD_NUMBER%'

                bat '"%DOCKER%" push localhost:5000/abh-app:latest'
            }
        }
    }

    post {

        success {
            echo '===================================='
            echo 'PIPELINE EXECUTED SUCCESSFULLY!'
            echo '===================================='

            echo "Docker Image: localhost:5000/abh-app:latest"

            echo "Build Number: ${BUILD_NUMBER}"
        }

        failure {
            echo 'PIPELINE FAILED!'
            echo 'Please check Jenkins Console Output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
