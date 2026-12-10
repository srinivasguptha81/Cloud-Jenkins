pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate files') {
            steps {
                sh '''
                    test -f Dockerfile
                    test -f docker-compose.yml
                    test -f site/index.html
                    echo "Required project files are present."
                '''
            }
        }

        stage('Build image') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d'
            }
        }

        stage('Smoke test') {
            steps {
                sh '''
                    set -eu
                    for attempt in 1 2 3 4 5 6 7 8 9 10; do
                        if curl --fail --silent http://localhost:8080/ > /tmp/html-demo-response.html; then
                            break
                        fi
                        echo "Waiting for web container..."
                        sleep 3
                    done
                    grep -q "Hello from Docker" /tmp/html-demo-response.html
                    echo "Smoke test passed."
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed. Application: http://localhost:8080'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs and Docker/Compose availability.'
        }
    }
}
