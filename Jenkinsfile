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

        stage('Deploy (Docker Compose)') {
            steps {
                // -d = mode détaché : les conteneurs tournent en arrière-plan
                // et Jenkins passe immédiatement au stage suivant
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }

        stage('Smoke Test') {
            steps {
                // Attend que le backend réponde (max 30 x 5 s = 2 min 30)
                sh '''
                    for i in $(seq 1 30); do
                        code=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8082/api/books || true)
                        if [ "$code" = "200" ] || [ "$code" = "204" ]; then
                            echo "Backend OK (HTTP $code)"
                            exit 0
                        fi
                        echo "En attente du backend... ($i/30)"
                        sleep 5
                    done
                    echo "Backend injoignable"
                    docker compose logs --tail=50 backend
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
