// Jenkinsfile
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo "Build stage is running"
                sh 'docker-compose build'
            }
        }
        
        stage('Test') {
            steps {
                echo "Test stage is running"
                sh 'docker-compose up -d'
                sh 'sleep 30'
                // Add actual tests here
            }
        }
        
        stage('Deploy') {
            steps {
                echo "Deploy stage is running"
                // Add deployment steps here
            }
        }
    }
    
    post {
        always {
            sh 'docker-compose down'
        }
    }
}