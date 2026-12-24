
pipeline {
    agent any

    triggers {
        pollSCM('H/1 * * * *')
    }

    environment {
        IMAGE_NAME = 'task-tracker'
        MINIKUBE_PROFILE = 'minikube'
    }

    stages {
        stage('Build and Test') {
            steps {
                echo 'Building Task Tracker Application...'
                sh '''
                    chmod +x mvnw
                    ./mvnw clean test
                '''
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker Image...'
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker images ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Load Image into Minikube') {
            steps {
                echo 'Loading image into Minikube...'
                sh '''
                    minikube -p ${MINIKUBE_PROFILE} image load ${IMAGE_NAME}:${BUILD_NUMBER}

                    echo "Verifying image inside Kubernetes node..."
                    minikube -p ${MINIKUBE_PROFILE} ssh -- sudo crictl images | grep "${IMAGE_NAME}" | grep "${BUILD_NUMBER}"
                '''
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                echo 'Deploying application to Kubernetes...'
                sh '''
                    kubectl set image deployment/task-tracker task-tracker=${IMAGE_NAME}:${BUILD_NUMBER}

                    kubectl rollout status deployment/task-tracker --timeout=180s

                    kubectl get pods -l app=task-tracker
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Build, Tests, Docker Image and Kubernetes Deployment completed!'
        }
        failure {
            echo 'FAILED: Check the stage logs for the error.'
        }
    }
}
