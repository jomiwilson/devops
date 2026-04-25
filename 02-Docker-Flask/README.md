# Experiment 2: Containerise Flask App using Docker & Push to Docker Hub

## AIM

Containerise a Flask application using Docker and deploy the image to Docker Hub.

---

## 🧠 PREREQUISITES (First time only)

```bash
docker --version
docker login
```

👉 Make sure you have a Docker Hub account (create at https://hub.docker.com)

---

## 🚀 FROM SCRATCH IMPLEMENTATION

### Step 1 – Create project folder

```bash id="f1k1s2"
mkdir flask-app
cd flask-app
```

---

### Step 2 – Create Flask application (`app.py`)

```python id="a2p9x0"
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Dockerised Flask!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

---

### Step 3 – Create `requirements.txt`

```text id="r3t8y1"
flask
```

---

### Step 4 – Create `Dockerfile`

```dockerfile id="d4k7m2"
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

---

### Step 5 – Build Docker image

```bash id="b5u2n3"
docker build -t <your-dockerhub-username>/flask-app:latest .
```

👉 Replace `<your-dockerhub-username>` with your Docker Hub username

---

### Step 6 – Run container locally

```bash id="r6m8z4"
docker run -d -p 5000:5000 <your-dockerhub-username>/flask-app:latest
```

👉 Open browser: http://localhost:5000

---

### Step 7 – Push image to Docker Hub

```bash id="p7x3q5"
docker login
docker push <your-dockerhub-username>/flask-app:latest
```

---

## ✅ OUTPUT

* Flask app runs successfully in browser
* Output: **Hello from Dockerised Flask!**
* Docker image is uploaded and visible in Docker Hub repository
