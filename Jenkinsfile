pipeline{
    agent any

    tools {
        maven 'maven'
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
                        bat '''
                              docker context ls
                              set DOCKER_HOST=npipe:////./pipe/dockerDesktopLinuxEngine
                              docker build -t devhari/spring-jenkins-docker:2.0 .
                             '''
                    }
              }
        }

        stage('Deploy Image To Hub') {
               steps {
                     withCredentials([string(credentialsId: 'docker-hub', variable: 'docker-hub')]) {
                       bat 'docker login -u devhari -p ${docker-hub}'
                       //bat 'docker tag spring-jenkins-docker:1.0 devhari/spring-jenkins-docker:1.0'
                       bat 'docker push devhari/spring-jenkins-docker:2.0'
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
