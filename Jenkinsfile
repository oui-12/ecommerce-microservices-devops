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
                 echo 'Publication des artifacts dans Nexus'

                 withCredentials([usernamePassword(
                     credentialsId: 'nexus-credentials',
                     usernameVariable: 'NEXUS_USER',
                     passwordVariable: 'NEXUS_PASSWORD'
                 )]) {
                     sh '''
                         set +x
                         umask 077

                          cat > settings-temp.xml <<EOF
  <settings>
      <servers>
          <server>
              <id>ecommerce-snapshots</id>
              <username>${NEXUS_USER}</username>
              <password>${NEXUS_PASSWORD}</password>
          </server>
      </servers>
  </settings>
  EOF
                                echo "===== ETAPE 2 : Verification du fichier ====="

                                test -s settings-temp.xml || exit 1
                                echo "settings-temp.xml cree"

                                echo "===== ETAPE 3 : Publication Maven ====="

                                mvn -B -s settings-temp.xml deploy -DskipTests
                                RESULT=$?

                                rm -f settings-temp.xml

                                echo "===== RESULTAT MAVEN : $RESULT ====="


                                exit $RESULT

                            '''
                 }
                 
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


