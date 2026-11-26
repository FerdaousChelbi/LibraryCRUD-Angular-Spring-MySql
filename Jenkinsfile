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
                // Compile et génère target/*.jar (tests ignorés : ils ont besoin de MySQL)
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                // Le "." = contexte de build : dossier contenant le Dockerfile et target/
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }
    }
}
