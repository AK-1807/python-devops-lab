
pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    options {
        timestamps()
    }

    environment {
        DOCKERHUB_USERNAME = 'anoopkumartomar'
        IMAGE_NAME = 'python-devops-lab'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('1. GitHub Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code checked out successfully'
            }
        }

        stage('2. Python Code Validation') {
            steps {
                sh '''
                    python3 -m py_compile app.py
                    echo "Python code validation successful"
                '''
            }
        }

        stage('3. Docker Image Build') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${IMAGE_TAG} .
                '''
                echo 'Docker image built successfully'
            }
        }

        stage('4. Docker Image Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} \
                          ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${IMAGE_TAG}

                        docker push \
                          ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${IMAGE_TAG}

                        docker tag ${IMAGE_NAME}:${IMAGE_TAG} \
                          ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:latest

                        docker push \
                          ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('5. Application Deployment') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        export IMAGE_TAG="${IMAGE_TAG}"

                        docker compose pull

                        docker compose up -d --force-recreate

                        docker logout
                    '''
                }
            }
        }

        stage('6. Build Verification') {
            steps {
                sh '''
                    docker compose ps

                    echo "Checking application health..."

                    for i in $(seq 1 15); do

                        if docker exec python-compose-app \
                          python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" \
                          2>/dev/null; then

                            echo "Application is healthy!"
                            exit 0
                        fi

                        sleep 2
                    done

                    echo "Application verification failed"

                    docker compose logs

                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check console output.'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
