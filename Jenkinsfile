pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "anmolkumar17/devops-lab-app"
        DOCKER_CRED_ID = "dockerhub-creds"
        CONTAINER_NAME = "jenkins-deployed-app"
    }

    stages {
        stage('1. GitHub Source Code Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. Python Code Validation') {
            steps {
                sh 'python3 -m py_compile app.py'
            }
        }

        stage('3. Docker Image Build') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} -t ${DOCKER_IMAGE}:latest ."
            }
        }

        stage('4. Docker Image Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${DOCKER_CRED_ID}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}"
                    sh "docker push ${DOCKER_IMAGE}:latest"
                }
            }
        }

        stage('5. Application Deployment') {
            steps {
                sh "docker rm -f ${CONTAINER_NAME} || true"
                sh "docker run -d --name ${CONTAINER_NAME} -p 5000:5000 ${DOCKER_IMAGE}:latest"
            }
        }

        stage('6. Build Verification') {
            steps {
                sh 'sleep 5'
                sh 'curl -f http://host.docker.internal:5000'
            }
        }
    }
}
