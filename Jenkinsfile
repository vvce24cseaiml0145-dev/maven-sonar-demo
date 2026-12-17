pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project...'
                sh '/opt/homebrew/bin/mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'

                sh '''
                    /Users/vshashikanth/.docker/bin/docker build \
                    -t vyashaswini/maven-sonar-demo:latest .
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
                        /Users/vshashikanth/.docker/bin/docker login \
                        -u "$DOCKERHUB_USERNAME" --password-stdin

                        /Users/vshashikanth/.docker/bin/docker push \
                        vyashaswini/maven-sonar-demo:latest

                        /Users/vshashikanth/.docker/bin/docker logout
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

