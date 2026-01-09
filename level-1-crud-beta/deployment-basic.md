# Basic Deployment

## The Problem This Solves

Your code works on your laptop. Now it needs to work on a server, accessible to users, secured with HTTPS, and resilient to traffic and failures. Deployment bridges the gap between development and production.

## Why Beginners Misunderstand This

Beginners treat deployment as a one-time task: "Upload files to server, done." They don't consider:
- How to update code without downtime
- What happens when the server crashes at 3 AM
- How to debug issues without local access
- How to scale when traffic spikes

Deployment is not an event—it's a system that must be designed.

---

## The Simplest Production Setup

```
┌─────────────────────────────────────────────────┐
│                   Internet                       │
└─────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│              Your VPS (single server)            │
│  ┌─────────────────────────────────────────────┐│
│  │  NGINX (port 80/443)                        ││
│  │  - SSL termination                          ││
│  │  - Static files                             ││
│  │  - Reverse proxy to app                     ││
│  └─────────────────────────────────────────────┘│
│                        │                         │
│                        ▼                         │
│  ┌─────────────────────────────────────────────┐│
│  │  Application (port 3000/8000)               ││
│  │  - Node.js / Python / Go                    ││
│  │  - Managed by systemd / PM2                 ││
│  └─────────────────────────────────────────────┘│
│                        │                         │
│                        ▼                         │
│  ┌─────────────────────────────────────────────┐│
│  │  Database (PostgreSQL/MySQL)                ││
│  │  - Running locally or managed service       ││
│  └─────────────────────────────────────────────┘│
└─────────────────────────────────────────────────┘
```

This setup handles surprisingly high traffic for most applications. Don't over-engineer until you have real scaling problems.

---

## NGINX as Reverse Proxy

### Why NGINX in Front?

1. **SSL termination:** Handle HTTPS complexity in one place
2. **Static files:** Serve CSS/JS/images without hitting your app
3. **Load balancing:** Distribute traffic across multiple app instances
4. **Security:** Hide application details, add headers
5. **Buffering:** Handle slow clients without tying up app workers

### Basic NGINX Configuration

```nginx
# /etc/nginx/sites-available/myapp

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$server_name$request_uri;
}

# Main HTTPS server
server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    # SSL certificates (managed by Certbot)
    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=63072000" always;

    # Static files
    location /static/ {
        alias /var/www/myapp/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Proxy to application
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

### NGINX Commands

```bash
# Test configuration syntax
sudo nginx -t

# Reload configuration (no downtime)
sudo systemctl reload nginx

# View access logs
sudo tail -f /var/log/nginx/access.log

# View error logs
sudo tail -f /var/log/nginx/error.log
```

---

## SSL with Let's Encrypt

### Why Let's Encrypt

- Free SSL certificates
- Automated renewal
- Widely trusted
- Simple setup with Certbot

### Installation

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install certbot python3-certbot-nginx

# Get certificate (interactive)
sudo certbot --nginx -d example.com -d www.example.com

# Certbot automatically:
# 1. Verifies domain ownership
# 2. Gets certificate
# 3. Configures NGINX
# 4. Sets up auto-renewal
```

### How It Works

```
┌─────────────┐     1. Request cert     ┌─────────────┐
│   Certbot   │────────────────────────▶│ Let's Encrypt│
│  (your srv) │                         │     CA       │
└─────────────┘                         └─────────────┘
      │                                        │
      │ 2. Place challenge                     │
      │    file in /.well-known/              │
      ▼                                        │
┌─────────────┐                               │
│   NGINX     │                               │
│   (port 80) │◀──────────────────────────────┘
└─────────────┘  3. CA verifies by HTTP request
                    to /.well-known/acme-challenge/

4. If verified, CA issues certificate
5. Certbot installs certificate
```

### Auto-Renewal

Certificates expire after 90 days. Certbot sets up auto-renewal:

```bash
# Check renewal timer
sudo systemctl status certbot.timer

# Test renewal (dry run)
sudo certbot renew --dry-run

# Manual renewal
sudo certbot renew
```

### Troubleshooting SSL

