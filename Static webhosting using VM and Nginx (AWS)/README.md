
# 📘 STANDARD OPERATING PROCEDURE (SOP)

## Frontend Deployment on AWS EC2 using NGINX

## 1. Purpose

Defines a **secure, repeatable process** for deploying frontend applications on AWS EC2 using **NGINX**, including **instance provisioning**, **security group setup**, and **application deployment**, ensuring **VAPT compliance**.

---

## 2. Scope

* All frontend deployments on AWS EC2
* Static websites and React-based applications
* Ports **8100** and **8200**
* Applications served at `/` and `/aimine`
* **Excludes backend services**

---

## 📍 Important: AWS Regions & Region-Based Services

**⚠️ Critical:** All AWS services used in this SOP are **region-specific**. Understanding regions is essential for deployment and cost management.

### What is an AWS Region?

An **AWS Region** is a geographical area where AWS has multiple data centers (Availability Zones). Each region is completely independent and isolated from others.

### Region-Based Services in This SOP

| Service | Region-Based? | Impact | Notes |
| ------- | ------------- | ------ | ----- |
| **EC2 Instances** | ✅ Yes | Instance exists only in selected region | Must select region during launch |
| **Security Groups** | ✅ Yes | SG is tied to specific region & VPC | Cannot use SG from another region |
| **Key Pairs** | ✅ Yes | Key pair is region-specific | Need separate key pair per region |
| **EBS Storage** | ✅ Yes | Storage attached to instance in region | Cannot move storage across regions |
| **VPC** | ✅ Yes | VPC is region-specific | Each region has default VPC |
| **Elastic IPs** | ✅ Yes | IP address tied to region | Cannot transfer IP to another region |

### Available AWS Regions (Examples)

| Region Code | Region Name | Location |
| ----------- | ----------- | -------- |
| `us-east-1` | N. Virginia | USA (East Coast) |
| `us-west-2` | Oregon | USA (West Coast) |
| `eu-west-1` | Ireland | Europe |
| `ap-south-1` | Mumbai | Asia Pacific (India) |
| `ap-southeast-1` | Singapore | Asia Pacific (Southeast) |
| `ap-northeast-1` | Tokyo | Asia Pacific (Japan) |

### How to Check Your Current Region

1. **AWS Management Console:** Top-right corner shows current region
2. **CLI Command:**
   ```bash
   aws ec2 describe-regions --region-names us-east-1
   ```

### Selecting the Right Region for Your Deployment

**Factors to Consider:**

1. **Latency/Performance:** Choose region closest to your users
   - Users in India → `ap-south-1` (Mumbai)
   - Users in Europe → `eu-west-1` (Ireland)
   - Users in USA → `us-east-1` or `us-west-2`

2. **Cost:** Pricing varies by region
   - Some regions are more expensive than others
   - Check AWS pricing calculator for your region

3. **Service Availability:** Not all services available in all regions
   - Check AWS service availability matrix

4. **Compliance:** Data residency requirements
   - Some data must stay in specific regions

### Region Selection for This Project

**Recommended:** `ap-south-1` (Mumbai) for India-based users

**Steps to Change Region:**

1. Go to **AWS Management Console**
2. Click region dropdown (top-right)
3. Select desired region
4. All subsequent operations will be in that region

### Important: Resources Are Region-Specific

**Example Scenario:**

```
If you create EC2 instance in us-east-1:
├── Instance exists ONLY in us-east-1
├── Security Group is ONLY in us-east-1
├── Key Pair is ONLY in us-east-1
└── Cannot access from us-west-2 console

If you switch to us-west-2:
├── You won't see the instance
├── You won't see the security group
├── You won't see the key pair
└── Must switch back to us-east-1 to manage resources
```

### Multi-Region Deployment (Advanced)

If you want to deploy in multiple regions:

```bash
# Each region needs separate resources:
Region 1 (us-east-1):
  ├── EC2 Instance
  ├── Security Group
  └── Key Pair

Region 2 (ap-south-1):
  ├── EC2 Instance (separate)
  ├── Security Group (separate)
  └── Key Pair (separate)
```

### Cost Implications of Regions

