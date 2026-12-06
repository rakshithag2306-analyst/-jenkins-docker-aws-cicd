pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'devops-cicd-app'
        DOCKERHUB_USER = 'rakshithagopalakrishnan'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t devops-cicd-app:${BUILD_NUMBER} ./app'
            }
        }

        stage('Docker Hub Login & Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login \
                        -u "$DH_USER" --password-stdin

                        docker tag devops-cicd-app:${BUILD_NUMBER} \
                        "$DH_USER/devops-cicd-app:${BUILD_NUMBER}"

                        docker push "$DH_USER/devops-cicd-app:${BUILD_NUMBER}"

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker Hub Push Successful!'
        }

        failure {
            echo 'Docker Hub Push Failed!'
        }
    }
}
