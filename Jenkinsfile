pipeline {
    agent any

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
    }

    post {
        success {
            echo 'Build, Tests and Docker Image Creation Successful!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}
