# Experiment 1: Git Operations & Pull Request

## AIM

Perform Git operations to commit, push, create branches, merge, and create a pull request on GitHub.

---

## 🧠 PREREQUISITES (First time only)

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## 🚀 FROM SCRATCH IMPLEMENTATION

### Step 1 – Create project folder

```bash
mkdir myproject
cd myproject
```

---

### Step 2 – Initialize Git repository

```bash
git init
```

---

### Step 3 – Create first file and commit

```bash
echo "# My DevOps Project" > README.md
git add README.md
git commit -m "Initial commit: add README"
```

---

### Step 4 – Create a new branch

```bash
git checkout -b feature/hello
```

---

### Step 5 – Add new file in feature branch

```bash
echo "Hello from feature branch" > hello.txt
git add hello.txt
git commit -m "feat: add hello.txt"
```

---

### Step 6 – Create repository on GitHub

1. Go to GitHub
2. Click **New Repository**
3. Name it: `myproject`
4. Click **Create repository**

---

### Step 7 – Connect local repo to GitHub

```bash
git remote add origin https://github.com/<your-username>/myproject.git
```

👉 Replace `<your-username>` with your GitHub username

---

### Step 8 – Push branch to GitHub

```bash
git push -u origin feature/hello
```

---

### Step 9 – Create Pull Request (on GitHub)

1. Open your repository
2. Click **Compare & pull request**
3. Add description
4. Click **Create pull request**

---

### Step 10 – Merge branch into main

```bash
git checkout main
git merge feature/hello
git push origin main
```

---

### Step 11 – Verify commit history

```bash
git log --oneline --graph
```

---

## ✅ OUTPUT

* Git repository initialized
* Files committed successfully
* Branch created and updated
* Changes pushed to GitHub
* Pull request created and merged
* Final changes visible in main branch