```bash
# Check certificate expiry
echo | openssl s_client -servername example.com -connect example.com:443 2>/dev/null | openssl x509 -noout -dates

# Check SSL configuration
curl -I https://example.com

# Online tools
# https://www.ssllabs.com/ssltest/
```

---

## Process Management

### Why You Need a Process Manager

Your application process can crash. Without a process manager:
- App stays down until someone manually restarts it
- No automatic restart on server reboot
- Logs scattered or lost

### systemd (Recommended for Linux)

```ini
# /etc/systemd/system/myapp.service

[Unit]
Description=My Application
After=network.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/var/www/myapp
Environment=NODE_ENV=production
Environment=PORT=3000
ExecStart=/usr/bin/node /var/www/myapp/server.js
Restart=always
RestartSec=10

# Security hardening
NoNewPrivileges=true
PrivateTmp=true

# Logging
StandardOutput=append:/var/log/myapp/app.log
StandardError=append:/var/log/myapp/error.log

[Install]
WantedBy=multi-user.target
```

```bash
# Enable and start service
sudo systemctl enable myapp
sudo systemctl start myapp

# Check status
sudo systemctl status myapp

# View logs
sudo journalctl -u myapp -f

# Restart after deploy
sudo systemctl restart myapp
```

### PM2 (Node.js)

```bash
# Install
npm install -g pm2

# Start application
pm2 start server.js --name myapp

# Cluster mode (use all CPUs)
pm2 start server.js -i max

# Auto-restart on crash
pm2 start server.js --watch

# Generate startup script
pm2 startup
pm2 save

# Monitor
pm2 monit

# Logs
pm2 logs myapp
```

### Comparison

| Feature | systemd | PM2 |
|---------|---------|-----|
| Language agnostic | Yes | Node.js focused |
| Cluster mode | External | Built-in |
| Monitoring UI | No | Yes |
| Log rotation | journald | Built-in |
| System integration | Native | Requires setup |

---

## Environment Configuration

### Never Hardcode Secrets

**Bad:**
```python
DB_PASSWORD = "super_secret_123"
```

**Good:**
```python
DB_PASSWORD = os.environ.get('DB_PASSWORD')
```

### Managing Environment Variables

**Option 1: systemd Environment**
```ini
[Service]
Environment=DATABASE_URL=postgresql://user:pass@localhost/db
Environment=SECRET_KEY=your_secret_key
```

**Option 2: Environment File**
```ini
# /etc/myapp/env
DATABASE_URL=postgresql://user:pass@localhost/db
SECRET_KEY=your_secret_key
```

```ini
[Service]
EnvironmentFile=/etc/myapp/env
```

**Option 3: .env file (development)**
```bash
# .env (NOT committed to git)
DATABASE_URL=postgresql://user:pass@localhost/db
SECRET_KEY=your_secret_key
```

```python
from dotenv import load_dotenv
load_dotenv()
```

### Configuration Hierarchy

```
Priority (highest to lowest):
1. Command line arguments
2. Environment variables
3. Config files
4. Default values

# In production, environment variables dominate
# In development, .env files for convenience
```

---

## Basic Deployment Script

### Manual Deployment

```bash
#!/bin/bash
# deploy.sh

set -e  # Exit on any error

APP_DIR=/var/www/myapp
REPO=git@github.com:yourname/myapp.git

echo "Starting deployment..."

# Backup current version
if [ -d "$APP_DIR" ]; then
    cp -r $APP_DIR ${APP_DIR}_backup_$(date +%Y%m%d_%H%M%S)
fi

# Pull latest code
cd $APP_DIR
git pull origin main

# Install dependencies
npm install --production

# Run database migrations
npm run migrate

# Restart application
sudo systemctl restart myapp

# Health check
sleep 5
if curl -f http://localhost:3000/health; then
    echo "Deployment successful!"
else
    echo "Health check failed! Rolling back..."
    # Rollback logic here
    exit 1
fi
```

### Zero-Downtime Deployment

