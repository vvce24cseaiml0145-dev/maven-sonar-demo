pipeline {
    agent any

    environment {
        DOCKER_BIN = '/Users/vshashikanth/.docker/bin'
        PATH = "/Users/vshashikanth/.docker/bin:/opt/homebrew/bin:${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project...'
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                sh '''
                    docker build -t vyashaswini/maven-sonar-demo:latest .
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {
                echo 'Pushing image to Docker Hub...'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKERHUB_TOKEN" | \
                        docker login \
                        -u "$DOCKERHUB_USERNAME" --password-stdin

                        docker push vyashaswini/maven-sonar-demo:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'GitHub to Docker Hub pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}

