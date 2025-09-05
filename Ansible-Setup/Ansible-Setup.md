 

# 🛠️ Ansible Setup in Amazon Linux VMs

This guide explains how to set up **Ansible Control Node** and **Managed Nodes** on Amazon Linux EC2 instances.

---

## 🚀 Step-0: Create VMs

* Launch **3 Amazon Linux EC2 instances** (Free Tier Eligible - `t2.micro`).

  * **1 Control Node** → Where Ansible will be installed.
  * **2 Managed Nodes** → Servers that Ansible will manage.
* Allow **SSH (port 22)** in the Security Group.
* Connect to all 3 VMs using **MobaXterm** (or any SSH client).

---

## ⚙️ Step-1: Setup User on All VMs

Run the following on **all 3 VMs (Control + Managed Nodes):**

```bash
# Create ansible user
sudo useradd ansible
sudo passwd ansible
```

Configure sudoers:

```bash
sudo visudo
```

Add this line at the bottom:

```
ansible ALL=(ALL) NOPASSWD: ALL
```

Update SSHD configuration:

```bash
sudo vi /etc/ssh/sshd_config
```

Find and update:

```
# PasswordAuthentication no
PermitEmptyPasswords yes
```

Restart SSH service:

```bash
sudo service sshd restart
```

---

## ⚙️ Step-2: Install Ansible on Control Node

Run the following only on the **Control Node**:

```bash
# Switch to ansible user
sudo su ansible
cd ~

# Install Python
sudo yum install python3 -y

# Verify Python
python3 --version

# Install PIP (Python package manager)
sudo yum install -y python3-pip

# Install Ansible
pip3 install ansible --user

# Verify installation
ansible --version
```

Create Ansible config directory:

```bash
sudo mkdir /etc/ansible
```

---

## 🔑 Step-3: Configure SSH Access

On the **Control Node (as ansible user):**

```bash
# Switch to ansible user
sudo su ansible

# Generate SSH key
ssh-keygen
```

Press **Enter** for all prompts (no passphrase).

Copy key to each **Managed Node**:

```bash
ssh-copy-id ansible@<ManagedNode-Private-IP>
```

Example:

```bash
ssh-copy-id ansible@172.31.44.90
```

✅ Repeat for each managed node.

---

## 📂 Step-4: Configure Inventory

Edit the inventory file:

```bash
sudo vi /etc/ansible/hosts
```

Add your managed nodes:

```ini
[webservers]
172.31.47.247

[dbservers]
172.31.44.90
```

---

## ✅ Step-5: Test Connectivity

Run from the **Control Node**:

```bash
ansible all -m ping
```

Expected output:

```
172.31.47.247 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
172.31.44.90 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

🎉 Congratulations! Ansible is now successfully set up to manage your Amazon Linux VMs.

---
 