```bash
#!/bin/bash
# deploy-zero-downtime.sh

set -e

APP_DIR=/var/www/myapp
NEW_DIR=/var/www/myapp_new
CURRENT_LINK=/var/www/myapp_current

# Clone fresh copy
git clone --depth 1 git@github.com:yourname/myapp.git $NEW_DIR
cd $NEW_DIR
npm install --production

# Run migrations (if safe for zero-downtime)
npm run migrate

# Start new version on different port
PORT=3001 pm2 start server.js --name myapp_new

# Health check new version
sleep 5
if ! curl -f http://localhost:3001/health; then
    pm2 delete myapp_new
    rm -rf $NEW_DIR
    exit 1
fi

# Switch NGINX upstream
# (requires NGINX config with upstream switching)

# Stop old version
pm2 delete myapp || true

# Update symlink
ln -sfn $NEW_DIR $CURRENT_LINK

# Rename
pm2 rename myapp_new myapp

# Cleanup
rm -rf $APP_DIR
mv $NEW_DIR $APP_DIR

echo "Deployment complete!"
```

---

## Logging

### What to Log

```
Essential:
- Request received (method, path, user)
- Request completed (status, duration)
- Errors with stack traces
- Authentication events
- Business events (order placed, user registered)

Avoid:
- Passwords and tokens
- Credit card numbers
- Excessive debug output in production
```

### Structured Logging

**Unstructured (hard to parse):**
```
[2024-01-15 10:30:45] User john@example.com logged in from 192.168.1.1
```

**Structured (machine-parseable):**
```json
{
  "timestamp": "2024-01-15T10:30:45Z",
  "level": "info",
  "event": "user_login",
  "user_email": "john@example.com",
  "ip": "192.168.1.1",
  "user_agent": "Mozilla/5.0..."
}
```

### Log Rotation

Logs fill disks. Rotate them:

```
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

### Viewing Logs

```bash
# Live tail
tail -f /var/log/myapp/app.log

# Search logs
grep "ERROR" /var/log/myapp/app.log

# Count errors by type
grep "ERROR" /var/log/myapp/app.log | sort | uniq -c | sort -rn

# journalctl for systemd
journalctl -u myapp --since "1 hour ago"
journalctl -u myapp -f  # Follow
```

---

## Basic Monitoring

### Health Check Endpoint

```python
# /health endpoint
@app.route('/health')
def health():
    checks = {
        'database': check_database(),
        'redis': check_redis(),
        'disk': check_disk_space(),
    }
    
    all_healthy = all(checks.values())
    
    return jsonify({
        'status': 'healthy' if all_healthy else 'unhealthy',
        'checks': checks
    }), 200 if all_healthy else 503
```

### What to Monitor

**System metrics:**
- CPU usage
- Memory usage
- Disk space
- Network I/O

**Application metrics:**
- Request rate
- Error rate
- Response time (p50, p95, p99)
- Active connections

**Business metrics:**
- Sign-ups
- Orders
- Revenue

### Simple Monitoring Setup

**Option 1: NGINX stub_status**
```nginx
location /nginx_status {
    stub_status;
    allow 127.0.0.1;
    deny all;
}
```

**Option 2: Application metrics endpoint**
```python
@app.route('/metrics')
def metrics():
    return jsonify({
        'uptime_seconds': time.time() - START_TIME,
        'requests_total': REQUEST_COUNT,
        'requests_per_second': calculate_rps(),
        'memory_mb': get_memory_usage(),
    })
```

**Option 3: External monitoring**
- Uptime Robot (free, external)
- Better Uptime
- Pingdom

---

## Firewall Basics

### UFW (Ubuntu)

```bash
# Enable firewall
sudo ufw enable

# Allow SSH (IMPORTANT: do this first!)
sudo ufw allow 22

# Allow HTTP and HTTPS
sudo ufw allow 80
sudo ufw allow 443

# Check status
sudo ufw status

# Block specific IP
sudo ufw deny from 192.168.1.100
```

### What Ports to Expose

```
Expose to internet:
- 22 (SSH) - ideally restricted to your IP
- 80 (HTTP) - for redirect to HTTPS
- 443 (HTTPS) - your application

Do NOT expose:
- 3000, 8000 (application) - NGINX proxies to it
- 5432 (PostgreSQL) - only localhost
- 6379 (Redis) - only localhost
- 27017 (MongoDB) - only localhost
```

---

## SSH Security

### Basic Hardening

```bash
# /etc/ssh/sshd_config

