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
    stage('test') {
            steps {
                bat 'java Main'
            }
        }

        stage('Build') {
            steps {
                bat 'C:\Program Files (x86)\Common Files\Oracle\Java\java8path\java.exe Main.java'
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
