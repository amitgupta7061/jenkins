pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/<username>/<repository>.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t <dockerhub-username>/spring-app:v1 .'
            }
        }

        stage('Docker Push') {
            steps {
                sh 'docker push <dockerhub-username>/spring-app:v1'
            }
        }

    }
}