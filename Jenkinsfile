pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        echo 'Compiling sysfoo app...'
        sh 'mvn clean compile'
      }
    }

    stage('Test') {
      steps {
        echo 'Running tests...'
        sh 'mvn test'
      }
    }

    stage('Package') {
      steps {
        echo 'Packaging the app...'
        sh 'mvn package -DskipTests'
      }
    }

  }
  tools {
    maven 'Maven 3.9.11'
  }
  post {
    always {
      echo 'This pipeline has completed.'
    }

  }
}