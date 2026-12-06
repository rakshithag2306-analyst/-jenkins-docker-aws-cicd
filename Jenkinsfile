pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('Docker Version') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-cicd-app:${BUILD_NUMBER} ./app'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images'
            }
        }
    }

    post {
        success {
            echo 'Docker Image Build Successful!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}
