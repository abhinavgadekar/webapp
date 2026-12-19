pipeline {
        agent any
        stages {
                stage("Fetch Code") {
                        steps {
                                git branch: 'main' , url: 'https://github.com/abhinavgadekar/webapp.git'
                        }
                }
                stage("Build Docker Image") {
                        steps {
                                sh 'docker build -t abhinavg123456789/webapp:${BUILD_NUMBER} .'
                        }
                }
                stage("Push Image to Docker HUB") {
                        steps {
                                script {

                                        withCredentials([usernamePassword(
                                        credentialsId: 'docker-cred',
                                        usernameVariable: 'DOCKER_USER',
                                        passwordVariable: 'DOCKER_PASS'
                                        )]) {
                                                sh "echo ${DOCKER_PASS} | docker login -u ${DOCKER_USER} --password-stdin"
                                        }
                                }
                        }
                }
                stage("Update image to github") {
                        steps {
                                sh 'docker push abhinavg123456789/webapp:${BUILD_NUMBER}'
                        }
                }
                stage("Update image to minikube") {
                        steps {
                                sh 'kubectl set image deployment webapp nginx=abhinavg123456789/webapp:${BUILD_NUMBER}'
                        }
                }


        }


}