# Disable root login
PermitRootLogin no

# Disable password authentication (use keys only)
PasswordAuthentication no

# Change default port (optional, security through obscurity)
Port 2222

# Allow only specific users
AllowUsers deploy admin
```

### SSH Keys

```bash
# Generate key (on your local machine)
ssh-keygen -t ed25519 -C "your@email.com"

# Copy public key to server
ssh-copy-id user@server

# Now you can login without password
ssh user@server
```

---

## Backup Strategy

### What to Backup

1. **Database:** Most critical
2. **User uploads:** Files users uploaded
3. **Configuration:** NGINX config, environment files
4. **Application code:** (Already in git, but verify)

### Database Backup Script

```bash
#!/bin/bash
# backup-db.sh

BACKUP_DIR=/backups/postgres
DATE=$(date +%Y%m%d_%H%M%S)
FILENAME=myapp_$DATE.sql.gz

# Create backup
pg_dump -U myapp myapp_db | gzip > $BACKUP_DIR/$FILENAME

# Upload to S3 (requires aws cli configured)
aws s3 cp $BACKUP_DIR/$FILENAME s3://my-backups/postgres/

# Keep only last 7 local backups
find $BACKUP_DIR -name "*.sql.gz" -mtime +7 -delete

echo "Backup completed: $FILENAME"
```

### Cron for Automated Backups

```bash
# crontab -e

# Daily database backup at 3 AM
0 3 * * * /home/deploy/scripts/backup-db.sh >> /var/log/backup.log 2>&1
```

### Test Your Backups

**Untested backups are not backups.**

```bash
# Restore to test database
zcat backup.sql.gz | psql -U test test_db

# Verify data
psql -U test test_db -c "SELECT COUNT(*) FROM users;"
```

---

## Common Deployment Problems

### "It Works Locally"

**Causes:**
- Different Node/Python version
- Missing environment variables
- File paths that work on Mac/Windows but not Linux
- Dependencies not installed

**Prevention:**
- Document exact versions
- Use Docker for consistency
- Test in staging environment that mirrors production

### Port Already in Use

```bash
# Find what's using port 3000
sudo lsof -i :3000
sudo netstat -tlnp | grep 3000

# Kill the process
kill -9 <PID>
```

### Permission Denied

```bash
# Check file ownership
ls -la /var/www/myapp

# Fix ownership
sudo chown -R myapp:myapp /var/www/myapp

# Fix permissions
sudo chmod -R 755 /var/www/myapp
```

### SSL Certificate Errors

```bash
# Check certificate
sudo certbot certificates

# Renew manually
sudo certbot renew

# Check NGINX config
sudo nginx -t
```

---

## Production Checklist

Before going live:

- [ ] HTTPS configured and working
- [ ] HTTP redirects to HTTPS
- [ ] Environment variables not in code
- [ ] Database credentials secured
- [ ] Firewall enabled, only needed ports open
- [ ] SSH hardened (key-only, no root)
- [ ] Process manager configured
- [ ] Logs rotating
- [ ] Backups automated and tested
- [ ] Health check endpoint
- [ ] Error monitoring (email/Slack alerts)
- [ ] DNS configured correctly

---

## Interview Signals

**Strong answer to "Walk me through deploying a Node.js app":**

"I'd start with a VPS—DigitalOcean or AWS EC2. First, I'd secure SSH access: disable password auth, use key-only, disable root login.

For the web layer, I'd use NGINX as a reverse proxy. It handles SSL termination with Let's Encrypt certificates via Certbot, serves static files directly, and proxies API requests to the Node app running on a local port.

The Node app would be managed by systemd—it auto-restarts on crash and on server reboot. Environment variables go in a systemd EnvironmentFile, not in the code.

For deployment, I'd have a simple script: git pull, npm install, run migrations, restart service, health check. Later I'd move to CI/CD, but this works for early stage.

Monitoring would be Uptime Robot for external health checks plus basic server metrics. Logs go to a file with logrotate configured.

Database backups run via cron to S3 daily, with tested restore procedures."

**Weak answer:**
"I'd use Heroku" without being able to explain what Heroku does under the hood.

**Follow-up to expect:** "What happens if your deployment breaks production? How would you roll back?"
