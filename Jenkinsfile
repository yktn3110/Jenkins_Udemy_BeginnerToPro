pipeline {
    agent any

    stages {
        stage('Clean Up') {
            steps {
                echo 'Cleaning up workspace...'
                deleteDir()
            }
        }
        stage('Clone Repo') {
            steps {
                echo 'Cloning repository...'
                sh "git clone https://github.com/addamstj/simple-java-maven-app.git"
                }
        }

        stage('Build') {
            steps {
                echo 'Building...'
                dir("simple-java-maven-app") {
                    sh 'mvn clean install'
                }
            }
        }

        stage('Test') {
            steps {
                echo 'Testing...'
                dir("simple-java-maven-app") {
                    sh 'mvn test'
                }
            }
        }
    }
}
