
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Verify Files') {
            steps {
                sh '''
                    echo "Website files:"
                    ls -la
                    test -f index.html
                '''
            }
        }

        stage('Deploy to S3') {
            steps {
                sh '''
                    aws s3 sync . s3://jenkins-1326/ \
                    --exclude ".git/*" \
                    --exclude "Jenkinsfile"
                '''
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully to S3!'
        }
        failure {
            echo 'Deployment failed. Check console output.'
        }
    }
}
