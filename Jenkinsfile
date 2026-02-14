pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Frontend Docker Image') {
            steps {
                sh 'docker build -t todo-frontend ./to-do'
            }
        }

        stage('List Docker Images') {
            steps {
                sh 'docker images | grep todo-frontend'
            }
        }
    }
}
