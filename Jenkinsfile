pipeline {
    agent any
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('Перевірка файлів') {
            steps {
                sh 'test -f Dockerfile'
                sh 'grep -q "<h1>" site/index.html'
            }
        }
        stage('Збирання образу') {
            steps {
                sh 'docker build -t web-ci:$BUILD_NUMBER .'
            }
        }
        stage('Тест') {
            steps {
                sh 'docker run -d --name test-$BUILD_NUMBER web-ci:$BUILD_NUMBER'
                sh 'sleep 2'
                sh 'docker exec test-$BUILD_NUMBER wget -qO- http://localhost | grep "<h1>"'
                echo 'SITE OK'
            }
        }
    }
    post {
        always {
            sh 'docker rm -f test-$BUILD_NUMBER || true'
            script {
                currentBuild.description = "OWNER: ${env.OWNER}"
            }
        }
    }
}
