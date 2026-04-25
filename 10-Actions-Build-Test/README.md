# Experiment 10: GitHub Actions – Build & Test Python Application

## AIM

Configure a GitHub Actions workflow to automatically build and test a Python application using pytest.

---

## 🧠 PREREQUISITES (FIRST TIME SETUP)

### Step 0 – Install Git and Python

```bash id="s0p1"
git --version
python --version
pip --version
```

👉 Install if not available

---

### Step 1 – Create GitHub repository

👉 Create a repo on GitHub

---

## 🚀 FROM SCRATCH IMPLEMENTATION

---

## Step 2 – Create project folder

```bash id="s2p1"
mkdir python-test-app
cd python-test-app
```

---

## Step 3 – Create application file (`app.py`)

```python id="s3p1"
def add(a, b):
    return a + b

def greet(name):
    return f"Hello, {name}!"
```

---

## Step 4 – Create test file (`test_app.py`)

```python id="s4p1"
from app import add, greet

def test_add():
    assert add(2, 3) == 5

def test_greet():
    assert greet("World") == "Hello, World!"
```

---

## Step 5 – Create requirements file (`requirements.txt`)

```text id="s5p1"
pytest
```

---

## Step 6 – Test locally (optional but recommended)

```bash id="s6p1"
pip install -r requirements.txt
pytest test_app.py -v
```

---

## Step 7 – Initialize Git and push to GitHub

```bash id="s7p1"
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

👉 Replace `<your-username>` and `<repo-name>`

---

## Step 8 – Create GitHub Actions workflow

Create folders:

```bash id="s8p1"
mkdir -p .github/workflows
```

Create file:

```id="s8p2"
.github/workflows/python-test.yml
```

Paste:

```yaml id="s8p3"
name: Python Build & Test

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run tests
        run: pytest test_app.py -v
```

---

## Step 9 – Commit and push workflow

```bash id="s9p1"
git add .
git commit -m "Added GitHub Actions test workflow"
git push origin main
```

---

## Step 10 – Verify workflow

1. Open your repo on GitHub
2. Go to **Actions tab**
3. Workflow runs automatically
4. Wait for **green check ✅**

---

## Step 11 – Check test results

👉 You should see:

```id="s11p1"
2 passed
```

---

## ✅ OUTPUT

* GitHub Actions workflow triggered on push
* Python environment setup automatically
* Tests executed successfully
* Output shows **2 passed**
* Workflow completed with green check
