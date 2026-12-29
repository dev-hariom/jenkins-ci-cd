pipeline{
    agent any

    tools {
        maven 'maven'
    }

    environment {
            APP_NAME = 'spring-kubenetes-cicd'
            RELEASE_NUMBER = '1.0.0'
            DOCKER_USER = 'devhari'
            IMAGE_NAME = "${DOCKER_USER}"+"/"+"${APP_NAME}"
            IMAGE_TAG = "${RELEASE_NUMBER}-1" //harcoding to be remove for build number ${BUILD_NUMBER}
    }

    stages{

        stage('SCM Checkout'){
            steps{
                checkout scmGit(branches: [[name: '*/master']], extensions: [], userRemoteConfigs: [[url: 'https://github.com/dev-hariom/jenkins-ci-cd.git']])
            }
        }

        stage('Build Process'){
            steps{
                script{
                   bat 'mvn clean install'
                }
            }
        }

//        stage("Deploy on the container"){
//            steps{
//                script{
//                    deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'tomcat-pwd', path: '', url: 'http://localhost:9090/')], contextPath: 'jenkinsCiCd', war: '***/*//*.war'
//                }
//            }
//        }

        stage('Build Docker Image') {
              steps {
                    script {
                        bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
                    }
              }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub-creds', // Your Jenkins Credential ID
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat 'echo %DOCKER_PASS%|docker login -u %DOCKER_USER% --password-stdin'
                }
            }
        }

        stage('Push Image To Docker Hub') {
               steps {
                     bat 'docker push %IMAGE_NAME%:%IMAGE_TAG%'
                }
        }

        stage('Deploy Image To Kubernetes') {
               steps {
                   withCredentials([file(credentialsId: 'minikube-kubeconfig', variable: 'KUBECONFIG')]) {
                     bat 'kubectl apply -f k8s-app.yaml'
                   }
               }
        }

        stage('Verify Deployment') {
                steps {
                    withCredentials([file(credentialsId: 'minikube-kubeconfig', variable: 'KUBECONFIG')]) {
                      bat 'kubectl get pods'
                    }
                }
        }
    }

    post {
        always {
            emailext attachLog: true,
                     body: '''<html>
                                  <body>
                                     <p>Build Status: ${BUILD_STATUS} </p>
                                     <p>Build Status: ${BUILD_NUMBER} </p>
                                     <p>Check the <a href="${BUILD_URL}"> console output </a>. </p>
                                  </body>
                                </html>''',
                     mimeType: 'text/html',
                     replyTo: 'dev.surjeetsingh820@gmail.com',
                     subject: 'Pipleline Status : ${BUILD_STATUS}',
                     to: 'dev.surjeetsingh820@gmail.com'
        }
    }
}
