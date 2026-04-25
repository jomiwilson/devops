# Experiment 4: CI Pipeline using GitHub Actions (Docker Build & Push)

## AIM

Create a CI pipeline using GitHub Actions to build and push a Docker image of a Python application to Docker Hub.

---

## 🧠 PREREQUISITES

* Git installed
* Docker installed
* Docker Hub account
* GitHub repository created

---

## 🚀 FROM SCRATCH IMPLEMENTATION

### Step 1 – Create project folder

```bash id="a1b2c3"
mkdir python-app
cd python-app
```

---

### Step 2 – Create simple Python app (`app.py`)

```python id="d4e5f6"
print("Hello from CI Pipeline")
```

---

### Step 3 – Create Dockerfile

```dockerfile id="g7h8i9"
FROM python:3.11-slim
WORKDIR /app
COPY . .
CMD ["python", "app.py"]
```

---

### Step 4 – Initialize Git and push to GitHub

```bash id="j1k2l3"
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

👉 Replace `<your-username>` and `<repo-name>`

---

### Step 5 – Add GitHub Secrets

Go to your GitHub repo:

1. Click **Settings**
2. Go to **Secrets and variables → Actions**
3. Click **New repository secret**

Add:

* `DOCKER_USERNAME` → your Docker Hub username
* `DOCKER_PASSWORD` → your Docker Hub access token

---

### Step 6 – Create GitHub Actions workflow

Create file:

```id="m4n5o6"
.github/workflows/docker-publish.yml
```

Paste:

```yaml id="p7q8r9"
name: Build and Push Docker Image

on:
  push:
    branches: [ main ]

jobs:
  build-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Build Docker image
        run: docker build -t ${{ secrets.DOCKER_USERNAME }}/python-app:latest .

      - name: Push to Docker Hub
        run: docker push ${{ secrets.DOCKER_USERNAME }}/python-app:latest
```

---

### Step 7 – Commit and push workflow

```bash id="s1t2u3"
git add .
git commit -m "Added GitHub Actions CI pipeline"
git push origin main
```

---

### Step 8 – Verify CI Pipeline

1. Go to your repo on GitHub
2. Click **Actions tab**
3. You will see workflow running
4. Wait until it shows **green check ✅**

---

## ✅ OUTPUT

* GitHub Actions workflow runs automatically on push
* Docker image is built successfully
* Image is pushed to Docker Hub
* Workflow shows **successful (green)** status
