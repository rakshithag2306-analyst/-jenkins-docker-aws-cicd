pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('Automated Testing') {
            steps {
                sh '''
                    echo "Checking application files..."

                    test -f app/index.html
                    test -f app/style.css
                    test -f app/Dockerfile

                    grep -q "DevOps CI/CD Pipeline" app/index.html

                    echo "All application tests passed!"
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t devops-cicd-app:${BUILD_NUMBER} ./app'
            }
        }

        stage('Docker Hub Push') {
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
            echo 'CI/CD PIPELINE COMPLETED SUCCESSFULLY!'
        }

        failure {
            echo 'PIPELINE FAILED!'
        }
    }
}
