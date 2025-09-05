
---

# 🚀 Docker Setup Script (Ubuntu)

This repository contains a simple bash script to install **Docker CE** on Ubuntu (20.04 / 22.04 / later).

## 📋 Prerequisites

* An Ubuntu-based machine (local or cloud VM e.g., AWS EC2)
* `sudo` access

## 📌 Installation Steps

Clone this repository and run the script:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
chmod +x install-docker.sh
./install-docker.sh
```

## 🖥️ Script Content

```bash
#!/bin/bash
# Update system
sudo apt-get update -y
sudo apt-get upgrade -y

# Install dependencies
sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common gnupg lsb-release

# Add Docker’s official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker.gpg

# Set up repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt-get update -y
sudo apt-get install -y docker-ce docker-ce-cli containerd.io

# Start & enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Add user to docker group
sudo usermod -aG docker $USER

# Verify
docker --version
```

## ✅ Post-Installation

* Log out and log back in, or run:

  ```bash
  newgrp docker
  ```
* Verify Docker works without `sudo`:

  ```bash
  docker run hello-world
  ```

## 🎯 Features

* Installs **Docker CE** (Community Edition)
* Automatically enables Docker on startup
* Adds current user to the `docker` group

---
 