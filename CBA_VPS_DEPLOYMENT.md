# 🚀 Chris Barker Academy - Hostinger VPS Deployment Guide

This guide will walk you through deploying the Chris Barker Academy application (Vue.js + Vite Single Page Application) on a Hostinger VPS. Since this is a standalone frontend application without a separate backend, we will use Nginx to serve the compiled static files.

---

## 📋 Prerequisites

- Hostinger VPS with Ubuntu 22.04
- SSH access to your VPS
- Your VPS IP address
- Domain name (optional, but highly recommended)

---

## 🎯 Architecture Overview

```text
┌─────────────────────────────────────────┐
│         Hostinger VPS Server            │
│                                         │
│  ┌────────────────────────────────┐    │
│  │  Nginx (Web Server)            │    │
│  │  Port 80 / 443                 │    │
│  └──────────┬─────────────────────┘    │
│             │                           │
│  ┌──────────▼──────────┐              │
│  │  Vue.js SPA         │              │
│  │  (Static Files)     │              │
│  └─────────────────────┘              │
└─────────────────────────────────────────┘
```

---

## 📦 Step 1: Connect to Your VPS

```bash
# Connect via SSH
ssh root@your_vps_ip

# Or if you have a specific username configured
ssh username@your_vps_ip
```

---

## 🔧 Step 2: Initial Server Setup

### 2.1 Update System Packages

```bash
sudo apt update && sudo apt upgrade -y
```

### 2.2 Install Required Tools

```bash
# Install Git
sudo apt install git -y

# Install Nginx
sudo apt install nginx -y

# Install Node.js and npm (Required for building the Vue app)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### 2.3 Configure Firewall

```bash
# Allow SSH, HTTP, and HTTPS traffic
sudo ufw allow 22
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

---

## 📥 Step 3: Deploy Your Application

### 3.1 Create Application Directory

```bash
# Create directory for your app (we'll use /var/www/cba)
sudo mkdir -p /var/www/cba
```

### 3.2 Clone Your Repository

```bash
# Navigate to the web directory
cd /var/www

# Clone the repository 
# NOTE: Replace the URL with your actual repository URL
sudo git clone https://github.com/MG4ACA/chris-barker-spa.git cba

# Change ownership to your current user so you can install packages and build
sudo chown -R $USER:$USER /var/www/cba
cd /var/www/cba
```

### 3.3 Install Dependencies and Build

```bash
# Install NPM dependencies
npm install

# Build the project for production (Generates the 'dist' folder)
npm run build
```

### 3.4 Set Correct Permissions for Nginx

```bash
# Set Nginx ownership for the 'dist' directory so it can serve the files
sudo chown -R www-data:www-data /var/www/cba/dist
sudo chmod -R 755 /var/www/cba/dist
```

---

## 🌐 Step 4: Configure Nginx

### 4.1 Create Nginx Configuration

```bash
sudo nano /etc/nginx/sites-available/cba
```

Add this configuration (using your domain `chris-baker-academy.lumicore-labs.com`):

```nginx
server {
    listen 80;
    server_name chris-baker-academy.lumicore-labs.com www.chris-baker-academy.lumicore-labs.com; # Or use your VPS IP address

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Frontend - Serve Vue.js app
    location / {
        root /var/www/cba/dist;
        index index.html;
        
        # Extremely important for Vue Router / SPA (Redirects all routes to index.html)
        try_files $uri $uri/ /index.html;

        # Cache static assets for performance
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }

    # Logs
    access_log /var/log/nginx/cba-access.log;
    error_log /var/log/nginx/cba-error.log;
}
```

### 4.2 Enable Site

```bash
# Create symbolic link to enable the site
sudo ln -s /etc/nginx/sites-available/cba /etc/nginx/sites-enabled/

# Remove default Nginx site (optional but recommended to prevent conflicts)
sudo rm /etc/nginx/sites-enabled/default

# Test Nginx configuration to ensure there are no syntax errors
sudo nginx -t

# Restart Nginx to apply changes
sudo systemctl restart nginx

# Enable Nginx to start automatically on system boot
sudo systemctl enable nginx
```

---

## 🔒 Step 5: Set Up SSL (Optional but Highly Recommended)

### 5.1 Install Certbot

```bash
sudo apt install certbot python3-certbot-nginx -y
```

### 5.2 Obtain SSL Certificate

**Note:** You must have a domain name pointed to your VPS IP address via a DNS A Record for this step to work.

```bash
# Replace with your actual domain
sudo certbot --nginx -d chris-baker-academy.lumicore-labs.com -d www.chris-baker-academy.lumicore-labs.com
```

Certbot will automatically configure Nginx to use SSL (HTTPS) and set up an automatic certificate renewal cron job.

### 5.3 Test Auto-Renewal

```bash
sudo certbot renew --dry-run
```

---

## ✅ Step 6: Verify Deployment

Open your web browser and visit:

- `http://your_vps_ip` (or `https://chris-baker-academy.lumicore-labs.com` if you set up SSL)

You should now see the Chris Barker Academy cinematic website live!

---

## 🔄 Step 7: Deployment Script (For Easy Updates in the Future)

Create a deployment script so you can easily pull updates and rebuild the site without running all the commands manually every time you change the code.

```bash
nano /var/www/cba/deploy.sh
```

Add the following content to the script:

```bash
#!/bin/bash

echo "🚀 Starting Chris Barker Academy deployment..."

# Navigate to project directory
cd /var/www/cba

# Pull latest changes from git
echo "📥 Pulling latest changes from Git..."
git pull origin main # Change 'main' to your specific branch if needed

# Install newly added dependencies and build the app
echo "📦 Installing dependencies & building..."
npm install
npm run build

# Fix permissions for Nginx
echo "🔒 Fixing permissions..."
sudo chown -R www-data:www-data /var/www/cba/dist

# Reload Nginx
echo "🌐 Reloading Nginx..."
sudo systemctl reload nginx

echo "✅ Deployment complete!"
```

Make the script executable:

```bash
chmod +x /var/www/cba/deploy.sh
```

Now, whenever you want to update the live site to the latest code, simply run:

```bash
cd /var/www/cba
./deploy.sh
```
