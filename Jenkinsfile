pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading resources from github'
                checkout scm
            }
        }

        stage('Check Java') {
            steps {
                sh 'java --version'
                sh 'javac --version'
            }
        }

        stage('Compile Java code') {
            steps {
                echo 'Compiling Java Hello app'
                sh 'javac Hello.java'
            }
        }

        stage('Run Java code') {
            steps {
                echo 'Executing Java hello app'
                sh 'java Hello'
            }
        }
    }
}
