 
## 🐳 Docker Compose Setup

### Step 1: Install Docker (if not already installed)

```bash
sudo yum install -y docker   # Amazon Linux / CentOS
# OR
sudo apt update && sudo apt install -y docker.io   # Ubuntu/Debian
```

Enable and start Docker:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

Check Docker:

```bash
docker --version
```

---

### Step 2: Download Docker Compose Binary

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" \
  -o /usr/local/bin/docker-compose
```

---

### Step 3: Apply Execute Permissions

```bash
sudo chmod +x /usr/local/bin/docker-compose
```

---

### Step 4: Verify Installation

```bash
docker-compose --version
```

Expected output:

```
docker-compose version 1.24.0, build 0aa59064
```

---

⚡ **Tip:**
The latest Docker Compose (v2.x) is now included as a Docker plugin. If you want the **newer version**:

```bash
sudo curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m) \
 -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker compose version   # (notice: no dash `-`, it’s `docker compose`)
```

---
 