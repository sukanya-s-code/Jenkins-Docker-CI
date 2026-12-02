
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        IMAGE_TAG = "latest"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

       
stage('2. Application Build & Test') {
    steps {
        bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" --version'
        bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
    }
}


        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} is available in the registry."
        }

        failure {
            echo "Pipeline failed! Please check the Jenkins console output."
        }
    }
}
