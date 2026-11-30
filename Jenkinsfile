
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the project...'
                bat 'py --version'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Python program...'
                bat 'py test.py'
            }
        }
    }
}

