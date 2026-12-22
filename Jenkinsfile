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
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Deploy to Localhost') {
            steps {
                sh '''
                    # Stop any existing server running on port 4173
                    lsof -ti:4173 | xargs kill -9 2>/dev/null || true

                    # Prevent Jenkins from killing background processes after the build finishes
                    export JENKINS_NODE_COOKIE=dontKillMe

                    # Start Vite preview in the background on port 4173
                    nohup npx vite preview --host 0.0.0.0 --port 4173 > vite-preview.log 2>&1 &
                '''
            }
        }
    }
}
