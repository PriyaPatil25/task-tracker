
// GitHub webhook automatic CI test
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

    }

    post {
        success {
            echo 'Build and Tests Successful!'
        }

        failure {
            echo 'Build or Tests Failed!'
        }
    }
}
