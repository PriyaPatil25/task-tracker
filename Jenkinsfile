pipeline {
    agent any

    triggers {
        pollSCM('H/1 * * * *')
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
                sh 'docker build -t task-tracker:1.0 .'
            }
        }

        stage('Load Image into Minikube') {
            steps {
                echo 'Loading Docker image into Minikube...'
                sh 'minikube image load task-tracker:1.0'
            }
        }

        stage('Kubernetes Deploy') {
            steps {
                echo 'Deploying Task Tracker to Kubernetes...'
                sh 'kubectl apply -f k8s/deployment.yaml'
                sh 'kubectl apply -f k8s/service.yaml'
                sh 'kubectl rollout restart deployment/task-tracker'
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
