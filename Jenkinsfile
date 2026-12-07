pipeline {
  agent any
  triggers { pollSCM('H/2 * * * *') }
  stages {
    stage('Перевірка файлів') {
      steps {
        sh 'test -f Dockerfile'
        sh 'grep -q "<h1>" site/index.html'
      }
    }
    stage('Збирання образу') {
      steps { sh 'docker build -t web-ci:$BUILD_NUMBER .' }
    }
    stage('Тест') {
      steps {
        sh 'docker run -d --name test-$BUILD_NUMBER web-ci:$BUILD_NUMBER'
        sh 'sleep 2'
        sh 'docker exec test-$BUILD_NUMBER wget -qO- http://localhost | grep "<h1>"'
        echo 'SITE OK'
      }
    }
    stage('Деплой') {
      environment { OWNER = "${env.OWNER}" }
      steps {
        echo "GROOVY OWNER=[${env.OWNER}]"
        sh '''
          env | grep -i owner || echo NO-OWNER-IN-ENV
          docker rm -f web-prod || true
          docker run -d --name web-prod --restart unless-stopped \
            -p 8700:80 web-ci:$BUILD_NUMBER
          sleep 2
          COMMIT=$(git rev-parse --short=8 HEAD)
          INFO="deployed-by=Jenkins owner=$OWNER build=$BUILD_NUMBER commit=$COMMIT"
          docker exec web-prod sh -c "echo $INFO > /usr/share/nginx/html/info.txt"
        '''
        echo 'DEPLOY OK'
      }
    }
  }
  post {
    always {
      sh 'docker rm -f test-$BUILD_NUMBER || true'
      script { currentBuild.description = "OWNER: ${env.OWNER}" }
    }
  }
}
