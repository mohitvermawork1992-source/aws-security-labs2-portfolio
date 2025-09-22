# AWS Security Labs Portfolio

## Lab 1: EC2 + Security Groups

### ✅ Objective
- Launch a Linux EC2 instance
- Harden Security Groups by allowing only my public IP for SSH
- Allow ICMP traffic for ping testing
- Successfully connect via SSH and verify network reachability

---

### 🖥️ Steps Performed
1. **EC2 Instance Launch**  
   - Instance type: t3.micro  
   - OS: Amazon Linux 2023  
   - Key pair: `.pem` file created for secure SSH access  
   ![EC2 Instance](screenshots/1-ec2-instance.png)

2. **SSH Access from Laptop**  
   - Connected to EC2 via private key  
   - Verified login success  
   ![SSH Login](screenshots/2-ssh-login.png)

3. **Security Group Hardening**  
   - SSH (port 22) → allowed only from my public IP  
   - HTTP (port 80) → allowed for web traffic  
   - ICMP (All ICMP - IPv4) → allowed for ping test  
   ![Inbound Rules](screenshots/3-inbound-rules.png)

4. **Ping Verification**  
   - Confirmed ping success from local machine to EC2 public IP  
   ![Ping Success](screenshots/4-ping-success.png)

---

### 📌 Portfolio Line
**“Deployed and secured EC2 instance with restricted SSH access and verified network reachability using ICMP rules.”**

---

### 🔐 Skills Highlighted
- AWS EC2 Deployment
- Security Group Hardening
- SSH Key Management
- Network Testing (ICMP)
