pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'vishvapranav/my-app'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: "${env.BRANCH_NAME ?: 'dev'}", url: 'https://github.com/Vishvapranav28/e-com.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    def imageTag = env.BRANCH_NAME == 'dev' ? 'dev' : 'production'
                    sh "docker build -t ${DOCKER_IMAGE}:${imageTag} ."
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub', usernameVariable: 'DOCKERHUB_USER', passwordVariable: 'DOCKERHUB_PASS')]) {
                    script {
                        def imageTag = env.BRANCH_NAME == 'dev' ? 'dev' : 'production'
                        sh """
                            echo $DOCKERHUB_PASS | docker login -u $DOCKERHUB_USER --password-stdin
                            docker push ${DOCKERHUB_USER}/${imageTag}:latest
                        """
                    }
                }
            }
        }

        stage('Run Container Locally') {
            steps {
                script {
                    def imageTag = env.BRANCH_NAME == 'dev' ? 'dev' : 'prod'
                    sh """
                        docker stop app || true
                        docker rm app || true
                        docker run -d -p 80:80 --name app ${DOCKER_IMAGE}:${imageTag}
                    """
                }
            }
        }
    }

    post {
        success {
            echo "✅ App deployed locally on http://localhost:80"
        }
        failure {
            echo "❌ Something went wrong!"
        }
    }
}
