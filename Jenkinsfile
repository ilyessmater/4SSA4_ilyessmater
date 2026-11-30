// Pipeline CI/CD : GitHub -> Maven -> tests (MySQL) -> SonarQube -> npm -> Docker Hub
pipeline {
    agent any

    environment {
        // Compte Docker Hub (identifiants Jenkins de type "Username with password", id = dockerhub-creds)
        DOCKERHUB_CREDS = credentials('dockerhub-creds')
        // Nom de l'image au format demandé : nomprenom_classe_nomProjet (en minuscules pour Docker)
        IMAGE_NAME      = 'ilyessmater_4ssa4_gestionprojets'
        DOCKERHUB_USER  = 'ilyessmater'
        SONAR_PROJECT_KEY = 'ilyessmater_4ssa4_gestionprojets'
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Backend (Maven)') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw -B clean package -DskipTests'
                }
            }
        }

        stage('Tests Backend (MySQL)') {
            steps {
                // Le test contextLoads a besoin d'une base MySQL : on en démarre une temporaire
                sh 'docker rm -f mysql-ci || true'
                sh 'docker run -d --name mysql-ci -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db -p 3306:3306 mysql:8.0'
                sh 'until docker exec mysql-ci mysqladmin ping -h 127.0.0.1 -uroot -proot --silent; do sleep 3; done'
                dir('backend') {
                    sh './mvnw -B verify'
                }
            }
            post {
                always {
                    junit 'backend/target/surefire-reports/*.xml'
                    sh 'docker rm -f mysql-ci || true'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                // Nécessite un serveur SonarQube configuré dans Jenkins (Manage Jenkins > System, nom "SonarQube")
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh "./mvnw -B sonar:sonar -Dsonar.projectKey=${SONAR_PROJECT_KEY}"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Frontend (npm)') {
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run build -- --configuration production'
                }
            }
        }

        stage('Build & Push Docker Images') {
            steps {
                sh 'echo "$DOCKERHUB_CREDS_PSW" | docker login -u "$DOCKERHUB_CREDS_USR" --password-stdin'
                sh "docker build -t ${DOCKERHUB_USER}/${IMAGE_NAME}-backend:${BUILD_NUMBER} -t ${DOCKERHUB_USER}/${IMAGE_NAME}-backend:latest backend"
                sh "docker build -t ${DOCKERHUB_USER}/${IMAGE_NAME}-frontend:${BUILD_NUMBER} -t ${DOCKERHUB_USER}/${IMAGE_NAME}-frontend:latest frontend"
                sh "docker push ${DOCKERHUB_USER}/${IMAGE_NAME}-backend:${BUILD_NUMBER}"
                sh "docker push ${DOCKERHUB_USER}/${IMAGE_NAME}-backend:latest"
                sh "docker push ${DOCKERHUB_USER}/${IMAGE_NAME}-frontend:${BUILD_NUMBER}"
                sh "docker push ${DOCKERHUB_USER}/${IMAGE_NAME}-frontend:latest"
            }
            post {
                always {
                    sh 'docker logout || true'
                }
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'backend/target/*.jar, frontend/dist/frontend/browser/**', fingerprint: true
            }
        }
    }
}
