pipeline {
    agent any
    environment {
        IMAGE_NAME = "devops-final-app:${BUILD_NUMBER}"
        WEBEX_WEBHOOK = credentials('webex-webhook-url')
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Run Unit Tests') {
            steps {
                sh 'python3 -m pytest test_app.py'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }
        stage('Security Scan (Trivy - New Tool)') {
            steps {
                sh "trivy image --severity HIGH,CRITICAL --exit-code 0 ${IMAGE_NAME} > trivy_report.txt"
                sh "cat trivy_report.txt"
            }
        }
        stage('Deploy Container') {
            steps {
                sh "docker rm -f final-app || true"
                sh "docker run -d --name final-app -p 5050:5000 ${IMAGE_NAME}"
            }
        }
    }
    post {
        success {
            sh """
            curl -X POST -H "Content-Type: application/json" \
            -d '{"markdown": "✅ **Build #${BUILD_NUMBER} Succeeded**\\n- Unit tests: Passed\\n- Docker image built & scanned with Trivy\\n- App live on port 5050"}' \
            "$WEBEX_WEBHOOK"
            """
        }
        failure {
            sh """
            curl -X POST -H "Content-Type: application/json" \
            -d '{"markdown": "❌ **Build #${BUILD_NUMBER} Failed** — Check Jenkins console logs."}' \
            "$WEBEX_WEBHOOK"
            """
        }
    }
}
