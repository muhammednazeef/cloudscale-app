pipeline {
    agent any
    stages {
        stage('Fetch Code') {
            steps {
                git branch: 'main', url: 'https://github.com/muhammednazeef/cloudscale-app.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t cloudscale-site:latest .'
            }
        }
        stage('Deploy to Production') {
            steps {
                sh '''
                docker stop company-app || true
                docker rm company-app || true
                docker run -d -p 80:80 --name company-app cloudscale-site:latest
                '''
            }
        }
    }
}