 
# 🚀 DevOps Project Setup with CI/CD Pipeline

This project demonstrates a **complete DevOps CI/CD pipeline** using:  
- **GitHub** – Source Code Management  
- **Maven** – Build Tool  
- **SonarQube** – Code Quality Analysis  
- **Nexus Repository** – Artifact Storage  
- **Tomcat** – Deployment Server  
- **Jenkins** – CI/CD Orchestration  

---

## 📌 Infrastructure Setup

### 🔹 Step 1: Setup Jenkins
- Launch an **Ubuntu EC2 VM (t2.medium)** in AWS.  
- Open **port 8080** in security groups.  
- Install Java & Jenkins:  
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
````

* Access Jenkins: `http://<public-ip>:8080/`
* Get Admin Password:

  ```bash
  sudo cat /var/lib/jenkins/secrets/initialAdminPassword
  ```
* Create Admin Account & Install Suggested Plugins.

---

### 🔹 Step 2: Setup Maven

* Configure Maven as **Global Tool** in Jenkins:

  * `Manage Jenkins` → `Tools` → `Maven` → Add Maven installation.

---

### 🔹 Step 3: Setup Docker (Optional for Jenkins)

```bash
curl -fsSL get.docker.com | /bin/bash
sudo usermod -aG docker jenkins
sudo usermod -aG docker ubuntu
sudo systemctl restart jenkins
```

---

### 🔹 Step 4: Setup SonarQube

* Launch a **Linux VM** in AWS (t2.medium).
* Install Docker & run SonarQube:

  ```bash
  sudo yum update -y
  sudo yum install docker -y
  sudo service docker start
  sudo usermod -aG docker ec2-user
  exit
  # Reconnect and run SonarQube
  docker run -d --name sonarqube -p 9000:9000 sonarqube:lts-community
  ```
* Open **port 9000** in security groups.
* Access SonarQube: `http://<public-ip>:9000/`
* Generate a **SonarQube Token** → Save in Jenkins Credentials as **Secret Text**.

---

### 🔹 Step 5: Setup Nexus Repository

* Launch a **Linux VM** in AWS.
* Install Nexus (via Docker or direct install). Example (Docker way):

  ```bash
  docker run -d -p 8081:8081 --name nexus sonatype/nexus3
  ```
* Open **port 8081** in security groups.
* Access Nexus: `http://<public-ip>:8081/`
* Create a **Maven Repository** (`ashokit-snapshot-repository`).
* Add Jenkins Credential (**Nexus-Credentials**).

---

### 🔹 Step 6: Setup Tomcat Server

* Launch a **Linux VM** in AWS.
* Download & Install Tomcat:

  ```bash
  wget https://downloads.apache.org/tomcat/tomcat-9/v9.0.80/bin/apache-tomcat-9.0.80.tar.gz
  tar -xvzf apache-tomcat-9.0.80.tar.gz
  mv apache-tomcat-9.0.80 tomcat9
  cd tomcat9/bin
  ./startup.sh
  ```
* Open **port 8080** in security groups.
* Configure Tomcat user in `tomcat-users.xml`:

  ```xml
  <role rolename="manager-gui"/>
  <role rolename="manager-script"/>
  <user username="admin" password="admin123" roles="manager-gui,manager-script"/>
  ```
* Add Jenkins **SSH Agent Credentials** for Tomcat Server.

---

## 📌 Jenkins Pipeline (Scripted)

Create a **Jenkins Pipeline Job** and use the following Jenkinsfile:

```groovy
node {

    stage('Clone Repository') {
        git credentialsId: 'GIT-Credentials', url: 'https://github.com/ashokitschool/maven-web-app.git'
    }

    stage('Maven Build') {
        def mavenHome = tool name: "Maven-3.9.4", type: "maven"
        def mavenCMD = "${mavenHome}/bin/mvn"
        sh "${mavenCMD} clean package"
    }

    stage('SonarQube Analysis') {
        withSonarQubeEnv('Sonar-Server-7.8') {
            def mavenHome = tool name: "Maven-3.8.6", type: "maven"
            def mavenCMD = "${mavenHome}/bin/mvn"
            sh "${mavenCMD} sonar:sonar"
        }
    }

    stage('Upload to Nexus') {
        nexusArtifactUploader artifacts: [[
            artifactId: '01-Maven-Web-App',
            classifier: '',
            file: 'target/01-maven-web-app.war',
            type: 'war'
        ]],
        credentialsId: 'Nexus-Credentials',
        groupId: 'in.ashokit',
        nexusUrl: '13.127.185.241:8081',
        nexusVersion: 'nexus3',
        protocol: 'http',
        repository: 'ashokit-snapshot-repository',
        version: '1.0-SNAPSHOT'
    }

    stage('Deploy to Tomcat') {
        sshagent(['Tomcat-Server-Agent']) {
            sh 'scp -o StrictHostKeyChecking=no target/01-maven-web-app.war ec2-user@15.207.100.83:/home/ec2-user/apache-tomcat-9.0.80/webapps'
        }
    }
}
```

---

## ✅ Pipeline Flow Summary

1. **Clone Source Code** from GitHub
2. **Build Artifact** using Maven
3. **Analyze Code Quality** with SonarQube
4. **Upload Artifact** to Nexus Repository
5. **Deploy Application** to Tomcat Server

🎉 End-to-end DevOps pipeline successfully configured!

---

```

---
 