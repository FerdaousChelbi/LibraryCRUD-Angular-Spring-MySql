pipeline {
    agent any

    stages {
        stage('Build Maven') {
            steps {
                sh 'mvn -B clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                // Construit les 3 images (mysql, backend, frontend) décrites dans docker-compose.yml
                sh 'docker compose build'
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
                        docker compose push
                    '''
                }
            }
        }

        stage('Deploy (Docker Compose)') {
            steps {
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    for i in $(seq 1 30); do
                        code=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8082/api/books || true)
                        if [ "$code" = "200" ] || [ "$code" = "204" ]; then
                            echo "Backend OK (HTTP $code)"
                            break
                        fi
                        echo "En attente du backend... ($i/30)"
                        sleep 5
                        if [ "$i" = "30" ]; then
                            docker compose logs --tail=50 backend
                            exit 1
                        fi
                    done
                    curl -sf http://localhost:8081 > /dev/null && echo "Frontend OK"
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
