pipeline {
    agent any

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install & Build') {
            steps {
                // Replace 'sh' with 'bat' if your localhost Jenkins is on Windows
                sh 'npm install'
                sh 'npm run build'
                sh 'npm run dev'
            }
        }
    }
}
