
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE_NAME = 'devops-web'
        CONTAINER_NAME = 'devops-web'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Validate Application') {
            steps {
                echo 'Checking application files'
                sh '''
                    ls -la
                    test -s index.html
                    echo "Application validation successful"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                echo 'Deploying application container'
                sh '''
                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                    --name ${CONTAINER_NAME} \
                    -p 8081:80 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Test Application') {
            steps {
                echo 'Testing application'
                sh '''
                    sleep 3
                    curl -f http://localhost:8081
                    echo "Application is running successfully"
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD PIPELINE SUCCESSFUL!'
        }

        failure {
            echo 'CI/CD PIPELINE FAILED!'
        }
    }
}

