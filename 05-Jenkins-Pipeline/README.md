# Experiment 5: Jenkins Pipeline for Dockerized Application

## AIM

Configure a Jenkins pipeline to automate build and deployment of a Dockerized application from GitHub.

---

## 🧠 PREREQUISITES (First time setup)

### Install Docker (if not installed)

```bash
docker --version
```

👉 If not installed → install Docker Desktop and start it

---

## 🚀 FROM SCRATCH IMPLEMENTATION

---

## Step 1 – Create a sample app

```bash
mkdir jenkins-app
cd jenkins-app
```

### Create `app.py`

```python
print("Hello from Jenkins Pipeline")
```

---

## Step 2 – Create Dockerfile

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
CMD ["python", "app.py"]
```

---

## Step 3 – Initialize Git and push to GitHub (GitHub)

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/jenkins-app.git
git push -u origin main
```

---

## Step 4 – Start Jenkins using Docker

```bash
docker volume create jenkins-data

docker run -d \
  --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

---

## Step 5 – Get Jenkins admin password

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

👉 Open browser → http://localhost:8080
👉 Paste password
👉 Install suggested plugins

---

## Step 6 – Install Docker inside Jenkins container

```bash
docker exec -u root jenkins bash -c "apt-get update && apt-get install -y docker.io"
```

---

## Step 7 – Create Jenkinsfile

Create file:

```
Jenkinsfile
```

Paste:

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "myapp"
        DOCKER_HUB_USER = "<your-dockerhub-username>"
    }

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/<your-username>/jenkins-app.git'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t $DOCKER_HUB_USER/$IMAGE_NAME:latest .'
            }
        }

        stage('Push Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push $DOCKER_HUB_USER/$IMAGE_NAME:latest
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d -p 5000:5000 $DOCKER_HUB_USER/$IMAGE_NAME:latest'
            }
        }
    }
}
```

---

## Step 8 – Add Docker Hub credentials in Jenkins

1. Go to Jenkins dashboard
2. Manage Jenkins → Credentials
3. Add credentials:

   * Username → Docker Hub username
   * Password → Docker Hub access token
   * ID → dockerhub-creds

---

## Step 9 – Create Jenkins Pipeline job

1. Click **New Item**
2. Choose **Pipeline**
3. Give name → click OK

---

## Step 10 – Configure pipeline

1. Pipeline section
2. Select → **Pipeline script from SCM**
3. SCM → Git
4. Enter repo URL
5. Save

---

## Step 11 – Run pipeline

Click **Build Now**

---

## ✅ OUTPUT

* Jenkins starts successfully
* Pipeline executes all stages
* Docker image is built
* Image pushed to Docker Hub
* Container deployed automatically
