# Experiment 8: Containerise Flask Application using Docker

## AIM

Containerise a Flask application using Docker.

---

## 🧠 PREREQUISITES (FIRST TIME SETUP)

### Step 0 – Install Docker

```bash id="s0d1"
docker --version
```

👉 Install Docker Desktop and start it if not installed

---

## 🚀 FROM SCRATCH IMPLEMENTATION

---

## Step 1 – Create project folder

```bash id="s1d1"
mkdir flask-docker-app
cd flask-docker-app
```

---

## Step 2 – Create Flask application (`app.py`)

```python id="s2d1"
from flask import Flask
app = Flask(__name__)

@app.route('/')
def index():
    return "<h1>Flask app running in Docker!</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

---

## Step 3 – Create requirements file (`requirements.txt`)

```text id="s3d1"
flask
```

---

## Step 4 – Create Dockerfile

```dockerfile id="s4d1"
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

---

## Step 5 – Build Docker image

```bash id="s5d1"
docker build -t flask-container .
```

---

## Step 6 – Run Docker container

```bash id="s6d1"
docker run -d -p 5000:5000 --name myflask flask-container
```

---

## Step 7 – Verify running container

```bash id="s7d1"
docker ps
```

---

## Step 8 – Access the application

👉 Open browser:

```id="s8d1"
http://localhost:5000
```

---

## Step 9 – Stop and remove container (cleanup)

```bash id="s9d1"
docker stop myflask
docker rm myflask
```

---

## ✅ OUTPUT

* Docker image built successfully
* Container running successfully
* Flask app accessible in browser
* Output: **Flask app running in Docker!**
