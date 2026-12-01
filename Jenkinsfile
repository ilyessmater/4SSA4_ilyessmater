// Pipeline CI/CD : GitHub -> Build Maven -> Tests (MySQL) -> Docker Build -> Push Docker Hub -> Deploy
pipeline {
    agent any

    environment {
        // Nom de l'image au format demandé : nomprenom_classe_nomProjet (en minuscules pour Docker)
        DOCKERHUB_USER = 'ilyessmater'
        IMAGE_NAME     = 'ilyessmater_4ssa4_gestionprojets'
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git log -1 --oneline'
            }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw -B clean package -DskipTests'
                }
            }
        }

        stage('Tests') {
            steps {
                sh 'docker rm -f mysql-ci || true'
                sh 'docker run -d --name mysql-ci -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db -p 3307:3306 mysql:8.0'
                sh 'until docker exec mysql-ci mysqladmin ping -h 127.0.0.1 -uroot -proot --silent; do sleep 3; done'
                dir('backend') {
                    sh './mvnw -B test -Dspring.datasource.url="jdbc:mysql://127.0.0.1:3307/test_db?createDatabaseIfNotExist=true"'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                    sh 'docker rm -f mysql-ci || true'
                }
            }
        }

        stage('Build Images') {
            steps {
                sh "docker build -t ${DOCKERHUB_USER}/${IMAGE_NAME}-backend:${BUILD_NUMBER} -t ${DOCKERHUB_USER}/${IMAGE_NAME}-backend:latest backend"
                sh "docker build -t ${DOCKERHUB_USER}/${IMAGE_NAME}-frontend:${BUILD_NUMBER} -t ${DOCKERHUB_USER}/${IMAGE_NAME}-frontend:latest frontend"
            }
        }

        stage('Push to Docker Hub') {
            steps {
                // Identifiants Jenkins de type "Username with password" avec ID = dockerhub-creds
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USR',
                    passwordVariable: 'DOCKERHUB_PSW'
                )]) {
                    sh 'echo "$DOCKERHUB_PSW" | docker login -u "$DOCKERHUB_USR" --password-stdin'
                    sh "docker push ${DOCKERHUB_USER}/${IMAGE_NAME}-backend:${BUILD_NUMBER}"
                    sh "docker push ${DOCKERHUB_USER}/${IMAGE_NAME}-backend:latest"
                    sh "docker push ${DOCKERHUB_USER}/${IMAGE_NAME}-frontend:${BUILD_NUMBER}"
                    sh "docker push ${DOCKERHUB_USER}/${IMAGE_NAME}-frontend:latest"
                }
            }
            post {
                always {
                    sh 'docker logout || true'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose -p gestion-projets up -d --remove-orphans'
                sh 'docker compose -p gestion-projets ps'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            echo "Pipeline terminé avec succès. Images publiées sur Docker Hub (${DOCKERHUB_USER}/${IMAGE_NAME}-backend & -frontend) et stack déployée."
        }
        failure {
            echo "Échec du pipeline. Vérifier les logs de l'étape en erreur."
        }
    }
}
