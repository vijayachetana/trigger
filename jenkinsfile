
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the project...'
                bat 'python --version'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Python program...'
                bat 'python test.py'
            }
        }
    }
}
