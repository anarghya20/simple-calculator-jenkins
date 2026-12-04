
pipeline {
    agent any

    stages {
        stage('SCM Synchronization') {
            steps {
                echo 'Checking out project source code'
                checkout scm
            }
        }

        stage('Maven Validation') {
            steps {
                echo 'Validating Maven project'
                bat 'mvn validate'
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Compiling and running JUnit tests'
                bat 'mvn clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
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
            echo 'CI Pipeline completed successfully!'
        }
        failure {
            echo 'CI Pipeline failed. Check the console output.'
        }
    }
}
