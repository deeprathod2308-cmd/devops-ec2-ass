# AWS DevOps Engineer Intern Assignment

## Objective
Deploy a simple website on an AWS EC2 instance.

## Steps Followed

### 1. EC2 Instance Setup
- Launched Ubuntu 26.04 LTS instance (t2.micro, free tier)
- Created security group allowing SSH (port 22) and HTTP (port 80)
- Connected using SSH with a downloaded key pair

### 2. Nginx Installation
cp /var/www/html/index.html ~/index.html### 3. Website Deployment
- Replaced default Nginx page at /var/www/html/index.html
- Custom HTML page includes Name, College, Branch, Email, and Date

### 4. Verification
- Accessed website via EC2 Public IP in browser
- Confirmed Nginx running and website live

## Public IP
3.14.86.180

## Author
Dip Rathod - Silver Oak College - B.Sc. CS-IT
