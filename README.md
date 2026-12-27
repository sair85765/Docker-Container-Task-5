Overview
Deployed an Nginx Docker container on an AWS EC2 Ubuntu instance, pulled from Docker Hub, and exposed publicly on port 80.

Steps Performed
1. Opened Security Group Ports
Allowed inbound traffic in AWS Security Group (sg-0b7d8466ed6b56801):

SSH — TCP 22 — 0.0.0.0/0

HTTP — TCP 80 — 0.0.0.0/0

2. Connected to EC2 via SSH
Connected from Windows PowerShell (WSL2 SSH was hanging):

powershell
ssh -i C:\Users\sair8\OneDrive\Desktop\task4.pem ubuntu@13.232.229.94
3. Installed Docker
bash
sudo apt update -y
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
4. Pulled Nginx Image from Docker Hub
bash
sudo docker pull nginx:latest
5. Ran the Container
bash
sudo docker run -d -p 80:80 --name my-nginx nginx:latest
6. Verified Deployment
bash
sudo docker ps
curl http://localhost
Opened http://13.232.229.94 in browser → "Welcome to nginx!"

Problems Faced & Solutions
Problem	Solution
No Docker image available	Used official nginx:latest from Docker Hub
.pem key on Windows/OneDrive, WSL chmod unreliable	Copied key to WSL home: cp /mnt/c/... ~/ then chmod 400
SSH hung in WSL2 at Connecting... port 22	Verified AWS reachable via PowerShell Test-NetConnection; switched to Windows native SSH
MTU lowering & SSH algorithm flags in WSL didn't fix hang	Root cause was WSL2 network stack / firewall — bypassed with Windows SSH
docker ps → permission denied	Group change needs new session — used sudo for Docker commands
curl localhost returned HTML but browser timed out	Port 80 wasn't open — added HTTP rule in Security Group and saved
Browser auto-redirected to HTTPS	Explicitly used http://13.232.229.94
Final Result
Nginx container running on EC2

Exposed on port 80
