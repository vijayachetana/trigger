
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the project...'

                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" --version'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Python program...'

                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" test.py'
            }
        }
    }
}