```
Running t2.micro in different regions (approximate monthly cost):

us-east-1 (N. Virginia):     $8.50/month
eu-west-1 (Ireland):         $9.20/month
ap-south-1 (Mumbai):         $7.80/month  ← Cheapest for India
ap-northeast-1 (Tokyo):      $10.50/month
```

### Checking Region-Specific Resources

```bash
# List EC2 instances in current region
aws ec2 describe-instances --region us-east-1

# List security groups in current region
aws ec2 describe-security-groups --region us-east-1

# List key pairs in current region
aws ec2 describe-key-pairs --region us-east-1
```

### Region Checklist Before Starting

- [ ] Decided which region to use (e.g., `ap-south-1`)
- [ ] Switched AWS Console to that region
- [ ] Noted the region code for reference
- [ ] Aware that all resources will be region-specific
- [ ] Understand that switching regions won't show these resources
- [ ] Checked pricing for selected region

---

## 3. Assumptions & Prerequisites

* AWS account with EC2, Security Group, and Key Pair creation permissions
* Local machine with SSH client installed
* User has **sudo** privileges on EC2 instance
* NGINX is the web server
* Build artifacts ready via `npm run build`
* Internet connectivity to AWS Management Console

---

## 4. AWS EC2 Instance, Security Group & Key Pair Setup

### 4.1 Create Key Pair (One-time Setup)

**Purpose:** Generate SSH credentials for secure EC2 access

#### Step 1: Navigate to Key Pair Console

1. Login to **AWS Management Console**
2. Go to **EC2 Dashboard → Key Pairs** (under Network & Security)
3. Click **Create Key Pair**

#### Step 2: Configure Key Pair

* **Name:** `cloud-resume-key` (or your preferred name)
* **Key Pair Type:** RSA
* **Private Key Format:** `.pem` (for Linux/Mac) or `.ppk` (for PuTTY on Windows)
* Click **Create Key Pair**

#### Step 3: Download & Secure the Key

* Browser will automatically download `cloud-resume-key.pem`
* **Store securely** on your local machine (e.g., `~/.ssh/cloud-resume-key.pem`)
* **Never commit to Git or share publicly**

#### Step 4: Set Correct Permissions (Linux/Mac)

```bash
# Navigate to your SSH directory
cd ~/.ssh

# Set restrictive permissions (required for SSH)
chmod 400 cloud-resume-key.pem

# Verify permissions
ls -la cloud-resume-key.pem
# Output should show: -r--------
```

**⚠️ Important:** SSH will refuse to connect if permissions are not `400` or `600`

#### Step 5: Verify Key Pair (Optional)

```bash
# Check key fingerprint
ssh-keygen -l -f cloud-resume-key.pem

# View key details
ssh-keygen -y -f cloud-resume-key.pem
```

---

### 4.2 Create Security Group

**Purpose:** Define firewall rules for EC2 instance access

#### Step 1: Navigate to Security Groups

1. Go to **EC2 Dashboard → Security Groups** (under Network & Security)
2. Click **Create Security Group**

#### Step 2: Configure Security Group

* **Security Group Name:** `frontend-sg`
* **Description:** `Security Group for Frontend EC2 Deployment - Cloud Resume`
* **VPC:** Select your default VPC (or custom VPC if applicable)
* Click **Create Security Group**

#### Step 3: Add Inbound Rules

After creation, select the security group and click **Edit Inbound Rules**

| Rule # | Type | Protocol | Port Range | Source                    | Description                          |
| ------ | ---- | -------- | ---------- | ------------------------- | ------------------------------------ |
| 1      | SSH  | TCP      | 22         | Your IP/32 or 0.0.0.0/0  | SSH access (restrict to your IP)     |
| 2      | HTTP | TCP      | 8100       | 0.0.0.0/0                | Static Website (Port 8100)           |
| 3      | HTTP | TCP      | 8200       | 0.0.0.0/0                | AIMine Frontend (Port 8200)          |

**⚠️ Security Best Practice:** For SSH (Port 22), restrict source to your IP address instead of `0.0.0.0/0`

To find your IP:
```bash
curl https://checkip.amazonaws.com
# Output: Your.Public.IP.Address
```

Then use `Your.Public.IP.Address/32` as the source for SSH rule.

#### Step 4: Outbound Rules

