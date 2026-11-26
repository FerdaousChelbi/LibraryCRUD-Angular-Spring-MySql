pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'ferdaouschelbi'
        IMAGE_NAME     = "${DOCKERHUB_USER}/librarycrud-backend"
        IMAGE_TAG      = '1.0.0'
    }

    stages {
        stage('Build Maven') {
            steps {
                // -B : mode batch (logs lisibles, sans les lignes "Progress")
                sh 'mvn -B clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
