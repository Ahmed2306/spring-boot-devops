pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    environment {
        DOCKERHUB_USER = 'ahmed831'
        REGISTRY_IMAGE = "${DOCKERHUB_USER}/backend-app:latest"
    }

    stages {
        stage('Git - Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn -B clean package'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t backend-app:latest .'
                sh 'docker tag backend-app:latest ${REGISTRY_IMAGE}'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push ${REGISTRY_IMAGE}
                        docker logout
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create app-net || true
                    docker rm -f mysql || true
                    docker run -d --name mysql --network app-net \
                        -e MYSQL_ROOT_PASSWORD=root \
                        -e MYSQL_DATABASE=test_db \
                        -v mysql-data:/var/lib/mysql \
                        mysql:8.0
                    echo "Attente du démarrage de MySQL..."
                    for i in $(seq 1 30); do
                        docker exec mysql mysqladmin ping -h 127.0.0.1 -proot --silent && break
                        sleep 5
                    done
                    docker exec mysql mysqladmin ping -h 127.0.0.1 -proot --silent
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
                        docker stop backend-app || true
                        docker rm backend-app || true
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker pull ${REGISTRY_IMAGE}
                        docker logout
                        docker run -d --name backend-app --network app-net -p 8085:8080 \
                            -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" \
                            -e SPRING_DATASOURCE_USERNAME=root \
                            -e SPRING_DATASOURCE_PASSWORD=root \
                            ${REGISTRY_IMAGE}
                    '''
                }
            }
        }

        stage('Vérification') {
            steps {
                sh '''
                    for i in $(seq 1 24); do
                        docker logs backend-app 2>&1 | grep -q "Started BackendApplication" && break
                        sleep 5
                    done
                    docker ps
                    docker logs backend-app
                    docker logs backend-app 2>&1 | grep -q "Started BackendApplication"
                '''
            }
        }
    }
}
