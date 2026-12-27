# Module 01: End-to-End AWS Ubuntu Web Deployment

**Live Endpoint:** `http://13.60.64.232`  
**Stack:** AWS EC2 (Ubuntu LTS) • Nginx / Apache • HTML5 & CSS3 • OpenSSH (`scp` / `ssh`) • Git & GitHub

![AJULO_sec Live Preview](screenshot1.png)

---

## Overview
This project documents the complete lifecycle of provisioning a cloud virtual machine from scratch, configuring a production web server, developing a responsive portfolio frontend locally, and deploying it securely using Linux file permissions and version control.

---

## Architecture & Workflow

```text
[Local Workstation: Kali Linux]
       │
       ├── 1. Develop & test index.html + style.css
       ├── 2. Transfer artifacts securely via SCP (Port 22 / SSH Key)
       ▼
[AWS EC2 Instance: Ubuntu Server]
       │
       ├── 3. Move files to /var/www/html/ & enforce chmod 644
       ├── 4. Serve static assets over HTTP (Port 80)
       ▼
[GitHub Repository: agger01/devsecops-portfolio]
       │
       └── 5. Version-control source code, docs, and preview artifacts
```

---

## Step-by-Step Implementation

### Phase 1: Cloud Provisioning & Network Security (AWS)
1. **Compute Setup:** Launched an **Ubuntu LTS EC2 instance** on AWS (`13.60.64.232`).
2. **Access Control:** Generated an RSA `.pem` key pair (`ubuntu-keypair.pem`) and restricted local private key permissions (`chmod 400`) to satisfy SSH security checks.
3. **Firewall / Security Group Rules:** Configured inbound rules to allow only necessary traffic:
   * **Port 22 (SSH):** Restricted administrative terminal access.
   * **Port 80 (HTTP):** Public web traffic for visitors.

---

### Phase 2: Web Server Installation & Verification
1. **Remote Connection:** Connected to the cloud instance from the local workstation:
   ```bash
   ssh -i ~/Downloads/ubuntu-keypair.pem ubuntu@13.60.64.232
   ```
2. **System Updates & Web Server Setup:** Updated OS package repositories and installed/enabled the web server (`nginx` / `apache2`):
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install nginx -y
   sudo systemctl enable --now nginx
   ```
3. **Service Health Check:** Verified the web server was actively listening on Port 80 (`curl -I localhost` returning `HTTP/1.1 200 OK`).

---

### Phase 3: Local Frontend Development (Kali Linux)
1. Created a dedicated local project workspace (`~/Ajulo_sec`) to separate development from production.
2. Built semantic HTML5 (`index.html`) and custom dark-mode CSS3 (`style.css`) tailored to highlight Cloud, Linux, and DevSecOps capabilities.

---

### Phase 4: Secure File Transfer & Least-Privilege Permissions
1. **Encrypted Transfer (`SCP`):** Transferred the frontend assets from the local Kali workstation to the AWS `ubuntu` home directory over SSH:
   ```bash
   scp -i ~/Downloads/ubuntu-keypair.pem index.html style.css ubuntu@13.60.64.232:~/
   ```
2. **Production Deployment & Permissions:** Elevated privileges via `sudo` to move the files into the web root (`/var/www/html/`) and applied **Least Privilege** file permissions (`644` -> `rw-r--r--`):
   ```bash
   sudo mv -f ~/index.html ~/style.css /var/www/html/
   sudo chmod 644 /var/www/html/index.html /var/www/html/style.css
   ```
   * **Security Rationale:** `chmod 644` ensures `root` owns and modifies the files while the web server process (`www-data`) and external visitors have read-only access.

---

### Phase 5: Version Control & Documentation (Git & GitHub)
1. Structured the project into a modular monorepo (`agger01/devsecops-portfolio`) to house future Linux hardening, Docker/Kubernetes, CI/CD, and Python automation labs.
2. Authenticated via a scoped **GitHub Personal Access Token (PAT)** and pushed all source code, screenshots, and architecture docs to `main`.

---

## Key Takeaways & Troubleshooting Notes
* **Path & Privilege Separation:** Staging files in `~/` via `scp` before moving them into `/var/www/html/` with `sudo` prevents exposing root SSH logins over the network.
* **Cache Verification:** Used hard browser refreshes (`Ctrl + Shift + R`) and `curl -I` header checks to verify live updates immediately after deployment.
* **Next Iteration:** Automate this manual `scp` + `ssh` deployment pipeline using **GitHub Actions** in [Module 04](../04-cicd-pipelines).
