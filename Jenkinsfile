
pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'ap-southeast-2'
        S3_BUCKET = 'jenkins-project24'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking HTML file'
                sh 'ls -l'
                sh 'test -f index.html'
                echo 'Build Successful'
            }
        }

        stage('Deploy to S3') {
            steps {
                echo 'Deploying website to S3'
                sh 'aws s3 cp index.html s3://${S3_BUCKET}/index.html'
            }
        }
    }

    post {
        success {
            echo 'S3 Deployment Successful!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}
