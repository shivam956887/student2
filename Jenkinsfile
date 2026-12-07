pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "shivam225/devops-lab-app"
        CONTAINER_NAME = "jenkins-deployed-app"
    }

    stages {
        stage('GitHub Source Code Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/shivam956887/student2.git'
            }
        }

        stage('Python Code Validation') {
            steps {
                sh '''
                python3 -m py_compile app.py test_app.py
                pip3 install -r requirements.txt pytest --break-system-packages || pip3 install -r requirements.txt pytest
                pytest
                '''
            }
        }

        stage('Docker Image Build') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} -t ${DOCKER_IMAGE}:latest .'
            }
        }

        stage('Docker Image Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                    echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                    docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                    docker push ${DOCKER_IMAGE}:latest
                    '''
                }
            }
        }

        stage('Application Deployment') {
            steps {
                sh '''
                docker stop ${CONTAINER_NAME} || true
                docker rm ${CONTAINER_NAME} || true
                docker run -d --name ${CONTAINER_NAME} -p 5000:5000 ${DOCKER_IMAGE}:latest
                '''
            }
        }

        stage('Build Verification') {
            steps {
                sh '''
                sleep 3
                curl -f http://localhost:5000 || docker exec ${CONTAINER_NAME} python3 -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000').read().decode())"
                '''
            }
        }
    }
}