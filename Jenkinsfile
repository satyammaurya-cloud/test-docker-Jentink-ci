pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/satyammaurya-cloud/test-docker-Jentink-ci.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python-app:latest .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker rm -f python-container || true
                docker run -d -p 5000:5000 --name python-container python-app:latest
                '''
            }
        }
    }
}
