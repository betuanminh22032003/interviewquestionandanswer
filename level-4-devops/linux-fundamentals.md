# Linux Fundamentals for DevOps

## Why Linux Knowledge Matters

Most production systems run on Linux. When deployments fail, services crash, or performance degrades, you need to understand what's happening at the OS level. "It works in Docker" is not an acceptable answer when the container is running on Linux and experiencing issues.

---

## File Permissions and Ownership

### Understanding Permission Bits

```
ls -la
-rw-r--r-- 1 alice developers  4096 Jan 15 10:00 config.yaml
drwxr-xr-x 2 alice developers  4096 Jan 15 10:00 scripts/

Breaking down: -rw-r--r--
Position 1:    - (file) or d (directory) or l (symlink)
Positions 2-4: rw- (owner: read, write, no execute)
Positions 5-7: r-- (group: read only)
Positions 8-10: r-- (others: read only)
```

### Numeric Permissions

```
r = 4
w = 2
x = 1

Common patterns:
755 = rwxr-xr-x  (executable, everyone can run)
644 = rw-r--r--  (config file, everyone can read)
600 = rw-------  (private key, owner only)
700 = rwx------  (private script, owner only)

chmod 755 script.sh
chmod 600 ~/.ssh/id_rsa
```

### Common Permission Issues

**Problem: Script won't execute**
```bash
$ ./deploy.sh
-bash: ./deploy.sh: Permission denied

$ ls -la deploy.sh
-rw-r--r-- 1 alice alice 1234 Jan 15 10:00 deploy.sh

# Fix: Add execute permission
$ chmod +x deploy.sh
# Or: chmod 755 deploy.sh
```

**Problem: Service can't read config**
```bash
$ systemctl status myapp
myapp.service: Failed at step EXEC: Permission denied

# Service runs as 'myapp' user, config owned by root
$ ls -la /etc/myapp/config.yaml
-rw------- 1 root root 1234 Jan 15 10:00 config.yaml

# Fix: Change ownership or permissions
$ chown myapp:myapp /etc/myapp/config.yaml
# Or: chmod 644 /etc/myapp/config.yaml
```

**Problem: SSH key rejected**
```bash
$ ssh user@server
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for '/home/user/.ssh/id_rsa' are too open.

# Fix: Restrict permissions
$ chmod 600 ~/.ssh/id_rsa
$ chmod 700 ~/.ssh
```

### Ownership

```bash
# Change owner
chown alice:developers file.txt

# Change recursively
chown -R alice:developers /app/

# Change group only
chgrp developers file.txt
```

### Special Permissions

```bash
# SetUID: Run as file owner (dangerous!)
-rwsr-xr-x  # The 's' in owner execute
# Used by: passwd, sudo

# SetGID: Run as file group / inherit directory group
drwxr-sr-x  # The 's' in group execute
# Files created in directory inherit group

# Sticky bit: Only owner can delete in directory
drwxrwxrwt  # The 't' in others execute
# Used by: /tmp
```

---

## Process Management

### Viewing Processes

```bash
# All processes, full format
ps aux
# USER  PID %CPU %MEM    VSZ   RSS TTY STAT START TIME COMMAND
# root    1  0.0  0.1 169436 13288 ?   Ss   Jan14 0:05 /sbin/init

# Tree view (parent-child relationships)
ps auxf

# Interactive view
top
htop  # Better, but may need to install

# Filter by name
ps aux | grep nginx
pgrep nginx
```

### Process States

```
R  Running or runnable
S  Interruptible sleep (waiting for event)
D  Uninterruptible sleep (usually I/O)
Z  Zombie (terminated but not reaped)
T  Stopped (by signal or debugger)

D state is concerning: process stuck in I/O
Z state: Parent hasn't called wait(), check parent process
```

### Signals

```bash
# Graceful shutdown (SIGTERM)
kill PID
kill -15 PID
kill -TERM PID

# Forceful kill (SIGKILL) - process cannot catch this
kill -9 PID
kill -KILL PID

# Reload configuration (SIGHUP)
kill -HUP PID

# Common signals:
# 1  (HUP)  - Hangup, often "reload config"
# 2  (INT)  - Interrupt (Ctrl+C)
# 9  (KILL) - Force kill, cannot be caught
# 15 (TERM) - Graceful termination (default)
# 19 (STOP) - Pause process
# 18 (CONT) - Resume paused process
```

### Process Priority

```bash
# View priority (NI column)
ps -eo pid,ni,comm

# Start with lower priority (higher nice value)
nice -n 10 ./batch-job.sh

# Change running process priority
renice 10 -p PID

# Nice values: -20 (highest priority) to 19 (lowest)
# Only root can set negative nice values
```

