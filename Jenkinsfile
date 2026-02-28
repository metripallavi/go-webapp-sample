pipeline {
  agent {
    docker {
      image 'golang:1.22'
      args '-u root'
    }
  }

  stages {
    stage('Test') {
      steps {
        sh 'go version'
        sh 'go test ./...'
      }
    }
  }
}
