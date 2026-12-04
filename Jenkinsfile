
pipeline {
    agent any

    tools {
        maven 'Maven-3.10'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Maven Validation') {
            steps {
                bat 'mvn validate'
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar'
                }
            }
        }

        stage('Run Calculator') {
            steps {
                bat 'java -cp target\\classes com.example.Calculator'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI Pipeline completed!'
        }
        failure {
            echo 'FAILED: Check the console output.'
        }
    }
}
