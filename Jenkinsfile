pipeline {
    agent any
    stages {
        stage('Checkou') {
            steps {
                checkout scm
            }
        }
        
        stage('Check') {
            steps {
                bat 'code checked"'
            }
        }

        stage('Build') {
            steps {
               bat 'C:\\Users\\STUDENT\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe Main.py'
            }
        }


        
    post {
        success {
            echo 'SUCCESS: CI Pipeline completed successfully!'
        }
        failure {
            echo 'FAILURE: Pipeline failed. Check build logs.'
        }
    }
}
}
