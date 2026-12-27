# Nginx on AWS EC2 with Docker

Deploy the official Nginx Docker image from Docker Hub on an AWS EC2 Ubuntu instance and expose it publicly on port 80.

## Tech Stack

- AWS EC2 (Ubuntu)
- Docker
- Nginx (`nginx:latest`)
- SSH from Windows PowerShell

## Prerequisites

- A running EC2 Ubuntu instance with a public IP
- The instance's `.pem` key pair
- Permission to edit the instance's Security Group

## Setup

### 1. Open Security Group ports

Add these inbound rules:

| Type | Protocol | Port | Source          |
|------|----------|------|-----------------|
| SSH  | TCP      | 22   | `<YOUR_IP>/32`  |
| HTTP | TCP      | 80   | `0.0.0.0/0`     |

> **Security note:** Limit SSH to your own IP address. Opening port 22 to `0.0.0.0/0` exposes it to the whole internet.

### 2. Connect to the instance

From Windows PowerShell:

```powershell
ssh -i C:\path\to\key.pem ubuntu@<EC2_PUBLIC_IP>
```

### 3. Install Docker

```bash
sudo apt update -y
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
```

The group change takes effect in a new login session. Until then, use `sudo` with Docker commands.

### 4. Pull the Nginx image

```bash
sudo docker pull nginx:latest
```

### 5. Run the container

```bash
sudo docker run -d -p 80:80 --name my-nginx nginx:latest
```

### 6. Verify the deployment

```bash
sudo docker ps
curl http://localhost
```

Then open `http://<EC2_PUBLIC_IP>` in a browser. You should see **"Welcome to nginx!"**

## Troubleshooting

| Problem | Solution |
|---------|----------|
| No Docker image available | Used the official `nginx:latest` image from Docker Hub |
| `chmod` unreliable on a `.pem` key stored in Windows/OneDrive (WSL) | Copied the key into the WSL home directory (`cp /mnt/c/... ~/`), then ran `chmod 400` on the copy |
| SSH hung in WSL2 while connecting to port 22 | Confirmed the instance was reachable with `Test-NetConnection` in PowerShell, then used Windows native SSH |
| Lowering MTU and changing SSH algorithm flags didn't fix the hang | The likely cause was the WSL2 network stack or a firewall; Windows SSH bypassed it |
| `docker ps` returned "permission denied" | The new group needs a new session; used `sudo` in the meantime |
| `curl localhost` worked but the browser timed out | Added the HTTP (port 80) inbound rule to the Security Group |
| Browser redirected to HTTPS | Entered `http://` explicitly |

## Result

The Nginx container runs on EC2 and is publicly accessible over HTTP on port 80.
