pipeline{
    agent any
    stages{
        stage('Checkout'){
            steps{
                checkout scm
            }
        }
        stage('Install Dependencies'){
            steps{
                sh 'echo "Installing dependencies..."'
                sh 'npm install'
            }
        }
        stage('Build'){
            steps{
                sh 'echo "Building the project..."'
                sh 'docker build -t my-app .'

            }
        }
}}