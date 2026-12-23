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
               bat 'javac Main.java'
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
