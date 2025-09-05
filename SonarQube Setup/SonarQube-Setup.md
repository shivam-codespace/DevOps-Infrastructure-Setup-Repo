 
# 🚀 SonarQube Setup using Docker on AWS Linux VM

This guide explains how to set up **SonarQube** using Docker on an **Amazon Linux VM**.

---

## Step-1 : Setup Linux VM (Amazon Linux AMI)

1. Login into **AWS Cloud** account.  
2. Launch Linux VM using **EC2 service**.  
   - **AMI** : Amazon Linux  
   - **Instance Type** : t2.medium  
3. Connect to VM using **MobaXterm**.  

---

## Step-2 : Install Docker in Linux VM

```bash
sudo yum update -y 
sudo yum install docker -y
sudo service docker start
sudo usermod -aG docker ec2-user
exit
````

---

## Step-3 : Reconnect & Verify Docker Installation

Reconnect SSH into the VM, then check Docker version:

```bash
docker -v
```

---

## Step-4 : Run SonarQube using Docker Image

```bash
docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 sonarqube:lts-community
```

---

## Step-5 : Enable Security Group Port

* Go to **AWS Security Group** settings for the VM.
* Enable **Inbound Rule for port 9000**.

---

## Step-6 : Access SonarQube Server

Open browser and access:

👉 `http://public-ip:9000/`

---

## ✅ Done!

You now have **SonarQube running on Docker** inside an Amazon Linux VM 🎉

```

---
 