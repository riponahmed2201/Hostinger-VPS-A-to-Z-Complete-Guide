# 🚀 Hostinger VPS — A to Z Complete Guide
### NestJS | Laravel | ReactJS Deployment সহ

---

## 📌 সূচিপত্র

1. [Hostinger VPS কী এবং কোন Plan নেবে?](#1-hostinger-vps-কী)
2. [VPS কিনে প্রথমে যা করবে](#2-vps-কিনে-প্রথমে-যা-করবে)
3. [SSH দিয়ে VPS-এ Connect করা](#3-ssh-দিয়ে-vps-এ-connect)
4. [Server Initial Setup (Security & Updates)](#4-server-initial-setup)
5. [Nginx Install ও Configuration](#5-nginx-install)
6. [Node.js ও PM2 Setup](#6-nodejs-ও-pm2-setup)
7. [PHP ও Composer Setup (Laravel-এর জন্য)](#7-php-ও-composer-setup)
8. [MySQL / MariaDB Setup](#8-mysql--mariadb-setup)
9. [SSL Certificate (Let's Encrypt / HTTPS)](#9-ssl-certificate)
10. [NestJS App Deploy](#10-nestjs-app-deploy)
11. [Laravel App Deploy](#11-laravel-app-deploy)
12. [ReactJS App Deploy](#12-reactjs-app-deploy)
13. [Domain Connect করা](#13-domain-connect-করা)
14. [Firewall Setup (UFW)](#14-firewall-setup)
15. [Git দিয়ে Auto Deploy (Optional)](#15-git-দিয়ে-auto-deploy)
16. [Common Problems & Solutions](#16-common-problems)

---

## 1. Hostinger VPS কী?

Hostinger VPS (Virtual Private Server) মানে তুমি একটা dedicated virtual machine পাচ্ছ যেখানে তোমার নিজস্ব RAM, CPU, Storage আছে। Shared hosting-এর মতো অন্যদের সাথে ভাগ করতে হয় না।

### 🎯 কোন Plan নেবে?

| Plan | RAM | CPU | Storage | ব্যবহার |
|------|-----|-----|---------|---------|
| KVM 1 | 4GB | 2 Core | 50GB NVMe | ছোট প্রজেক্ট, Testing |
| KVM 2 | 8GB | 4 Core | 100GB NVMe | Medium App |
| KVM 4 | 16GB | 6 Core | 200GB NVMe | Production App |

**Recommendation:** শুরুতে KVM 2 নাও। NestJS + Laravel + React তিনটা একসাথে run করতে 8GB RAM দরকার হবে।

**OS:** Ubuntu 22.04 LTS সিলেক্ট করো (সবচেয়ে stable এবং support বেশি)

---

## 2. VPS কিনে প্রথমে যা করবে

Hostinger dashboard-এ গেলে তুমি পাবে:
- **IP Address** (যেমন: `123.456.789.0`)
- **Root Password** অথবা SSH Key option
- **hPanel** — Hostinger-এর নিজস্ব control panel

### hPanel থেকে যা করবে:
1. **VPS → Manage** এ যাও
2. **OS Reinstall** করে Ubuntu 22.04 LTS select করো
3. **SSH Keys** section থেকে তোমার public key add করো (optional কিন্তু recommended)
4. Root password note করে রাখো

---

## 3. SSH দিয়ে VPS-এ Connect

### Windows (PowerShell / CMD):
```bash
ssh root@YOUR_SERVER_IP
```

### Mac/Linux (Terminal):
```bash
ssh root@YOUR_SERVER_IP
```

প্রথমবার connect করলে "Are you sure you want to continue?" আসবে — `yes` লিখে Enter দাও।

Password দিলে কিছু দেখাবে না, এটা normal — blindly type করে Enter দাও।

---

## 4. Server Initial Setup

### ✅ Step 1: System Update করো
```bash
apt update && apt upgrade -y
```

### ✅ Step 2: নতুন User তৈরি করো (root দিয়ে কাজ করা ভালো না)
```bash
adduser deploy
usermod -aG sudo deploy
```

### ✅ Step 3: SSH Key-based Login Setup (Password-less, Secure)
```bash
# Local machine থেকে (তোমার PC-তে):
ssh-keygen -t ed25519 -C "your_email@example.com"
ssh-copy-id deploy@YOUR_SERVER_IP
```

### ✅ Step 4: Root Login Disable করো (Security)
```bash
nano /etc/ssh/sshd_config
```
এই line গুলো পরিবর্তন করো:
```
PermitRootLogin no
PasswordAuthentication no
```
তারপর:
```bash
systemctl restart sshd
```

এখন থেকে `deploy` user দিয়ে login করবে:
```bash
ssh deploy@YOUR_SERVER_IP
```

---

## 5. Nginx Install

Nginx হলো web server যেটা আমাদের apps-এর সামনে থাকবে (reverse proxy হিসেবে)।

```bash
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

Browser-এ `http://YOUR_SERVER_IP` দিলে Nginx welcome page দেখাবে।

### Nginx Directory Structure:
```
/etc/nginx/
├── nginx.conf          # Main config
├── sites-available/    # Available site configs
└── sites-enabled/      # Active site configs (symlinks)
```

---

## 6. Node.js ও PM2 Setup

### Node.js Install (NVM দিয়ে — best practice):
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 20
nvm use 20
node --version  # v20.x.x দেখাবে
npm --version
```

### PM2 Install (Process Manager — app alive রাখে):
```bash
npm install -g pm2
pm2 startup  # System restart-এ auto start করার জন্য
# উপরের command একটা command দেবে, সেটা copy করে run করো
```

---

## 7. PHP ও Composer Setup

### PHP 8.2 Install:
```bash
sudo apt install software-properties-common -y
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
sudo apt install php8.2 php8.2-fpm php8.2-mysql php8.2-xml php8.2-mbstring php8.2-curl php8.2-zip php8.2-bcmath php8.2-tokenizer -y
```

### PHP Version Check:
```bash
php --version
```

### Composer Install:
```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
composer --version
```

---

## 8. MySQL / MariaDB Setup

```bash
sudo apt install mysql-server -y
sudo systemctl start mysql
sudo systemctl enable mysql
sudo mysql_secure_installation
```

`mysql_secure_installation` চলাকালে:
- Root password set করো
- Anonymous users remove: **Y**
- Disallow root login remotely: **Y**
- Remove test database: **Y**
- Reload privilege tables: **Y**

### Database ও User তৈরি:
```bash
sudo mysql -u root -p
```

MySQL prompt-এ:
```sql
CREATE DATABASE myapp_db;
CREATE USER 'myapp_user'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON myapp_db.* TO 'myapp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## 9. SSL Certificate

### Certbot Install (Let's Encrypt — Free SSL):
```bash
sudo apt install certbot python3-certbot-nginx -y
```

### SSL Certificate নাও:
```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

Email দিতে বলবে, দাও। Terms agree করো।

### Auto Renewal Check:
```bash
sudo certbot renew --dry-run
```

---

## 10. NestJS App Deploy

### Step 1: Code Server-এ নিয়ে আসো
```bash
cd /var/www
sudo mkdir nestjs-app
sudo chown deploy:deploy nestjs-app
cd nestjs-app

# Option A: Git clone
git clone https://github.com/your-username/your-nestjs-app.git .

# Option B: Local থেকে upload (PC-তে run করো)
# scp -r ./your-app deploy@YOUR_IP:/var/www/nestjs-app
```

### Step 2: Dependencies Install ও Build
```bash
cd /var/www/nestjs-app
npm install
npm run build
```

### Step 3: Environment Variables
```bash
cp .env.example .env
nano .env
```
```env
DATABASE_HOST=localhost
DATABASE_PORT=3306
DATABASE_USER=myapp_user
DATABASE_PASSWORD=StrongPassword123!
DATABASE_NAME=myapp_db
PORT=3000
NODE_ENV=production
JWT_SECRET=your_super_secret_key_here
```

### Step 4: PM2 দিয়ে Start করো
```bash
pm2 start dist/main.js --name "nestjs-app"
pm2 save
pm2 list  # Running দেখাবে
```

### Step 5: Nginx Configuration
```bash
sudo nano /etc/nginx/sites-available/nestjs-app
```

```nginx
server {
    listen 80;
    server_name api.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/nestjs-app /etc/nginx/sites-enabled/
sudo nginx -t  # Config test
sudo systemctl reload nginx
```

### Step 6: SSL দাও
```bash
sudo certbot --nginx -d api.yourdomain.com
```

**✅ NestJS app এখন `https://api.yourdomain.com` এ accessible!**

### Update করতে হলে:
```bash
cd /var/www/nestjs-app
git pull
npm install
npm run build
pm2 restart nestjs-app
```

---

## 11. Laravel App Deploy

### Step 1: Code নিয়ে আসো
```bash
cd /var/www
sudo mkdir laravel-app
sudo chown deploy:deploy laravel-app
cd laravel-app
git clone https://github.com/your-username/your-laravel-app.git .
```

### Step 2: Composer Dependencies
```bash
composer install --optimize-autoloader --no-dev
```

### Step 3: Environment Setup
```bash
cp .env.example .env
nano .env
```
```env
APP_NAME=MyApp
APP_ENV=production
APP_KEY=   # নিচের command দিলে auto fill হবে
APP_DEBUG=false
APP_URL=https://yourdomain.com

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=myapp_db
DB_USERNAME=myapp_user
DB_PASSWORD=StrongPassword123!
```

```bash
php artisan key:generate
```

### Step 4: Permissions Set করো
```bash
sudo chown -R www-data:www-data /var/www/laravel-app
sudo chmod -R 755 /var/www/laravel-app
sudo chmod -R 775 /var/www/laravel-app/storage
sudo chmod -R 775 /var/www/laravel-app/bootstrap/cache
```

### Step 5: Database Migrate করো
```bash
php artisan migrate --force
php artisan db:seed --force  # যদি seeder থাকে
```

### Step 6: Cache Optimize করো
```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### Step 7: Nginx Configuration
```bash
sudo nano /etc/nginx/sites-available/laravel-app
```

```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;
    root /var/www/laravel-app/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/laravel-app /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Step 8: SSL দাও
```bash
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

**✅ Laravel app এখন `https://yourdomain.com` এ accessible!**

### Update করতে হলে:
```bash
cd /var/www/laravel-app
git pull
composer install --optimize-autoloader --no-dev
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## 12. ReactJS App Deploy

React একটি Static app তৈরি করে (`npm run build`), তাই Nginx দিয়ে serve করলেই হয়।

### Step 1: Build করো (Local PC-তে অথবা Server-এ)

**Option A — Server-এ Build করো:**
```bash
cd /var/www
sudo mkdir react-app
sudo chown deploy:deploy react-app
cd react-app
git clone https://github.com/your-username/your-react-app.git .
npm install
npm run build
```

**Option B — Local PC-তে Build করে Upload করো:**
```bash
# Local PC-তে:
npm run build
scp -r ./build deploy@YOUR_IP:/var/www/react-app/
```

### Step 2: Nginx Configuration
```bash
sudo nano /etc/nginx/sites-available/react-app
```

```nginx
server {
    listen 80;
    server_name app.yourdomain.com;
    root /var/www/react-app/build;  # Vite হলে: dist

    index index.html;

    # React Router support (SPA routing)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Static assets cache
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;
}
```

```bash
sudo ln -s /etc/nginx/sites-available/react-app /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Step 3: SSL দাও
```bash
sudo certbot --nginx -d app.yourdomain.com
```

**✅ React app এখন `https://app.yourdomain.com` এ accessible!**

### Environment Variables (React/Vite):
```bash
# .env.production file-এ
REACT_APP_API_URL=https://api.yourdomain.com  # Create React App
VITE_API_URL=https://api.yourdomain.com       # Vite
```

### Update করতে হলে:
```bash
cd /var/www/react-app
git pull
npm install
npm run build
# Nginx automatically serve করবে নতুন build
```

---

## 13. Domain Connect করা

Hostinger-এ domain কিনলে অথবা অন্য জায়গায় domain থাকলে:

### DNS Records যা set করবে:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | @ | YOUR_SERVER_IP | Auto |
| A | www | YOUR_SERVER_IP | Auto |
| A | api | YOUR_SERVER_IP | Auto |
| A | app | YOUR_SERVER_IP | Auto |

Hostinger DNS-এ যাও: **Domains → DNS Zone Editor**

DNS propagation 15 মিনিট থেকে 48 ঘণ্টা লাগতে পারে। Check করো: `nslookup yourdomain.com`

---

## 14. Firewall Setup (UFW)

```bash
sudo apt install ufw -y

# Default rules
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH (Important! না হলে lockout হবে)
sudo ufw allow ssh
# অথবা specific port:
sudo ufw allow 22/tcp

# Allow HTTP ও HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Enable Firewall
sudo ufw enable

# Status check
sudo ufw status verbose
```

**⚠️ সাবধান:** UFW enable করার আগে SSH allow করো, নাহলে server-এ আর connect করতে পারবে না!

---

## 15. Git দিয়ে Auto Deploy (Optional)

### GitHub Webhook বা Simple Pull Script:

```bash
# /var/www/deploy.sh
#!/bin/bash

echo "Deploying NestJS..."
cd /var/www/nestjs-app
git pull origin main
npm install
npm run build
pm2 restart nestjs-app

echo "Deploying Laravel..."
cd /var/www/laravel-app
git pull origin main
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache

echo "Deploying React..."
cd /var/www/react-app
git pull origin main
npm install
npm run build

echo "✅ All deployments done!"
```

```bash
chmod +x /var/www/deploy.sh
```

GitHub Actions ব্যবহার করলে `.github/workflows/deploy.yml` file-এ SSH দিয়ে এই script run করাতে পারো।

---

## 16. Common Problems & Solutions

### ❌ 502 Bad Gateway
```bash
# NestJS/Node app চলছে কিনা check করো
pm2 list
pm2 logs nestjs-app

# PHP-FPM চলছে কিনা
sudo systemctl status php8.2-fpm
sudo systemctl restart php8.2-fpm
```

### ❌ Permission Denied (Laravel)
```bash
sudo chown -R www-data:www-data /var/www/laravel-app/storage
sudo chmod -R 775 /var/www/laravel-app/storage
```

### ❌ MySQL Connection Refused
```bash
sudo systemctl status mysql
sudo systemctl restart mysql
# Credentials check
mysql -u myapp_user -p myapp_db
```

### ❌ Nginx Config Error
```bash
sudo nginx -t  # Error দেখাবে
sudo journalctl -xe  # Detailed logs
```

### ❌ SSL Certificate Error
```bash
sudo certbot renew
sudo systemctl reload nginx
```

### ❌ React App-এ Refresh করলে 404
Nginx config-এ এই line আছে কিনা check করো:
```nginx
try_files $uri $uri/ /index.html;
```

### 📊 Useful Monitoring Commands:
```bash
# Server resource check
htop
free -h          # RAM usage
df -h            # Disk usage

# Nginx logs
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log

# PM2 logs
pm2 logs
pm2 monit        # Real-time monitoring

# Laravel logs
tail -f /var/www/laravel-app/storage/logs/laravel.log
```

---

## 🏗️ Final Architecture Overview

```
Internet
    │
    ▼
Nginx (Port 80/443) ← SSL Termination
    │
    ├── yourdomain.com      → /var/www/laravel-app (PHP-FPM)
    ├── api.yourdomain.com  → localhost:3000 (NestJS via PM2)
    └── app.yourdomain.com  → /var/www/react-app/build (Static)
                                        │
                                        ▼
                                   MySQL Database
```

---

## 💡 Quick Tips

- সবসময় `sudo nginx -t` দিয়ে config test করে তারপর reload করো
- `.env` file কখনো Git-এ push করবে না
- Database এর জন্য regular backup নাও: `mysqldump -u root -p myapp_db > backup.sql`
- Server monitoring-এর জন্য **Netdata** install করতে পারো (free, beautiful dashboard)
- Production-এ `APP_DEBUG=false` এবং `NODE_ENV=production` রাখো

---

*Guide তৈরি: February 2025 | Ubuntu 22.04 LTS | Nginx | PHP 8.2 | Node 20 | MySQL 8*
