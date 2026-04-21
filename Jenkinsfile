pipeline {
    agent any

    environment {
        IMAGE_NAME = "devops-lab-app"
        CONTAINER_NAME = "devops-lab-app"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR_USERNAME/devops-lab-app.git'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:latest .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker rm -f $CONTAINER_NAME || true'
                sh 'docker run -d --name $CONTAINER_NAME -p 5000:5000 $IMAGE_NAME:latest'
            }
        }

        stage('Verify') {
            steps {
                sh 'sleep 3 && curl -f http://localhost:5000'
            }
        }
    }
}
