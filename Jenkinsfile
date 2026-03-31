pipeline {
    agent any

    environment {
        APP_NAME = "simple-node-app"
        CONTAINER_NAME = "simple-node-container"
        PORT = "3000"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/dhanwamuggu08-tech/git.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${APP_NAME} .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                    docker stop ${CONTAINER_NAME} || true
                    docker rm ${CONTAINER_NAME} || true
                '''
            }
        }

        stage('Run New Container') {
            steps {
                sh '''
                    docker run -d \
                    --name ${CONTAINER_NAME} \
                    -p ${PORT}:${PORT} \
                    ${APP_NAME}
                '''
            }
        }
    }

    post {
        success {
            echo 'App deployed successfully on port 3000'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}