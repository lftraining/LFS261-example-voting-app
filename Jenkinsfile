pipeline {

  agent none

  stages{
      stage("worker-build"){
        when{
            changeset "**/worker/**"
          }

        agent{
          docker{
            image 'maven:3.9.8-sapmachine-21'
            args '-v $HOME/.m2:/root/.m2'
          }
        }

        steps{
          echo 'Compiling worker app..'
          dir(path: 'worker'){
            sh 'mvn compile'
          }
        }
      }
      
      stage("worker-test") {  
         when{
            changeset "**/worker/**"
         }
      
         agent{ 
           docker{
             image 'maven:3.9.8-sapmachine-21'
             args '-v $HOME/.m2:/root/.m2'
          } 
         }      
       
         steps{
            echo 'Running Unit Tests on worker app'
            dir(path: 'worker') {
              sh 'mvn clean test'             
            }  
         }
      }      
      
      stage("worker-package") { 
         when{
            changeset "**/worker/**"
            branch 'master'
         }         
      
         agent{ 
           docker{
             image 'maven:3.9.8-sapmachine-21'
             args '-v $HOME/.m2:/root/.m2'
          } 
         }
                   
         steps{
            echo 'Packaging worker app'
            dir(path: 'worker') {
              sh 'mvn package -DskipTests'          
              archiveArtifacts artifacts: '**/target/*.jar', fingerprint: true
            }  
         }
      }      
      
      stage("worker-docker-package") {
         agent any
         when{
            changeset "**/worker/**"
            branch 'master'
         }
              
          steps{
            echo 'Packaging worker app with docker'
            script{
               docker.withRegistry('https://index.docker.io/v1/','dockerlogin') {
                  def workerImage = docker.build("lb08chaos/worker:v${env.BUILD_ID}", "./worker")
                  workerImage.push()
                  workerImage.push("${env.BRANCH_NAME}")
                  workerImage.push("latest") 
               }   
            }
          }
      } 
      
      stage("result-build"){
        when{
          changeset "**/result/**"
        }
        agent{
          docker{
             image 'node:22.4.0-alpine'
          }
        }
        steps{
           echo 'Compiling result app..'
           dir(path: 'result') {
           sh 'npm install' 
            }
         }
      }      
      
      stage("result-test") {
         when{
            changeset "**/result/**"
         }
      
         agent{
            docker{
              image 'node:22.4.0-alpine'
          }
        }
      
         steps{
            echo 'Running Unit Tests on worker app'
            dir(path: 'result') {
              sh 'npm install'
              sh 'npm test'             
            }  
         }
      }      

      stage("result-docker-package") {
         agent any
         when{
            changeset "**/result/**"
            branch 'master'
         }
              
          steps{
            echo 'Packaging result app with docker'
            script{
               docker.withRegistry('https://index.docker.io/v1/','dockerlogin') {
                  def workerImage = docker.build("lb08chaos/result:v${env.BUILD_ID}", "./result")
                  workerImage.push()
                  workerImage.push("${env.BRANCH_NAME}")
                  workerImage.push("latest") 
               }   
            }
          }
      }

      stage("vote-build"){
        when{
          changeset "**/vote/**"
        }
        agent{
          docker{
            image 'python:3.11-slim'
            args '--user root'
          }
        }
        steps{
          echo 'Compiling vote app.'
          dir(path: 'vote'){
            sh 'pip install -r requirements.txt'
           }

        }
      } 
      
      stage("vote-test"){
        when{
          changeset "**/vote/**"
        }
        agent{
          docker{
            image 'python:3.11-slim'
            args '--user root'
          }
        }
        steps{
          echo 'Running Unit Tests on vote app.'
          dir(path: 'vote'){
            sh 'pip install -r requirements.txt'
            sh 'nosetests -v'
           }

        }
      }

      stage("vote integration"){
        when{
          changeset "**/vote/**"
          branch master
        }
        agent any
        steps{
          echo 'Running integration tests on vote app.'
          dir(path: 'vote'){
            sh 'sh integration_test.sh'
           }

        }
      }      

      stage('vote-docker-package') {
        agent any
        steps {
          echo 'Packaging vote app with docker'
          script {
            docker.withRegistry('https://index.docker.io/v1/', 'dockerlogin') {
              // ./vote is the path to the Dockerfile that Jenkins will find from the Github repo
              def voteImage = docker.build("lb08chaos/vote:${env.GIT_COMMIT}", "./vote")
              voteImage.push()
              voteImage.push("${env.BRANCH_NAME}")
              voteImage.push("latest")
            }
          }

        }
      }


      stage('deploy to dev') {
        agent any
        when {
          branch 'master'
        }
        steps {
          echo 'Deploy instavote app with docker compose'
          sh 'docker-compose up -d'
        }
      }

  }

  post{
    always{
        echo 'Building mono pipeline for voting app is completed.'
    }
  }
}
