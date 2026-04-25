# Experiment 9: Clone, Modify and Push Repository

## AIM

Clone a GitHub repository, modify a file, and push the changes back to the repository.

---

## 🧠 PREREQUISITES (FIRST TIME SETUP)

### Step 0 – Install Git

```bash id="s0g1"
git --version
```

👉 Install Git if not available

---

### Step 1 – Configure Git (only once)

```bash id="s1g1"
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

---

## 🚀 FROM SCRATCH IMPLEMENTATION

---

## Step 2 – Create repository on GitHub

1. Go to GitHub
2. Click **New Repository**
3. Enter repository name
4. Click **Create repository**

---

## Step 3 – Clone repository

```bash id="s3g1"
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

👉 Replace `<your-username>` and `<repo-name>`

---

## Step 4 – Check repository contents

```bash id="s4g1"
ls
```

(Windows PowerShell alternative)

```powershell id="s4g2"
dir
```

---

## Step 5 – Modify a file

```bash id="s5g1"
echo "Updated content" >> README.md
```

---

## Step 6 – View changes

```bash id="s6g1"
cat README.md
git diff
```

---

## Step 7 – Add changes to staging

```bash id="s7g1"
git add README.md
```

---

## Step 8 – Commit changes

```bash id="s8g1"
git commit -m "docs: update README with new content"
```

---

## Step 9 – Push changes to GitHub

```bash id="s9g1"
git push origin main
```

---

## Step 10 – Verify commit history

```bash id="s10g1"
git log --oneline -3
```

---

## ✅ OUTPUT

* Repository cloned successfully
* File modified and saved
* Changes committed locally
* Changes pushed to GitHub
* Updated content visible in repository
