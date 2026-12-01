## Title
Final Group Assignment: DevOps Integration Workflow
Team: Matthew Martin, Mark Blan, Vida Ubalejo
Repo: github_finalassignment (https://github.com/mblancpp/github_finalassignment)

Course tools (5): 
GitHub (repo + webhook)
Python (app + unit tests)
Jenkins (pipeline orchestration)
Docker (containerization)
Webex (notifications)

New tool not covered in class (1): Trivy (open-source vulnerability scanner by Aqua Security that scans Docker images for OS and library CVEs). 

## Overview

Every git push automatically runs tests, builds a Docker image, scans it for security vulnerabilities before deployment, and posts a pass/fail summary to Webex—eliminating manual testing, image builds, and security checks. 

## Key Points

Create a new GitHub repository with four core files:
    app.py
    Dockerfile
    Jenkinsfile
    test_app.py

Install Trivy – new technology 


sudo apt-get update && sudo apt-get install -y wget apt-transport-https gnupg lsb-release 
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add - 
echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list 
sudo apt-get update && sudo apt-get install -y trivy 

- Open Webex App Hub -> Incoming Webhooks -> name it (e.g., DevOps Pipeline Bot) -> select your group's Webex space -> copy the generated Webhook URL. 
- Store that URL in Jenkins under Manage Jenkins -> Credentials as a Secret text credential with ID webex-webhook-url.  

Configure Jenkins & GitHub Webhook: 
-Create a Pipeline job in Jenkins pointing to your GitHub repo (Pipeline script from SCM). 
-Expose local Jenkins using ngrok http 8080 (if running on a local VM) and add <ngrok-url>/github-webhook/ in your GitHub repository under Settings -> Webhooks (Content type: application/json, event: Just the push event). 


_Last updated: 2026-11-29
# Automated CI/CD Pipeline with Security Scanning

**Final Group Assignment: DevOps Integration Workflow**

**Team:** Matthew Martin, Mark Blan, Vida Ubalejo

**Repo:** [github_finalassignment]
(https://github.com/mblancpp/github_finalassignment)

## Technologies Used

**Course tools (5):**

- GitHub (repo + webhook)
- Python (app + unit tests)
- Jenkins (pipeline orchestration)
- Docker (containerization)
- Webex (notifications)

**New tool not covered in class (1):** Trivy (open-source vulnerability scanner by Aqua Security that scans Docker images for OS and library CVEs). 

## Overview

Every git push automatically runs tests, builds a Docker image, scans it for security vulnerabilities before deployment, and posts a pass/fail summary to Webex—eliminating manual testing, image builds, and security checks.

## How the Tools Connect

| Tool | Role in the workflow |
|------|----------------------|
| GitHub | Hosts the code and sends a webhook to Jenkins on every push |
| ngrok | Exposes the local Jenkins server so GitHub can reach it |
| Python (Flask) | The sample app, with a `/health` endpoint |
| pytest | Unit test for the `/health` endpoint |
| Jenkins | Runs the pipeline defined in the `Jenkinsfile` |
| Docker | Packages and runs the app as a container |
| Trivy (new) | Scans the Docker image for HIGH/CRITICAL vulnerabilities |
| Webex | Receives the pass/fail result through an Incoming Webhook |

**Workflow:**

```
git push -> GitHub webhook -> (ngrok) -> Jenkins
   -> Checkout -> pytest -> Docker build -> Trivy scan -> Deploy container
   -> Webex notification (success or failure)
```

## Why Trivy?

Trivy is an open-source vulnerability scanner by Aqua Security. In our pipeline it scans the Docker image for known HIGH and CRITICAL vulnerabilities after the build and before deployment, so security issues show up automatically in every build. We use `--exit-code 0`, so findings are reported without failing the build. Changing it to `1` would block builds that have serious vulnerabilities.

## Prerequisites

- Ubuntu/Debian Linux VM
- Jenkins running on port 8080
- Docker installed, with the jenkins user allowed to use it: `sudo usermod -aG docker jenkins`, then restart Jenkins
- Python 3 and pip, plus `pip install flask pytest` on the Jenkins machine
- ngrok (if Jenkins is on a local VM)
- GitHub and Webex accounts

## Setup Instructions

### 1. Create the GitHub repository

Create the repo `github_finalassignment` with four files: `app.py`, `test_app.py`, `Dockerfile`, `Jenkinsfile`.

### 2. Install Trivy (new technology)

```bash
sudo apt-get update && sudo apt-get install -y wget apt-transport-https gnupg lsb-release
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update && sudo apt-get install -y trivy
```

### 3. Create the Webex Incoming Webhook

1. Open Webex App Hub -> Incoming Webhooks.
2. Name it (for example, DevOps Pipeline Bot) and select your group's Webex space.
3. Copy the generated webhook URL.
4. In Jenkins, go to Manage Jenkins -> Credentials and add it as a Secret text credential with ID `webex-webhook-url`.

### 4. Create the Jenkins pipeline job

1. Create a new Pipeline job.
2. Set Definition to Pipeline script from SCM and enter the GitHub repo URL.
3. Under Build Triggers, check GitHub hook trigger for GITScm polling.

### 5. Connect GitHub to Jenkins

1. Run `ngrok http 8080` if Jenkins is on a local VM.
2. In the GitHub repo, go to Settings -> Webhooks -> Add webhook.
3. Payload URL: `<ngrok-url>/github-webhook/`
4. Content type: `application/json`
5. Event: Just the push event.

## Usage

1. Push a commit to the repo.
2. Jenkins starts a build automatically.
3. Webex posts the result: a green check with "Build #N Succeeded" or a red X with "Build #N Failed".
4. Check the deployed app: `curl http://localhost:5050/health` returns `{"status":"healthy","version":"1.0.0"}`.
5. Trivy results appear in the Jenkins console output.

## Repository Files

### app.py

Flask app with one endpoint, `/health`.

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/health")
def health():
    return jsonify({"status": "healthy", "version": "1.0.0"})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### test_app.py

Unit test that checks `/health` returns 200 and "healthy".

```python
from app import app

def test_health_endpoint():
    client = app.test_client()
    response = client.get("/health")
    assert response.status_code == 200
    assert response.get_json()["status"] == "healthy"
```

### Dockerfile

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir flask pytest
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Jenkinsfile

Defines the pipeline stages and the Webex notifications.

```groovy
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
                sh 'pytest test_app.py'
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
            curl -X POST -H "Content-Type: application/json" \\
            -d '{"markdown": "✅ **Build #${BUILD_NUMBER} Succeeded**\\n- Unit tests: Passed\\n- Docker image built & scanned with Trivy\\n- App live on port 5050"}' \\
            "$WEBEX_WEBHOOK"
            """
        }
        failure {
            sh """
            curl -X POST -H "Content-Type: application/json" \\
            -d '{"markdown": "❌ **Build #${BUILD_NUMBER} Failed** — Check Jenkins console logs."}' \\
            "$WEBEX_WEBHOOK"
            """
        }
    }
}
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `pytest: command not found` in Jenkins | Install `flask` and `pytest` on the Jenkins machine |
| `permission denied` on Docker | Add `jenkins` to the `docker` group and restart Jenkins |
| Push does not start a build | Enable the GitHub hook trigger in the job and make sure the ngrok URL in the webhook is current |
| No Webex message | Check the credential ID is exactly `webex-webhook-url` |
| Port 5050 already in use | Run `docker rm -f final-app` |

## Team Contributions

| Member | Contribution |
|--------|--------------|
| Matthew Martin | [Readme] |
| Mark Blan | [Technologies Used] |
| Vida Ubalejo | [Readme] |
