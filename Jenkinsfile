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
                bat 'echo "script executed"'
            }
        }
    }

        stage('Build') {
            steps {
               bat 'C:\\Users\\STUDENT\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe Main.py'
            }
        }
    } 
    post {
        success {
            echo 'SUCCESS'
        }
        failure {
            echo 'FAIL'
        }
    }
}
