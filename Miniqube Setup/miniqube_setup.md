 
---
 
# 🚀 Setup Minikube on AWS EC2 (Ubuntu)

This guide explains how to set up **Minikube** (Kubernetes local cluster) on an **Ubuntu EC2 instance**.

---

## 🔹 Step 1: Setup Linux VM
- Login into **AWS Cloud** account  
- Create a **Linux VM** with **Ubuntu AMI**  
  - Instance Type: `t2.medium` or `t3.medium`  
  - Storage: **50 GB** (default is 8 GB, increase to avoid space issues)  
- Connect to the VM using **SSH client**  

---

## 🔹 Step 2: Install Docker in Ubuntu VM
```bash
sudo apt update
curl -fsSL get.docker.com | /bin/bash
sudo usermod -aG docker ubuntu 
exit
````

⚠️ **Note**: Run `exit` and re-login to apply Docker group permissions.

---

## 🔹 Step 3: Update System Packages & Install Minikube Dependencies

```bash
sudo apt update
sudo apt install -y curl wget apt-transport-https
```

---

## 🔹 Step 4: Install Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

sudo install minikube-linux-amd64 /usr/local/bin/minikube

minikube version
```

---

## 🔹 Step 5: Install Kubectl (Kubernetes Client)

```bash
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version -o yaml
```

---

## 🔹 Step 6: Start Minikube Server

```bash
minikube start --driver=docker
```

---

## 🔹 Step 7: Check Minikube Status

```bash
minikube status
```

---

## 🔹 Step 8: Access Kubernetes Cluster

```bash
kubectl cluster-info
```

---

## 🔹 Step 9: Access Kubernetes Nodes

```bash
kubectl get nodes
```

---

## ✅ Setup Complete!

You now have a **Kubernetes Cluster (Minikube)** running inside your **Ubuntu EC2 VM**.

You can:

* Deploy applications using `kubectl apply -f <manifest.yaml>`
* Explore Kubernetes features locally before moving to production

---

```

---
 