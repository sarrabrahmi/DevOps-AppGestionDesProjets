pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                dir('backend') {
                    withCredentials([usernamePassword(
                        credentialsId: 'mysql-credentials',
                        usernameVariable: 'SPRING_DATASOURCE_USERNAME',
                        passwordVariable: 'SPRING_DATASOURCE_PASSWORD'
                    )]) {
                        sh '''
                            MYSQL_IP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mysql-db)
                            export SPRING_DATASOURCE_URL="jdbc:mysql://${MYSQL_IP}:3306/test_db"
                            mvn clean test
                        '''
                    }
                }
            }
        }

        stage('Build Backend') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'backend/target/*.jar',
                                 fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t emiliaaaaa/backend-app:1.0 .'
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push emiliaaaaa/backend-app:1.0
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            junit testResults: 'backend/target/surefire-reports/*.xml',
                  allowEmptyResults: true
        }

        success {
            echo 'Pipeline terminee avec succes'
        }

        failure {
            echo 'Echec de la pipeline'
        }
    }
}
