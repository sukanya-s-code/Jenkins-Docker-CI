
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe app.py"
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
                echo 'Building Docker image...'

                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image to local registry...'

                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"

                bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Docker Image: ${REGISTRY}/${IMAGE_NAME}:latest"
            echo "Build Tag: ${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed! Check the Console Output for errors."
        }

        always {
            echo "Jenkins pipeline execution completed."
        }
    }
}
