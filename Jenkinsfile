
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Compiling Java program'
                sh 'javac Main.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Java program'
                sh 'java example'
            }
        }
    }
}
