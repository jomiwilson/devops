# Experiment 7: GitHub Actions – Auto Build & Push Docker Image

## AIM

Create a GitHub Actions pipeline to automatically build and push a Docker image of a Python app to Docker Hub.

---

## 🧠 PREREQUISITES (FIRST TIME SETUP)

### Step 0 – Install Git & Docker

```bash id="s0a1"
git --version
docker --version
```

👉 Install Git & Docker if not available

---

### Step 1 – Create Docker Hub account

👉 https://hub.docker.com

---

### Step 2 – Create GitHub repository

👉 Create a new repo on GitHub

---

## 🚀 FROM SCRATCH IMPLEMENTATION

---

## Step 3 – Create project folder

```bash id="s3a1"
mkdir actions-app
cd actions-app
```

---

## Step 4 – Create Python app (`app.py`)

```python id="s4a1"
print("Hello from GitHub Actions Docker Pipeline")
```

---

## Step 5 – Create Dockerfile

```dockerfile id="s5a1"
FROM python:3.11-slim
WORKDIR /app
COPY . .
CMD ["python", "app.py"]
```

---

## Step 6 – Initialize Git and push to GitHub

```bash id="s6a1"
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

👉 Replace `<your-username>` and `<repo-name>`

---

## Step 7 – Add GitHub Secrets

Go to your repo:

1. Settings
2. Secrets and variables → Actions
3. New repository secret

Add:

* `DOCKER_USERNAME` → your Docker Hub username
* `DOCKER_PASSWORD` → your Docker Hub access token

---

## Step 8 – Create workflow file

Create folder + file:

```bash id="s8a1"
mkdir -p .github/workflows
```

Create file:

```id="s8a2"
.github/workflows/build-push.yml
```

Paste:

```yaml id="s8a3"
name: Docker Build & Push

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  docker:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKER_USERNAME }}/python-app:latest
```

---

## Step 9 – Commit and push workflow

```bash id="s9a1"
git add .
git commit -m "Added GitHub Actions build-push pipeline"
git push origin main
```

---

## Step 10 – Verify pipeline

1. Open your repo on GitHub
2. Go to **Actions tab**
3. Workflow runs automatically
4. Wait for **green check ✅**

---

## Step 11 – Verify Docker Hub

👉 Go to Docker Hub
👉 Check your repository

Image should be present:

```id="s11a1"
<your-dockerhub-username>/python-app:latest
```

---

## ✅ OUTPUT

* GitHub Actions workflow triggered automatically
* Docker image built using Buildx
* Image pushed to Docker Hub
* Workflow completed successfully (green)