---

## Systemd Services

### Service Lifecycle

```bash
# Start/stop/restart
systemctl start nginx
systemctl stop nginx
systemctl restart nginx

# Reload config without restart (if supported)
systemctl reload nginx

# Enable at boot / disable
systemctl enable nginx
systemctl disable nginx

# Check status
systemctl status nginx

# View logs
journalctl -u nginx
journalctl -u nginx -f  # Follow
journalctl -u nginx --since "1 hour ago"
```

### Writing a Service File

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
After=network.target
Requires=postgresql.service
Wants=redis.service

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/server
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5s

# Environment
Environment=NODE_ENV=production
EnvironmentFile=/etc/myapp/env

# Security hardening
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadWritePaths=/var/lib/myapp /var/log/myapp

[Install]
WantedBy=multi-user.target
```

```bash
# After creating/modifying service file
systemctl daemon-reload
systemctl start myapp
systemctl enable myapp
```

### Debugging Service Failures

```bash
# Check status for error message
systemctl status myapp

# Check logs
journalctl -u myapp -n 50 --no-pager

# Common issues:

# Exit code 203/EXEC
# - Binary not found or not executable
# - Check ExecStart path
# - Check permissions on binary

# Exit code 217/USER
# - User specified in service doesn't exist
# - Create user: useradd -r -s /bin/false myapp

# Exit code 200/CHDIR
# - WorkingDirectory doesn't exist
# - Create directory with correct permissions

# Exit code 1 (or other)
# - Application error
# - Check application logs
```

### Service Dependencies

```ini
# Ordering (start after):
After=network.target postgresql.service

# Hard dependency (fail if not available):
Requires=postgresql.service

# Soft dependency (start if available):
Wants=redis.service

# Combine for typical database dependency:
After=postgresql.service
Requires=postgresql.service
```

---

## Networking Basics

### Viewing Network Configuration

```bash
# IP addresses
ip addr
ip a

# Routing table
ip route
route -n

# Network connections
ss -tuln  # TCP/UDP listening
ss -tupn  # Show process names
netstat -tuln  # Older, but common

# DNS resolution
cat /etc/resolv.conf
nslookup google.com
dig google.com
```

### Common Network Commands

```bash
# Test connectivity
ping host.example.com
ping -c 4 host.example.com  # Just 4 packets

# Trace route
traceroute host.example.com
mtr host.example.com  # Interactive

# Test TCP connection
nc -zv host.example.com 443
telnet host.example.com 443

# Check if port is listening
ss -tuln | grep 8080
lsof -i :8080

# DNS lookup
dig example.com
dig example.com +short
host example.com
```

### Firewall (iptables/nftables)

```bash
# View current rules
iptables -L -n -v
iptables -t nat -L -n -v  # NAT table

# Allow incoming port
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# Block IP
iptables -A INPUT -s 1.2.3.4 -j DROP

# Common chains:
# INPUT   - Incoming traffic to this host
# OUTPUT  - Outgoing traffic from this host
# FORWARD - Traffic passing through (routing)

# On modern systems, use firewalld or ufw:
ufw allow 80/tcp
ufw allow from 10.0.0.0/8
ufw status
```

### Port Binding Issues

```bash
# Port already in use
$ ./server
Error: listen tcp :8080: bind: address already in use

# Find what's using it
$ ss -tuln | grep 8080
tcp  LISTEN 0  128  *:8080  *:*

$ lsof -i :8080
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
node    1234 alice  21u  IPv4  12345      0t0  TCP *:8080 (LISTEN)

# Kill it or use different port
kill 1234
# Or configure your app to use different port
```

---

## Performance Troubleshooting

### CPU

```bash
# Overall CPU usage
top
htop

# Per-process CPU over time
pidstat 1

# CPU-intensive processes
ps aux --sort=-%cpu | head

# Load average
uptime
# 1-min, 5-min, 15-min averages
# Compare to number of CPU cores
# load > cores = CPU contention

# Number of cores
nproc
cat /proc/cpuinfo | grep processor | wc -l
```

### Memory

```bash
# Memory usage
free -h
# Total, used, free, buffers/cache

# Per-process memory
ps aux --sort=-%mem | head

# Detailed memory map
pmap PID

# What's using memory?
# RSS = Resident Set Size (actual RAM used)
ps aux --sort=-rss | head

# Check for memory pressure
dmesg | grep -i "out of memory"
dmesg | grep -i "killed process"
```

### Disk

```bash
# Disk space
df -h

