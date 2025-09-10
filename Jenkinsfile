pipeline {
    agent any

    tools {
        maven 'Maven3'   // will configure in Jenkins UI
        jdk 'jdk17'      // will configure in Jenkins UI
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/Sandeepdadi/star-agile-health-care.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }
    }

    post {
        success {
            echo 'Build & Tests Successful!'
        }
        failure {
            echo 'Build Failed. Check logs.'
        }
    }
}

