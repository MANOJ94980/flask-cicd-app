pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t insmk2007/flask-cicd-app:v1 .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 5000:5000 insmk2007/flask-cicd-app:v1'
            }
        }

        stage('Push Docker Image') {
            steps {
                bat 'docker push insmk2007/flask-cicd-app:v1'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application Deployed Successfully'
            }
        }
    }
}