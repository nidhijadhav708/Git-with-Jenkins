
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Validating website files'

                sh '''
                    test -f index.html
                    test -f style.css
                    echo "Website files verified successfully"
                '''
            }
        }

        stage('Deploy to Apache') {
            steps {
                echo 'Deploying website to Apache'

                sh '''
                    sudo cp index.html /var/www/html/
                    sudo cp style.css /var/www/html/
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    curl -f http://localhost/
                    echo "Deployment verification successful"
                '''
            }
        }
    }
}
