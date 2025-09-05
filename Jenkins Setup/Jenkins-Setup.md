
---

# 🚀 Jenkins Server Setup on Linux VM (Ubuntu)

### **Step 1: Create Linux VM**

* Launch an **Ubuntu VM** in AWS EC2 (recommended: **t2.medium**).
* In **Security Group Inbound Rules**, allow **TCP 8080** (Jenkins port).
* Connect to the VM using **MobaXterm / SSH**.

---

### **Step 2: Install Java**

```bash
sudo apt update -y
sudo apt install -y fontconfig openjdk-17-jre
java -version
```

✅ Verify Java is installed.

---

### **Step 3: Install Jenkins**

```bash
# Import Jenkins key
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

# Add Jenkins repo
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Update & Install Jenkins
sudo apt-get update -y
sudo apt-get install -y jenkins
```

---

### **Step 4: Start Jenkins**

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

---

### **Step 5: Verify Jenkins Service**

```bash
sudo systemctl status jenkins
```

✅ Should show **Active (running)**.

---

### **Step 6: Access Jenkins Web UI**

* Open browser:

  ```
  http://<VM_PUBLIC_IP>:8080/
  ```

---

### **Step 7: Get Jenkins Initial Admin Password**

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

✅ Copy the password shown.

---

### **Step 8: Configure Jenkins**

* Paste the password in browser.
* Install **suggested plugins**.
* Create **Admin User**.

---

👉 At this point, Jenkins is ready 🎉

 