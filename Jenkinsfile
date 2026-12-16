
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project...'
                sh '/opt/homebrew/bin/mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis...'

                withSonarQubeEnv('SonarQube') {
                    sh '''
                        /opt/homebrew/bin/mvn clean verify \
                        org.sonarsource.scanner.maven:sonar-maven-plugin:5.5.0.6356:sonar \
                        -Dsonar.projectKey=Maven-Sonar-Demo
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Maven SonarQube Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
