pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('Environment Check') {
            steps {
                sh 'git --version'
                echo 'Environment check completed'
            }
        }

        stage('Build Status') {
            steps {
                echo 'Jenkins CI Pipeline executed successfully'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }

        failure {
            echo 'BUILD FAILED!'
        }
    }
}
