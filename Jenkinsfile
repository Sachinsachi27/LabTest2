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
        stage('test and run') {
            steps {
                echo 'build the programme'
               bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe Main.py'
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