# Directory size
du -sh /var/log/*
du -sh /* 2>/dev/null | sort -h

# Find large files
find / -type f -size +100M 2>/dev/null

# I/O stats
iostat -x 1

# Per-process I/O
iotop

# Check for disk errors
dmesg | grep -i "error\|fault\|failed"
smartctl -a /dev/sda  # SMART data
```

### Common Performance Issues

**High CPU but no obvious process:**
```bash
# Check for short-lived processes
while true; do ps aux --sort=-%cpu | head -5; sleep 0.5; done

# Or use htop with tree view
htop -t
```

**High memory, OOM kills:**
```bash
# Check what got killed
dmesg | grep -i "killed process"
journalctl -k | grep -i "killed process"

# Check current memory hogs
ps aux --sort=-rss | head -10
```

**Slow disk:**
```bash
# Check I/O wait (%wa in top)
top
# High %wa = waiting for disk

# Identify I/O heavy processes
iotop -o  # Show only processes doing I/O

# Check disk health
iostat -x 1
# %util near 100% = disk saturated
# await high = slow disk response
```

**Network issues:**
```bash
# Check dropped packets
netstat -s | grep -i drop
cat /proc/net/dev

# Check connection states
ss -s

# Check for SYN floods or connection limits
ss -tn state syn-recv | wc -l
cat /proc/sys/net/core/somaxconn
```

---

## Log Management

### Standard Locations

```
/var/log/syslog       - General system log (Debian/Ubuntu)
/var/log/messages     - General system log (RHEL/CentOS)
/var/log/auth.log     - Authentication logs
/var/log/secure       - Security logs (RHEL/CentOS)
/var/log/nginx/       - Nginx access/error logs
/var/log/postgresql/  - PostgreSQL logs

Application logs:
/var/log/myapp/       - Custom application logs
~/.pm2/logs/          - PM2 managed apps
```

### Journalctl (Systemd)

```bash
# All logs
journalctl

# Follow mode
journalctl -f

# Specific service
journalctl -u nginx

# Specific time range
journalctl --since "2024-01-15 10:00:00"
journalctl --since "1 hour ago"
journalctl --since today

# By priority
journalctl -p err  # Errors and above
journalctl -p warning

# Kernel messages
journalctl -k
journalctl -k -b  # Current boot only

# Show with timestamps
journalctl -u nginx --output short-precise

# Export to file
journalctl -u nginx --since today > nginx.log
```

### Log Rotation

```bash
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    create 640 myapp myapp
    postrotate
        systemctl reload myapp > /dev/null 2>&1 || true
    endscript
}

# Test rotation
logrotate -d /etc/logrotate.d/myapp  # Dry run
logrotate -f /etc/logrotate.d/myapp  # Force rotate
```

---

## Users and Groups

### User Management

```bash
# Create user
useradd -m -s /bin/bash alice  # With home dir and shell
useradd -r -s /bin/false myapp  # Service account (no login)

# Set/change password
passwd alice

# Delete user
userdel alice
userdel -r alice  # Remove home directory too

# Modify user
usermod -aG docker alice  # Add to group
usermod -s /bin/bash alice  # Change shell
usermod -L alice  # Lock account
usermod -U alice  # Unlock account

# View user info
id alice
groups alice
```

### Sudo Configuration

```bash
# /etc/sudoers (edit with visudo!)

# User alice can run all commands as root
alice ALL=(ALL) ALL

# User alice can run specific commands without password
alice ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx

# Group wheel/sudo can run all commands
%wheel ALL=(ALL) ALL

# Include directory for modular config
#includedir /etc/sudoers.d

# /etc/sudoers.d/alice
alice ALL=(ALL) NOPASSWD: /usr/bin/docker, /usr/bin/systemctl
```

---

## Summary

**Permissions:**
- Understand rwx and numeric modes
- Know when to use 644, 755, 600
- Private keys must be 600

**Processes:**
- Use ps, top, htop for visibility
- Know SIGTERM vs SIGKILL
- Understand process states

**Systemd:**
- Write proper service files
- Use journalctl for logs
- Understand dependencies

**Networking:**
- Use ss/netstat for connections
- Know how to test connectivity
- Understand firewall basics

**Performance:**
- CPU: top, load average
- Memory: free, RSS
- Disk: df, iostat, iotop
- Network: ss, dropped packets

**Debugging Approach:**
1. Check logs (journalctl, /var/log)
2. Check process status (systemctl, ps)
3. Check resource usage (top, free, df)
4. Check network (ss, ping, nc)
5. Check permissions (ls -la)
