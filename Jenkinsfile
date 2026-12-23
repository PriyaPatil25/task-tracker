
pipeline {
    agent any

    triggers {
        pollSCM('H/1 * * * *')
    }

    environment {
        IMAGE_NAME = 'task-tracker'
    }

    stages {
        stage('Build and Test') {
            steps {
                echo 'Building Task Tracker Application...'
                sh 'chmod +x mvnw'
                sh './mvnw clean test'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker Image...'
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Load Image into Minikube') {
            steps {
                sh 'minikube image load ${IMAGE_NAME}:${BUILD_NUMBER}'
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                sh 'kubectl set image deployment/task-tracker task-tracker=${IMAGE_NAME}:${BUILD_NUMBER}'
                sh 'kubectl rollout status deployment/task-tracker --timeout=120s'
            }
        }
    }

    post {
        success {
            echo 'Build, Tests, Docker Image and Kubernetes Deployment Successful!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}
