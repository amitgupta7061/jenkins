pipeline {
    agent any

    stages {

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
                sh 'docker build -t amitgupta7061/spring-app:v1 .'
            }
        }

        stage('Docker Push') {
            steps {
                sh 'docker push amitgupta7061/spring-app:v1'
            }
        }
    }
}