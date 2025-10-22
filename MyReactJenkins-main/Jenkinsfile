pipeline {
    agent any

    environment {
        IMAGE_NAME = "hariniregu/reactsample"
        TAG = "latest"
        CONTAINER_NAME = "reverent_feynman"
        HOST_PORT = "5177"
        CONTAINER_PORT = "5173"
    }

    stages {
        stage('Pull Docker Image') {
            steps {
                script {
                    echo "Pulling Docker image ${IMAGE_NAME}:${TAG}"
                    sh "docker pull ${IMAGE_NAME}:${TAG} || echo 'Using local image if available...'"
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    echo "Stopping and removing existing container if any..."
                    sh "docker stop ${CONTAINER_NAME} || true"
                    sh "docker rm ${CONTAINER_NAME} || true"

                    echo "Running Docker container ${CONTAINER_NAME}"
                    sh "docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:${CONTAINER_PORT} ${IMAGE_NAME}:${TAG}"
                }
            }
        }
    }
}