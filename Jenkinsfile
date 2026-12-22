pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                // Pulls code from the configured branch in Jenkins
                checkout scm
            }
        
        stage('Install & Build') {
            steps {
                // Use 'bat' instead of 'sh' if running on Windows
                sh 'npm install'
                sh 'npm run build'
                sh 'npm run dev'
            }
        }
    }
}
