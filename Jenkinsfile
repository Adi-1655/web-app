pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                url: 'https://github.com/Adi-1655/web-app.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Build Successful'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing HTML File'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploy Successful'
            }
        }
    }
}