* Default: Allow all outbound traffic (recommended for frontend deployments)
* Click **Save Rules**

---

### 📌 Understanding Inbound vs Outbound Rules

**This is crucial for understanding Security Groups:**

#### Inbound Rules (Traffic Coming INTO Your EC2 Instance)

* **Direction:** Outside world → Your EC2 instance
* **Use Case:** Allows external users/services to reach your application
* **Examples:**
  - SSH (Port 22): Allows you to connect from your local machine
  - HTTP (Port 8100): Allows users on the internet to access your website
  - HTTP (Port 8200): Allows users to access your AIMine application
* **In Simple Terms:** "What can reach my instance from the internet?"

**Inbound Rule Analogy:** Think of it as a **door to your house**. Inbound rules define who can knock on the door and enter.

#### Outbound Rules (Traffic Going OUT FROM Your EC2 Instance)

* **Direction:** Your EC2 instance → Outside world
* **Use Case:** Allows your EC2 instance to communicate with external services
* **Examples:**
  - HTTPS (Port 443): Allows your instance to fetch updates, download packages
  - DNS (Port 53): Allows your instance to resolve domain names
  - HTTP (Port 80): Allows your instance to make API calls to external services
* **In Simple Terms:** "What can my instance reach on the internet?"

**Outbound Rule Analogy:** Think of it as **windows in your house**. Outbound rules define what your instance can access outside.

#### Quick Comparison Table

