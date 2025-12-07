# Docker Moodle SLMS5 Stack

A production-ready Docker Compose stack for running Moodle (SLMS5) with MySQL, monitoring, and logging capabilities.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Monitoring](#monitoring)
- [Backup & Restore](#backup--restore)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## 🎯 Overview

This Docker stack provides a complete Moodle learning management system setup with:

- **Moodle Application**: PHP 8.2 with Apache
- **MySQL Database**: MySQL 8.4 for data storage
- **Monitoring Stack**: cAdvisor, Node Exporter, and Grafana Agent for metrics and logs
- **SSL Support**: HTTPS configuration ready
- **Production Ready**: Optimized PHP settings, health checks, and persistent volumes

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Network                        │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   Moodle     │  │    MySQL     │  │   cAdvisor   │ │
│  │  (PHP 8.2)   │◄─┤   (8.4)      │  │  (Metrics)   │ │
│  │  Port: 8081  │  │  Port: 3306  │  │  Port: 8082  │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                          │
│  ┌──────────────┐  ┌─────────────────────────────────┐ │
│  │   Node       │  │      Grafana Agent              │ │
│  │  Exporter    │  │   (Metrics & Logs Collector)    │ │
│  │ Port: 9100   │  │      Port: 12345                │ │
│  └──────────────┘  └─────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

## 📦 Prerequisites

Before you begin, ensure you have:

- **Docker**: Version 20.10 or higher
- **Docker Compose**: Version 2.0 or higher
- **Git**: For cloning Moodle source code
- **Disk Space**: Minimum 5GB free space
- **Memory**: Minimum 4GB RAM recommended

### Installing Docker (Ubuntu/Debian)

If Docker is not installed, run:

```bash
# Update package index
sudo apt update

# Install prerequisites
sudo apt install ca-certificates curl gnupg lsb-release -y

# Create directory for Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings

# Add Docker's official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package index again
sudo apt update

# Install Docker Engine, CLI, Containerd, Buildx, and Compose Plugin
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

# Verify installation
docker --version
docker compose version

# Add your user to docker group (to run without sudo)
sudo usermod -aG docker $USER
newgrp docker  # Or logout and login again
```

## 🚀 Quick Start

```bash
# 1. Clone this repository
git clone <your-repo-url> docker-slms5
cd docker-slms5/moodle-manual-setup

# 2. Clone Moodle source code
git clone https://github.com/succeedtech/slms5.git moodle-source
# OR use official Moodle:
# git clone --branch MOODLE_403_STABLE https://github.com/moodle/moodle.git moodle-source

# 3. Set proper permissions
sudo chown -R 33:33 moodle-source
sudo chmod -R 755 moodle-source
sudo mkdir -p moodledata
sudo chown -R 33:33 moodledata
sudo chmod -R 755 moodledata

# 4. Build and start containers
docker compose up -d --build

# 5. Wait for MySQL to be healthy, then install Moodle
docker exec -it moodle-app php admin/cli/install.php \
  --wwwroot=http://localhost:8081 \
  --dataroot=/var/www/moodledata \
  --dbtype=mysqli \
  --dbhost=mysql \
  --dbname=slms5_test \
  --dbuser=bn_moodle \
  --dbpass=secure_password_change_me \
  --fullname="SLMS5" \
  --shortname="slms5" \
  --adminuser=admin \
  --adminpass=StrongPassword123! \
  --adminemail=admin@example.com \
  --non-interactive \
  --agree-license

# 6. Access Moodle
# Open browser: http://localhost:8081
```

## 📖 Installation

### Step 1: Clone Repository

```bash
git clone <your-repo-url> docker-slms5
cd docker-slms5/moodle-manual-setup
```

### Step 2: Clone Moodle Source Code

You need to clone the Moodle source code separately (it's excluded from this repo via .gitignore):

```bash
# Option A: Your custom Moodle repository
git clone https://github.com/succeedtech/slms5.git moodle-source

# Option B: Official Moodle
git clone --branch MOODLE_403_STABLE https://github.com/moodle/moodle.git moodle-source
```

### Step 3: Set File Permissions

Moodle requires specific permissions:

```bash
# Set ownership to www-data (UID:GID 33:33)
sudo chown -R 33:33 moodle-source
sudo chown -R 33:33 moodledata

# Set permissions
sudo chmod -R 755 moodle-source
sudo chmod -R 755 moodledata
```

### Step 4: Create Database (Optional)

If using a custom database name, create it first:

```bash
# Wait for MySQL to be ready
docker compose up -d mysql
sleep 10

# Create database
docker exec -it moodle-mysql mysql -u root -psecure_password_change_me -e "CREATE DATABASE IF NOT EXISTS slms5_test;"
```

### Step 5: Build and Start Containers

```bash
# Build images and start all services
docker compose up -d --build

# Check container status
docker compose ps

# View logs
docker compose logs -f
```

### Step 6: Install Moodle

#### Option A: CLI Installation (Recommended)

```bash
docker exec -it moodle-app php admin/cli/install.php \
  --wwwroot=http://localhost:8081 \
  --dataroot=/var/www/moodledata \
  --dbtype=mysqli \
  --dbhost=mysql \
  --dbname=slms5_test \
  --dbuser=bn_moodle \
  --dbpass=secure_password_change_me \
  --fullname="SLMS5" \
  --shortname="slms5" \
  --adminuser=admin \
  --adminpass=StrongPassword123! \
  --adminemail=admin@example.com \
  --non-interactive \
  --agree-license
```

#### Option B: Web Installation

1. Open browser: `http://localhost:8081`
2. Follow the installation wizard
3. Database settings:
   - **Database type**: MySQL
   - **Database host**: `mysql`
   - **Database name**: `slms5_test`
   - **Database user**: `bn_moodle`
   - **Database password**: `secure_password_change_me`
   - **Port**: `3306`

## ⚙️ Configuration

### Environment Variables

Edit `docker-compose.yml` to customize:

```yaml
environment:
  MYSQL_ROOT_PASSWORD: secure_password_change_me  # Change this!
  MYSQL_DATABASE: slms5_test
  MYSQL_USER: bn_moodle
  MYSQL_PASSWORD: secure_password_change_me  # Change this!
  MOODLE_DATABASE_HOST: mysql
  MOODLE_DATABASE_NAME: slms5_test
  MOODLE_DATABASE_USER: bn_moodle
  MOODLE_DATABASE_PASSWORD: secure_password_change_me  # Change this!
```

### PHP Configuration

Edit `php-moodle.ini` to adjust PHP settings:

```ini
max_input_vars = 5000
max_execution_time = 300
memory_limit = 256M
post_max_size = 100M
upload_max_filesize = 100M
```

### Apache Configuration

- **HTTP Config**: `apache-config.conf`
- **SSL Config**: `apache-ssl-config.conf`

### Ports

Default ports (change in `docker-compose.yml` if needed):

- **Moodle**: `8081:80`
- **cAdvisor**: `8082:8080`
- **Node Exporter**: `9100:9100`
- **Grafana Agent**: `12345:12345`
- **MySQL**: `3306` (internal only)

## 💻 Usage

### Start Services

```bash
docker compose up -d
```

### Stop Services

```bash
docker compose stop
```

### Stop and Remove Containers

```bash
docker compose down
```

### View Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f moodle
docker compose logs -f mysql
```

### Access Container Shell

```bash
# Moodle container
docker exec -it moodle-app bash

# MySQL container
docker exec -it moodle-mysql bash
```

### Run Moodle CLI Commands

```bash
# Run cron
docker exec moodle-app php admin/cli/cron.php

# Purge caches
docker exec moodle-app php admin/cli/purge_caches.php

# Upgrade Moodle
docker exec moodle-app php admin/cli/upgrade.php --non-interactive
```

## 📊 Monitoring

This stack includes monitoring tools:

### cAdvisor (Container Metrics)

- **URL**: `http://localhost:8082`
- **Purpose**: Container resource usage (CPU, memory, network, filesystem)

### Node Exporter (System Metrics)

- **URL**: `http://localhost:9100/metrics`
- **Purpose**: Host system metrics (CPU, memory, disk, network)

### Grafana Agent

- **Port**: `12345`
- **Purpose**: Collects metrics and logs from all services
- **Config**: `grafana-agent-config.yml` (not included in repo - contains API tokens)
- **Setup**: Copy `grafana-agent-config.yml.example` to `grafana-agent-config.yml` and add your Grafana Cloud credentials

### View Metrics

```bash
# cAdvisor metrics
curl http://localhost:8082/metrics

# Node Exporter metrics
curl http://localhost:9100/metrics

# Grafana Agent status
curl http://localhost:12345/-/healthy
```

## 💾 Backup & Restore

### Database Backup

```bash
# Create backup directory
mkdir -p backups

# Backup database
docker exec moodle-mysql mysqldump \
  -u root \
  -psecure_password_change_me \
  --single-transaction \
  --routines \
  --triggers \
  slms5_test > backups/moodle_db_$(date +%Y%m%d_%H%M%S).sql

# Compress backup
gzip backups/moodle_db_*.sql
```

### Files Backup

```bash
# Backup Moodle files
tar -czf backups/moodle_files_$(date +%Y%m%d_%H%M%S).tar.gz \
  --exclude='moodle-source/.git' \
  moodle-source/ \
  moodledata/
```

### Restore Database

```bash
# Restore from backup
gunzip -c backups/moodle_db_YYYYMMDD_HHMMSS.sql.gz | \
  docker exec -i moodle-mysql mysql \
  -u root \
  -psecure_password_change_me \
  slms5_test
```

## 🔧 Troubleshooting

### Containers Not Starting

```bash
# Check container status
docker compose ps

# View logs
docker compose logs moodle
docker compose logs mysql

# Check container health
docker ps --format "table {{.Names}}\t{{.Status}}"
```

### Permission Issues

```bash
# Fix Moodle source permissions
sudo chown -R 33:33 moodle-source
sudo chmod -R 755 moodle-source

# Fix moodledata permissions
sudo chown -R 33:33 moodledata
sudo chmod -R 755 moodledata

# Restart containers
docker compose restart moodle
```

### Database Connection Failed

```bash
# Verify MySQL is running
docker ps | grep mysql

# Test database connection
docker exec moodle-mysql mysql -u bn_moodle -psecure_password_change_me -e "SELECT 1;"

# Check network connectivity
docker exec moodle-app ping -c 3 mysql
```

### Port Already in Use

```bash
# Find process using port
sudo ss -tulpn | grep :8081
sudo ss -tulpn | grep :8082

# Change port in docker-compose.yml
# Edit ports section and rebuild
docker compose up -d --build
```

### PHP Configuration Issues

```bash
# Check PHP settings
docker exec moodle-app php -i | grep max_input_vars
docker exec moodle-app php -i | grep memory_limit

# Verify PHP config file
docker exec moodle-app cat /usr/local/etc/php/conf.d/99-moodle.ini

# Rebuild container if needed
docker compose up -d --build moodle
```

### Clear Moodle Cache

```bash
# Purge all caches
docker exec moodle-app php admin/cli/purge_caches.php

# Or manually remove cache
docker exec moodle-app rm -rf /var/www/moodledata/cache/*
```

## 📝 File Structure

```
docker-slms5/
├── moodle-manual-setup/
│   ├── Dockerfile                 # Moodle container image
│   ├── docker-compose.yml         # Service orchestration
│   ├── php-moodle.ini            # PHP configuration
│   ├── apache-config.conf        # Apache HTTP config
│   ├── apache-ssl-config.conf    # Apache SSL config
│   ├── grafana-agent-config.yml  # Grafana Agent config
│   ├── moodle-source/            # Moodle code (git clone separately)
│   └── moodledata/               # Moodle data (created at runtime)
├── .gitignore                    # Git ignore rules
└── README.md                     # This file
```

## 🔐 Security Notes

⚠️ **Important Security Considerations:**

1. **Change Default Passwords**: Update all passwords in `docker-compose.yml`
2. **Use Environment Variables**: Consider using `.env` file for sensitive data
3. **Grafana Agent Config**: The `grafana-agent-config.yml` file contains API tokens and is excluded from git. Copy `grafana-agent-config.yml.example` and add your credentials.
4. **SSL Certificates**: Add proper SSL certificates for production
5. **Firewall**: Configure firewall rules for exposed ports
6. **Regular Updates**: Keep Docker images and Moodle updated
7. **Backups**: Implement automated backup strategy

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is provided as-is. Moodle itself is licensed under GPL v3.

## 🆘 Support

For issues and questions:

1. Check [Troubleshooting](#troubleshooting) section
2. Review Docker logs: `docker compose logs`
3. Check Moodle logs in `moodledata/`
4. Open an issue on GitHub

## 📚 Additional Resources

- [Moodle Documentation](https://docs.moodle.org/)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

---

**Made with ❤️ for Moodle deployments**

