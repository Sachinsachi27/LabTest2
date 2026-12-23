pipeline {
    agent any
    stages {
        stage('Checkou') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe app.py'
            }
        }

        stage('Check') {
            steps {
                bat 'echo "Python script executed successfully!"'
            }
        }
    }

    stage('Run') {
            steps {
                bat 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe app.py'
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
