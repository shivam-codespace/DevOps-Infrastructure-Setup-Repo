
# 🗄️ Setup MySQL DB Server on AWS EC2 (Ubuntu)

This guide helps you install and configure **MySQL Server** on an **AWS EC2 Ubuntu instance**.

---

## 🔹 Step 0: Create Ubuntu VM
- Launch an **EC2 instance** with **Ubuntu AMI**.  
- Connect to the VM using **MobaXterm** or SSH.  

---

## 🔹 Step 1: Update the System
```bash
sudo apt update
````

---

## 🔹 Step 2: Install MySQL

```bash
sudo apt install mysql-server -y
```

---

## 🔹 Step 3: Check MySQL Status

```bash
sudo systemctl status mysql
```

✅ Ensure it shows **active (running)**.

---

## 🔹 Step 4: Login to MySQL

```bash
sudo mysql
```

---

## 🔹 Step 5: Set Root Password

Inside the MySQL shell, update root password:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YourPasswordHere';
```

Exit MySQL:

```sql
exit;
```

---

## 🔹 Step 6: Test MySQL with Sample Queries

Login again:

```bash
mysql -u root -p
```

Run the following SQL:

```sql
CREATE DATABASE ashokit;

USE ashokit;

CREATE TABLE emp (id INT, name VARCHAR(45));

INSERT INTO emp VALUES
(1, 'Virat'),
(2, 'Sachin'),
(3, 'Dhoni'),
(4, 'ABD');

SELECT * FROM emp;
```

Expected Output:

```
+----+--------+
| id | name   |
+----+--------+
|  1 | Virat  |
|  2 | Sachin |
|  3 | Dhoni  |
|  4 | ABD    |
+----+--------+
```

---

## ✅ Setup Complete!

Your **MySQL DB Server** is now running on AWS EC2 Ubuntu.

You can now:

* Connect from **applications**
* Use **JDBC/ORM frameworks**
* Integrate with **CI/CD pipelines**

---

```

---
 