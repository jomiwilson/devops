# Experiment 6: Kubernetes using kubectl (Create, Scale, Manage)

## AIM

Use kubectl commands to create, scale, and manage Kubernetes resources like pods and deployments.

---

## 🧠 PREREQUISITES (FIRST TIME SETUP)

### Step 0 – Install Docker

Download and install Docker Desktop
Start Docker

Check:

```bash
docker --version
```

---

### Step 1 – Install kubectl

Check:

```bash
kubectl version --client
```

---

### Step 2 – Install Minikube (local Kubernetes)

Check:

```bash
minikube version
```

---

## 🚀 FROM SCRATCH IMPLEMENTATION

---

## Step 3 – Start Kubernetes cluster

```bash
minikube start
```

---

### Verify cluster

```bash
kubectl get nodes
```

---

## Step 4 – Create a deployment

```bash
kubectl create deployment myapp --image=nginx:latest
```

---

### Verify deployment and pods

```bash
kubectl get deployments
kubectl get pods
```

---

## Step 5 – Scale the deployment

### Scale up to 3 replicas

```bash
kubectl scale deployment myapp --replicas=3
kubectl get pods
```

---

### Scale down to 1 replica

```bash
kubectl scale deployment myapp --replicas=1
kubectl get pods
```

---

## Step 6 – Expose deployment as a service

```bash
kubectl expose deployment myapp --port=80 --type=NodePort
kubectl get services
```

---

## Step 7 – Access the application

```bash
minikube service myapp
```

👉 Browser opens nginx page

---

## Step 8 – Inspect resources

### Get pods

```bash
kubectl get pods
```

---

### Describe pod (replace with actual pod name)

```bash
kubectl describe pod <pod-name>
```

---

### View logs

```bash
kubectl logs <pod-name>
```

---

## Step 9 – Create deployment using YAML

### Create file: deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: nginx:latest
        ports:
        - containerPort: 80
```

---

### Apply YAML file

```bash
kubectl apply -f deployment.yaml
kubectl get all
```

---

## Step 10 – Delete resources

```bash
kubectl delete deployment myapp
kubectl delete service myapp
```

---

## Step 11 – Stop cluster (optional cleanup)

```bash
minikube stop
```

---

## ✅ OUTPUT

* Kubernetes cluster started
* Deployment created successfully
* Pods running and scalable
* Service exposed and accessible
* YAML deployment executed correctly
* Resources cleaned up successfully
