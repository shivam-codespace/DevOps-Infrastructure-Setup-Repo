 
# 🚀 Project Setup using Jenkins, Maven, GitHub & Docker

This guide walks you through setting up a **CI/CD pipeline** using the following tools:  
- **Maven**  
- **GitHub**  
- **Jenkins**  
- **Docker**  

---

## Step-1 : Jenkins Server Setup in Linux VM

1. Create **Ubuntu VM** using AWS EC2 (t2.medium).  
2. Enable **8080 Port** in Security Group Inbound Rules.  
3. Connect to VM using **MobaXterm**.  

### Install Java
```bash
sudo apt update
sudo apt install fontconfig openjdk-17-jre
java -version
````

### Install Jenkins

```bash
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install jenkins
```

### Start Jenkins

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

### Verify Jenkins

```bash
sudo systemctl status jenkins
```

Access Jenkins in browser:
👉 `http://public-ip:8080/`

Get Jenkins admin password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

➡️ Create **Admin Account** & Install Required Plugins.

---

## Step-2 : Configure Maven as Global Tool in Jenkins

* Navigate to:
  **Manage Jenkins → Tools → Maven Installation → Add Maven**

---

## Step-3 : Setup Docker in Jenkins

```bash
curl -fsSL get.docker.com | /bin/bash
sudo usermod -aG docker jenkins
sudo usermod -aG docker ubuntu
sudo systemctl restart jenkins
sudo docker version
```

---

## Step-4 : Create Jenkins Job

### Pipeline Stages

1. Clone Git Repo
2. Maven Build
3. Create Docker Image
4. Run Docker Container

### Jenkins Pipeline Script

```groovy
pipeline {
    agent any
    
    tools{
        maven 'Maven-3.9.9'
    }
    stages {
        stage('clone') {
            steps {
              git 'https://github.com/ashokitschool/maven-web-app.git'
            }
        }
        stage('build'){
            steps{
                 sh 'mvn clean package'
            }
        }
        stage('docker image'){
            steps {
                sh 'docker build -t ashokit/mavenwebapp .'
            }
        }
        stage('docker container'){
            steps{
                sh 'docker stop javaapp'
                sh 'docker rm javaapp'
                sh 'docker run -d -p 8081:8080 --name javaapp ashokit/mavenwebapp'
            }
        }
    }
}
```

---

## Step-5 : Trigger Jenkins Job

* Run the Jenkins pipeline job.

---

## Step-6 : Enable Host Port in Security Group

* Add inbound rule for application port (`8081`).

---

## Step-7 : Access Application in Browser

👉 `http://public-ip:8081/maven-web-app/`

✅ Application should be accessible.

---

## Step-8 : Cleanup

Delete AWS resources after practice to avoid extra billing.

---

## ✅ You are done!

Your CI/CD setup using **Jenkins + Maven + GitHub + Docker** is complete. 🎉

```

---
 
