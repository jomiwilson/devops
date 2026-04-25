# Experiment 3: Monolithic Application using Flask

## AIM

Develop and demonstrate a simple monolithic application using Python (Flask).

---

## 📖 THEORY

A **monolithic application** combines UI, business logic, and data handling in a single program.

---

## 🧠 PREREQUISITES

```bash
python --version
pip --version
```

---

## 🚀 FROM SCRATCH IMPLEMENTATION

### Step 1 – Create project folder

```bash id="m1p2q3"
mkdir monolithic-app
cd monolithic-app
```

---

### Step 2 – Install Flask

```bash id="f2l9k1"
pip install flask
```

---

### Step 3 – Create application file (`app.py`)

```python id="a3s8d7"
from flask import Flask, request, jsonify

app = Flask(__name__)
students = {}
next_id = 1

@app.route('/students', methods=['GET'])
def get_students():
    return jsonify(list(students.values()))

@app.route('/students', methods=['POST'])
def add_student():
    global next_id
    data = request.get_json()
    student = {'id': next_id, 'name': data['name'], 'roll': data['roll']}
    students[next_id] = student
    next_id += 1
    return jsonify(student), 201

@app.route('/students/<int:sid>', methods=['DELETE'])
def delete_student(sid):
    students.pop(sid, None)
    return jsonify({'msg': 'Deleted'})

if __name__ == '__main__':
    app.run(debug=True)
```

---

### Step 4 – Run the application

```bash id="r4n6b2"
python app.py
```

👉 Server runs at: http://localhost:5000

---

### Step 5 – Test using curl

#### ➤ Add a student

```bash id="c5z1x8"
curl -X POST http://localhost:5000/students \
-H "Content-Type: application/json" \
-d "{\"name\":\"Alice\",\"roll\":\"CS001\"}"
```

---

#### ➤ View all students

```bash id="v6k2l9"
curl http://localhost:5000/students
```

---

#### ➤ Delete a student

```bash id="d7q3w1"
curl -X DELETE http://localhost:5000/students/1
```

---

## ✅ OUTPUT

* Flask server runs successfully
* Student can be added using POST request
* Student list retrieved using GET request
* Student deleted using DELETE request
