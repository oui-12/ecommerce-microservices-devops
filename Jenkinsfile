pipeline {
    agent any

    options {

        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Recuperaation du code source'
                checkout scm
            }
        }

        stage('Build') {
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-25'
                    args '-v maven-cache:/root/.m2 --add-host=host.docker.internal:host-gateway'
                    reuseNode true
                }
            }
            steps {
                echo 'Verification de Java et Maven'
                sh 'java -version'
                sh 'mvn -version'
                echo 'Compilation des microservices'
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Deploy to Nexus') {
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-25'
                    args '-v maven-cache:/root/.m2 --add-host=host.docker.internal:host-gateway'
                    reuseNode true
                }
             }

             steps {
                 echo 'Publication des artifacts dans nexus'
                 sh 'mvn deploy -DskipTests'
             }
         }
    }
     post {
      
         success {
             archiveArtifacts artifacts: '**/target/*.jar'
             echo 'Build termine avec succes'
         }

         failure {
             echo 'La pipeline a echoue'
         }
     }
}


