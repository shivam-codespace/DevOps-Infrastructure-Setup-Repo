 
# 🚀 DevOps Project Setup with Maven, GitHub, Jenkins, Docker & Kubernetes (EKS)

This project demonstrates an **end-to-end CI/CD pipeline** deploying a Maven web application into **AWS EKS** using Jenkins.

---

## 📌 Tools Used
- **Maven** – Build Tool  
- **GitHub** – Source Code Management  
- **Jenkins** – CI/CD Orchestration  
- **Docker** – Containerization  
- **Kubernetes (EKS)** – Container Orchestration  

---

## 🔹 Step 1: Create EKS Management Host
- Launch new **Ubuntu VM** in AWS (t2.micro).  
- Connect via MobaXterm or SSH.  
- Install **kubectl**:
  ```bash
  curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
  chmod +x ./kubectl
  sudo mv ./kubectl /usr/local/bin
  kubectl version --short --client
````

* Install **AWS CLI**:

  ```bash
  sudo apt install unzip -y
  curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
  unzip awscliv2.zip
  sudo ./aws/install
  aws --version
  ```
* Install **eksctl**:

  ```bash
  curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
  sudo mv /tmp/eksctl /usr/local/bin
  eksctl version
  ```

---

## 🔹 Step 2: Create IAM Role

* Go to **IAM service** → Create Role → Select **EC2** use case.
* Attach **AdministratorAccess** policy.
* Role Name: `eksroleec2`.
* Attach this role to:

  * **EKS Management Host**
  * **Jenkins Server**

---

## 🔹 Step 3: Create EKS Cluster

* Create cluster with `eksctl`:

  ```bash
  eksctl create cluster --name ashokit-cluster --region ap-south-1 \
  --node-type t2.medium --zones ap-south-1a,ap-south-1b
  ```
* Wait \~10 minutes.
* Verify nodes:

  ```bash
  kubectl get nodes
  ```

---

## 🔹 Step 4: Jenkins Server Setup

* Launch **Ubuntu VM** in AWS (t2.medium).
* Enable **port 8080** in Security Groups.
* Install **Java & Jenkins**:

  ```bash
  sudo apt update
  sudo apt install fontconfig openjdk-17-jre -y
  java -version

  sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
    https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

  echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
    https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
    /etc/apt/sources.list.d/jenkins.list > /dev/null

  sudo apt-get update
  sudo apt-get install jenkins -y
  sudo systemctl enable jenkins
  sudo systemctl start jenkins
  ```
* Access Jenkins → `http://<public-ip>:8080/`
* Get admin password:

  ```bash
  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
  ```

---

## 🔹 Step 5: Configure Maven in Jenkins

* Go to `Manage Jenkins` → `Tools` → `Maven Installation`.
* Add Maven (`Maven-3.9.9`).

---

## 🔹 Step 6: Setup Docker in Jenkins

```bash
curl -fsSL get.docker.com | /bin/bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo docker version
```

---

## 🔹 Step 7: Install AWS CLI in Jenkins

```bash
sudo apt install unzip -y
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

---

## 🔹 Step 8: Install kubectl in Jenkins

```bash
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --short --client
```

---

## 🔹 Step 9: Configure kubeconfig in Jenkins

* On **EKS Management Host**:

  ```bash
  cat ~/.kube/config
  ```
* On **Jenkins Server**:

  ```bash
  cd /var/lib/jenkins
  sudo mkdir .kube
  sudo vi .kube/config
  ```
* Alternatively, run:

  ```bash
  aws eks update-kubeconfig --region ap-south-1 --name ashokit-cluster
  kubectl get nodes
  ```

---

## 🔹 Step 10: Jenkins CI/CD Pipeline

Create a **pipeline job** with the following Jenkinsfile:

```groovy
pipeline {
    agent any
    
    tools {
        maven "Maven-3.9.9"
    }

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/ashokitschool/maven-web-app.git'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Image') {
            steps {
                sh 'docker build -t ashokit/mavenwebapp .'
            }
        }

        stage('K8s Deployment') {
            steps {
                sh 'kubectl apply -f k8s-deploy.yml'
            }
        }
    }
}
```

---

## 🔹 Step 11: Access Application

* Open **Load Balancer URL (LBR)** in browser:

  ```
  http://<LBR>/context-path/
  ```

---

## 🔹 Step 12: Cleanup Resources

* Delete EKS Cluster:

  ```bash
  eksctl delete cluster --name ashokit-cluster --region ap-south-1
  ```
* Terminate EC2 instances to avoid billing.

---

✅ **End-to-End DevOps CI/CD Pipeline with EKS is ready!**

```

---
 