| Aspect | Inbound | Outbound |
| ------ | ------- | -------- |
| **Direction** | Outside → Instance | Instance → Outside |
| **Purpose** | Allow external access | Allow instance to reach external services |
| **Default** | Deny all (restrictive) | Allow all (permissive) |
| **Example** | User accesses website on port 8100 | Instance downloads npm packages |
| **Security** | More restrictive (whitelist what's needed) | Usually allow all for frontend apps |

#### Real-World Scenario

**Inbound Example:**
```
User on Internet (203.0.113.45) → Wants to access your website
Security Group checks: "Is port 8100 open to 0.0.0.0/0?"
Answer: YES → User can access the website ✅
```

**Outbound Example:**
```
Your EC2 Instance → Needs to download NGINX updates from AWS repository
Security Group checks: "Can instance reach port 443 (HTTPS) to outside?"
Answer: YES (default allow all) → Download succeeds ✅
```

#### For Your Cloud Resume Deployment

* **Inbound Rules Needed:**
  - SSH (22) from your IP → So you can manage the instance
  - HTTP (8100) from 0.0.0.0/0 → So users can see your resume website
  - HTTP (8200) from 0.0.0.0/0 → So users can see your AIMine app

* **Outbound Rules:**
  - Default allow all → Your instance can download packages, updates, and make API calls

---

### 4.3 Launch EC2 Instance

#### Step 1: Navigate to EC2 Launch

1. Go to **EC2 Dashboard → Instances → Launch Instances**

#### Step 2: Select AMI

* **AMI:** Amazon Linux 2 (latest) - Free tier eligible
* Click **Select**

#### Step 3: Choose Instance Type

* **Instance Type:** `t2.micro` (free tier) or `t2.medium` (recommended for better performance)
* Click **Next: Configure Instance Details**

#### Step 4: Configure Instance Details

* **Number of Instances:** 1
* **Network:** Default VPC
* **Subnet:** Default subnet
* **Auto-assign Public IP:** Enable (required for external access)
* **IAM Role:** None (unless you need AWS service access)
* Click **Next: Add Storage**

#### Step 5: Add Storage

* **Size:** 20 GB (default 8GB may be insufficient)
* **Volume Type:** gp2 (General Purpose)
* **Delete on Termination:** Yes
* Click **Next: Add Tags**

#### Step 6: Add Tags (Optional but Recommended)

| Key         | Value                    |
| ----------- | ------------------------ |
| Name        | cloud-resume-frontend    |
| Environment | Learning/Development     |
| Project     | Cloud Resume Challenge   |

Click **Next: Configure Security Group**

#### Step 7: Configure Security Group

* **Select an existing security group:** Choose `frontend-sg` (created in Section 4.2)
* Click **Review and Launch**

#### Step 8: Review and Launch

* Review all settings
* Click **Launch**
* **Select Key Pair:** Choose `cloud-resume-key` (created in Section 4.1)
* Check acknowledgment: "I acknowledge that I have access to the selected private key file..."
* Click **Launch Instances**

#### Step 9: Verify Instance Launch

1. Go to **EC2 Dashboard → Instances**
2. Locate your instance (Name: `cloud-resume-frontend`)
3. Wait for **Instance State** to show `running` (green)
4. Wait for **Status Checks** to show `2/2 checks passed`
5. Note the **Public IPv4 Address** (e.g., `54.123.45.67`)

---

### 4.4 Connect to EC2 Instance from Local Machine

#### Step 1: Open Terminal/Command Prompt

**Linux/Mac:**
```bash
# Open terminal
cd ~/.ssh
```

**Windows (PowerShell):**
```powershell
# Open PowerShell as Administrator
cd $env:USERPROFILE\.ssh
```

#### Step 2: Connect via SSH

```bash
# Replace <EC2-PUBLIC-IP> with actual IP from AWS Console
ssh -i cloud-resume-key.pem ec2-user@<EC2-PUBLIC-IP>

# Example:
ssh -i cloud-resume-key.pem ec2-user@54.123.45.67
```

#### Step 3: Accept Host Key

First connection will prompt:
```
The authenticity of host '54.123.45.67 (54.123.45.67)' can't be established.
ECDSA key fingerprint is SHA256:xxxxx...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Type `yes` and press Enter

#### Step 4: Verify Connection

Once connected, you should see:
```bash
[ec2-user@ip-172-31-xx-xx ~]$
```

#### Step 5: Verify System Information

```bash
# Check OS
cat /etc/os-release

# Check available disk space
df -h

# Check memory
free -h

# Check internet connectivity
ping 8.8.8.8
```

---

### 4.5 Troubleshooting Connection Issues

| Issue | Solution |
| ----- | --------- |
| `Permission denied (publickey)` | Verify key permissions: `chmod 400 cloud-resume-key.pem` |
| `Connection refused` | Check Security Group allows SSH (Port 22) from your IP |
| `Connection timed out` | Verify instance is running and has public IP assigned |
| `No such file or directory` | Ensure `.pem` file path is correct |
| `Host key verification failed` | Delete entry from `~/.ssh/known_hosts` and reconnect |

---

### 4.6 Create SSH Config for Easier Access (Optional)

Create `~/.ssh/config` file:

```bash
Host cloud-resume
    HostName <EC2-PUBLIC-IP>
    User ec2-user
    IdentityFile ~/.ssh/cloud-resume-key.pem
    StrictHostKeyChecking accept-new
```

Then connect simply with:
```bash
ssh cloud-resume
```

---

## 5. Deployment Scenarios

| Scenario        | SOP Section                         |
| --------------- | ----------------------------------- |
| New EC2 VM      | **Section 6 – Initial Setup**       |
| Existing EC2 VM | **Section 7 – App Deployment Only** |

---

## 6. Initial Setup – New EC2 VM (Static Website)

### 6.1 Install NGINX

```bash
sudo yum install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

Validate:

```bash
nginx -v
```

---

### 6.2 Create Web Directories

```bash
sudo mkdir -p /var/www/static-website
sudo mkdir -p /var/www/aimine
sudo chown -R nginx:nginx /var/www
```

---

### 6.3 NGINX CONFIG – A (Static Website, Port 8100)

📄 **File:** `/etc/nginx/conf.d/static-website.conf`

> ⚠️ VAPT-approved, **do not modify headers**

```nginx
server {
    listen 8100;
    server_tokens off;

    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' ip:backend_port; frame-ancestors 'none';" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;

    root /var/www/static-website;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~* \.(jpg|jpeg|gif|png|css|js|ico|woff|woff2|ttf|svg)$ {
        expires 30d;
        add_header Cache-Control "public, must-revalidate, proxy-revalidate";
    }

    gzip on;
    gzip_http_version 1.1;
    gzip_disable "MSIE [1-6]\.";
    gzip_min_length 256;
    gzip_vary on;
    gzip_proxied expired no-cache no-store private auth;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss;
    gzip_comp_level 9;
}
```

---

### 6.4 Validate & Restart NGINX

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

### 6.5 Verify Access

```bash
curl http://localhost:8100
```

Browser: `http://<EC2-PUBLIC-IP>:8100`

---

## 7. Application Deployment – Existing EC2 VM (AIMine Frontend)

### 7.1 Build the Application

```bash
npm run build -- --base=/aimine/
```

---

### 7.2 Deploy Build Artifacts

```bash
sudo mkdir -p /var/www/aimine
sudo cp -r dist/* /var/www/aimine/
sudo chown -R nginx:nginx /var/www/aimine
```

---

### 7.3 NGINX CONFIG – B (AIMine, Port 8200)

📄 **File:** `/etc/nginx/conf.d/aimine.conf`

```nginx
server {
    listen 8200;
    server_tokens off;

    add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data:; connect-src 'self' http://20.235.240.118:8100; frame-ancestors 'none';" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;

    root /var/www/aimine;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    error_page 404 /404.html;
    location = /404.html {
        root /usr/share/nginx/html;
    }

    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }

    location /assets/ {
        try_files $uri =404;
    }

    location ~* \.(jpg|jpeg|gif|png|css|js|ico|woff|woff2|ttf|svg)$ {
        expires 30d;
        add_header Cache-Control "public, must-revalidate, proxy-revalidate";
    }

    gzip on;
    gzip_http_version 1.1;
    gzip_disable "MSIE [1-6]\.";
    gzip_min_length 256;
    gzip_vary on;
    gzip_proxied expired no-cache no-store private auth;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss;
    gzip_comp_level 9;
}
```

---

### 7.4 Reload NGINX

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

### 7.5 Verify Access

```bash
curl http://localhost:8200/aimine
```

Browser: `http://<EC2-PUBLIC-IP>:8200/aimine`

---

## 8. Redeployment Procedure (With Backup)

**⚠️ Important:** Always backup existing content before redeploying to ensure you can rollback if needed.

### 8.1 Check if Deployment Directory Exists and Contains Files

```bash
# Check if /var/www/aimine directory exists
ls -la /var/www/aimine/

# If directory doesn't exist, create it
sudo mkdir -p /var/www/aimine

# Check if directory has existing content
if [ -n "$(ls -A /var/www/aimine/)" ]; then
    echo "Directory contains files - proceeding with backup"
else
    echo "Directory is empty - safe to deploy"
fi
```

### 8.2 Backup Existing Deployment (If Content Exists)

```bash
# Create timestamped backup directory
BACKUP_DIR="/var/www/aimine_backup_$(date +%Y%m%d_%H%M%S)"

# Check if directory has content before backing up
if [ -n "$(ls -A /var/www/aimine/)" ]; then
    echo "Creating backup at: $BACKUP_DIR"
    sudo cp -r /var/www/aimine "$BACKUP_DIR"
    sudo chown -R ec2-user:ec2-user "$BACKUP_DIR"
    echo "Backup completed successfully"
    
    # List backup contents to verify
    ls -la "$BACKUP_DIR"
else
    echo "No existing content to backup"
fi
```

### 8.3 Verify Backup (Optional but Recommended)

```bash
# List all backups
ls -la /var/www/ | grep aimine_backup

# Check size of backup
du -sh /var/www/aimine_backup_*

# Verify backup contains files
ls -la /var/www/aimine_backup_*/
```

### 8.4 Build Application Locally

```bash
# On your local machine, build the application
npm run build -- --base=/aimine/

# Verify build artifacts exist
ls -la dist/
```

### 8.5 Deploy New Build Artifacts

```bash
# Clear existing deployment (keeping backup)
sudo rm -rf /var/www/aimine/*

# Copy new build artifacts
sudo cp -r dist/* /var/www/aimine/

# Set correct permissions
sudo chown -R nginx:nginx /var/www/aimine

# Verify deployment
ls -la /var/www/aimine/
```

### 8.6 Reload NGINX and Verify

```bash
# Test NGINX configuration
sudo nginx -t

# Reload NGINX
sudo systemctl reload nginx

# Check NGINX status
sudo systemctl status nginx

# Verify application is accessible
curl http://localhost:8200/aimine

# Check NGINX logs for errors
sudo tail -20 /var/log/nginx/error.log
```

### 8.7 Backup Management Commands

```bash
# List all backups with sizes
du -sh /var/www/aimine_backup_* | sort -h

# Delete old backups (keep last 3)
ls -t /var/www/aimine_backup_* | tail -n +4 | xargs sudo rm -rf

# Download backup to local machine (for safety)
scp -i cloud-resume-key.pem -r ec2-user@<EC2-PUBLIC-IP>:/var/www/aimine_backup_YYYYMMDD_HHMMSS ./local-backup/

# Archive backup for long-term storage
tar -czf aimine_backup_$(date +%Y%m%d).tar.gz /var/www/aimine_backup_*/
```

---

## 9. Rollback Procedure (Restore from Backup)

**Use this if the new deployment has issues and you need to restore the previous version.**

### 9.1 List Available Backups

```bash
# List all available backups
ls -la /var/www/ | grep aimine_backup

# Show backup details with timestamps
ls -lh /var/www/aimine_backup_* | awk '{print $9, $5, $6, $7, $8}'
```

### 9.2 Restore from Latest Backup

```bash
# Find the latest backup
LATEST_BACKUP=$(ls -t /var/www/aimine_backup_* | head -1)

echo "Restoring from: $LATEST_BACKUP"

# Remove current deployment
sudo rm -rf /var/www/aimine/*

# Restore from backup
sudo cp -r "$LATEST_BACKUP"/* /var/www/aimine/

# Set correct permissions
sudo chown -R nginx:nginx /var/www/aimine

# Reload NGINX
sudo nginx -t
sudo systemctl reload nginx

echo "Rollback completed successfully"
```

### 9.3 Restore from Specific Backup

```bash
# If you want to restore from a specific backup (not the latest)
# First, list all backups
ls -la /var/www/aimine_backup_*

# Then restore from specific backup
SPECIFIC_BACKUP="/var/www/aimine_backup_20240115_143022"

sudo rm -rf /var/www/aimine/*
sudo cp -r "$SPECIFIC_BACKUP"/* /var/www/aimine/
sudo chown -R nginx:nginx /var/www/aimine/
sudo systemctl reload nginx
```

### 9.4 Verify Rollback

```bash
# Check if rollback was successful
curl http://localhost:8200/aimine

# Check NGINX logs
sudo tail -20 /var/log/nginx/access.log
sudo tail -20 /var/log/nginx/error.log

# Verify file permissions
ls -la /var/www/aimine/
```

### 9.5 Compare Backups (Optional)

```bash
# Compare current deployment with a backup
diff -r /var/www/aimine /var/www/aimine_backup_20240115_143022

# Check file count in each backup
find /var/www/aimine -type f | wc -l
find /var/www/aimine_backup_* -type f | wc -l
```

---

## 10. Security & Compliance Notes

* VAPT-approved headers are **mandatory**
* Do not remove or modify headers without **security approval**
* CSP changes require **re-VAPT**
* NGINX upgrades must be **tested in staging first**

---

## 11. Cleanup & Instance Termination (Learning Perspective)

**⚠️ Important:** Since this is a learning exercise, always terminate resources to avoid unnecessary AWS charges.

### 11.1 Disconnect from EC2 Instance

```bash
# Exit SSH session
exit

# Verify you're back on local machine
whoami
```

---

### 11.2 Stop EC2 Instance (Temporary Pause)

If you want to **pause** the instance and resume later:

1. Go to **EC2 Dashboard → Instances**
2. Select your instance (`cloud-resume-frontend`)
3. Click **Instance State → Stop**
4. Wait for state to show `stopped`

**Cost Impact:** Stopped instances still incur storage charges but not compute charges

**Resume Later:**
```
Instance State → Start
```

---

### 11.3 Terminate EC2 Instance (Permanent Deletion)

**⚠️ Warning:** Termination is permanent and cannot be undone

#### Step 1: Backup Important Data (if needed)

```bash
# Before terminating, download any important files from EC2
scp -i cloud-resume-key.pem -r ec2-user@<EC2-PUBLIC-IP>:/var/www/aimine ./backup-aimine
```

#### Step 2: Terminate Instance

1. Go to **EC2 Dashboard → Instances**
2. Select your instance (`cloud-resume-frontend`)
3. Click **Instance State → Terminate**
4. Confirm termination
5. Wait for state to show `terminated`

#### Step 3: Verify Termination

```bash
# Try to connect (should fail)
ssh -i cloud-resume-key.pem ec2-user@<EC2-PUBLIC-IP>
# Expected: Connection refused or timeout
```

---

### 11.4 Delete Security Group (Optional)

Only delete if you won't use it again:

1. Go to **EC2 Dashboard → Security Groups**
2. Select `frontend-sg`
3. Click **Actions → Delete Security Group**
4. Confirm deletion

**Note:** Cannot delete if associated with running/stopped instances

---

### 11.5 Delete Key Pair (Optional)

Only delete if you won't use it again:

1. Go to **EC2 Dashboard → Key Pairs**
2. Select `cloud-resume-key`
3. Click **Delete**
4. Confirm deletion

**Local Cleanup:**
```bash
# Remove local copy of key
rm ~/.ssh/cloud-resume-key.pem

# Remove SSH config entry (if created)
nano ~/.ssh/config
# Delete the cloud-resume section
```

---

### 11.6 Verify All Resources Deleted

```bash
# Check AWS Console for:
# 1. No running/stopped instances
# 2. No security groups (except default)
# 3. No key pairs (except others you use)
```

---

### 11.7 Cost Summary

| Resource | Free Tier | Paid Tier | Notes |
| -------- | --------- | --------- | ----- |
| t2.micro EC2 | 750 hrs/month | $0.0116/hr | Free for 12 months |
| t2.medium EC2 | Not included | $0.0464/hr | Recommended for better performance |
| EBS Storage (20GB) | 30GB/month | $0.10/GB/month | $2/month for 20GB |
| Data Transfer | 1GB/month | $0.09/GB | Minimal for learning |
| **Total (t2.micro)** | **Free** | ~$2/month | Within free tier |
| **Total (t2.medium)** | **Not eligible** | ~$35-40/month | Terminate after learning |

---

### 11.8 Cleanup Checklist

- [ ] Disconnected from EC2 instance (`exit` command)
- [ ] Backed up important data (if needed)
- [ ] Terminated EC2 instance
- [ ] Verified instance shows `terminated` state
- [ ] Deleted Security Group `frontend-sg`
- [ ] Deleted Key Pair `cloud-resume-key` from AWS
- [ ] Removed local `.pem` file (`rm ~/.ssh/cloud-resume-key.pem`)
- [ ] Verified AWS Console shows no resources
- [ ] Checked AWS Billing Dashboard for no pending charges

---

## 12. Quick Reference Commands

### Local Machine Commands

```bash
# Generate new key pair (if needed)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/cloud-resume-key.pem -N ""

# Set key permissions
chmod 400 ~/.ssh/cloud-resume-key.pem

# Connect to EC2
ssh -i ~/.ssh/cloud-resume-key.pem ec2-user@<EC2-PUBLIC-IP>

# Copy files from EC2 to local
scp -i ~/.ssh/cloud-resume-key.pem ec2-user@<EC2-PUBLIC-IP>:/path/to/file ./local-path

# Copy files from local to EC2
scp -i ~/.ssh/cloud-resume-key.pem ./local-file ec2-user@<EC2-PUBLIC-IP>:/path/to/destination
```

### EC2 Instance Commands

```bash
# System information
uname -a
cat /etc/os-release

# Disk space
df -h

# Memory usage
free -h

# Network connectivity
ping 8.8.8.8
curl https://checkip.amazonaws.com

# NGINX status
sudo systemctl status nginx
sudo nginx -t

# View logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

---

## 13. Learning Outcomes

After completing this SOP, you will have learned:

✅ How to create AWS Key Pairs for secure SSH access  
✅ How to configure Security Groups with proper firewall rules  
✅ How to launch and configure EC2 instances  
✅ How to connect to EC2 from local machine using SSH  
✅ How to deploy frontend applications on NGINX  
✅ How to manage and terminate AWS resources  
✅ AWS cost optimization and cleanup best practices  

---

✅ **End of SOP – Complete AWS EC2 + Security Groups + NGINX + Frontend Deployment + Cleanup** ✅
