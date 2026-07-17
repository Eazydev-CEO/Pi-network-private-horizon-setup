# Pi Network Private Node Setup Guide

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Stellar](https://img.shields.io/badge/Stellar-Horizon-000000?logo=stellar&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-SSL%20routing-009639?logo=nginx&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

A practical setup and troubleshooting guide for running a private Pi Network Horizon node on a VPS using Docker.

This README combines the complete setup flow, SSL/domain routing, CORS fixes, Horizon rate-limit configuration, health checks, PostgreSQL tuning, and common production errors found during real VPS deployments.

> **Important:** Use this only for legitimate Pi Network applications, development, monitoring, and infrastructure control. Keep private keys secure, follow Pi Network rules, and do not use this setup for spam, abuse, unauthorized automation, or activity that violates any platform terms.

> **Every address here is a placeholder.** IPs come from the ranges RFC 5737
> reserves for documentation — `203.0.113.10` stands for your node and
> `198.51.100.20` for a reference node — domains use `example.com`, and secret
> keys appear as `SXXXX…`. None of them route anywhere. Substitute your own.

---

## Table of Contents

- [Overview](#overview)
- [What This Node Does](#what-this-node-does)
- [Server Requirements](#server-requirements)
- [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Step 1: Install Docker](#step-1-install-docker)
- [Step 2: Generate Node Keypair](#step-2-generate-node-keypair)
- [Step 3: Create Project Folder](#step-3-create-project-folder)
- [Step 4: Create `.env`](#step-4-create-env)
- [Step 5: Create `docker-compose.yml`](#step-5-create-docker-composeyml)
- [Step 6: Open Firewall Ports](#step-6-open-firewall-ports)
- [Step 7: Disable IPv6](#step-7-disable-ipv6)
- [Step 8: Add Swap Space](#step-8-add-swap-space)
- [Step 9: Pull Docker Image](#step-9-pull-docker-image)
- [Step 10: Start the Node](#step-10-start-the-node)
- [Step 11: Verify Node Sync](#step-11-verify-node-sync)
- [Using the Node in Python](#using-the-node-in-python)
- [Remove Horizon Rate Limits](#remove-horizon-rate-limits)
- [SSL, Domain Routing, and CORS](#ssl-domain-routing-and-cors)
- [Cron Health Checks](#cron-health-checks)
- [Useful Management Commands](#useful-management-commands)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)
- [Maintenance Checklist](#maintenance-checklist)

---

## Overview

Pi Network uses a Stellar-based Horizon API. A private node gives you your own Horizon endpoint, similar in function to the public Pi mainnet API, but controlled by your own VPS environment.

Example endpoint:

```text
http://YOUR_VPS_IP:31401/
```

With SSL/domain routing:

```text
https://node1.example.com/
```

---

## What This Node Does

This setup runs:

- **Horizon API** for Pi Network mainnet access.
- **Stellar Core** for network synchronization.
- **PostgreSQL** for Horizon/Core data storage.
- **History archive service** through exposed Docker ports.
- Optional **Nginx + Certbot SSL proxy** for HTTPS access.

The Docker container is named:

```text
mainnet
```

---

## Server Requirements

Minimum recommended VPS:

| Resource | Minimum | Recommended |
|---|---:|---:|
| RAM | 8GB | 16GB+ |
| Storage | 200GB SSD | 500GB+ SSD |
| CPU | 4 cores | 4–8 cores |
| OS | Ubuntu 20.04 / 22.04 | Ubuntu 22.04 |
| Access | SSH root/sudo | SSH root/sudo |

Required open ports:

| Port | Purpose |
|---:|---|
| `31401` | Horizon API exposed as HTTP |
| `31402` | Pi/Stellar network port |
| `31403` | Local history/archive service |
| `80` | HTTP for SSL certificate setup |
| `443` | HTTPS after SSL setup |

---

## Project Structure

Recommended structure:

```text
/root/pi-node/
├── .env
├── docker-compose.yml
├── healthcheck.sh
├── restart.log
└── data/
    ├── stellar/
    ├── supervisor_logs/
    └── history/
```

---

## Quick Start

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose git python3-pip -y
sudo systemctl enable docker
sudo systemctl start docker

mkdir -p ~/pi-node/data/stellar
mkdir -p ~/pi-node/data/supervisor_logs
mkdir -p ~/pi-node/data/history
cd ~/pi-node
```

Then create your `.env` and `docker-compose.yml` using the sections below.

---

## Step 1: Install Docker

Fix hostname warning first:

```bash
echo "127.0.0.1 $(hostname)" | sudo tee -a /etc/hosts
```

Install Docker:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose git python3-pip -y
sudo systemctl enable docker
sudo systemctl start docker
docker --version
```

Expected:

```text
Docker version 24.x.x
```

> Some servers use the newer Docker plugin command `docker compose` instead of the old `docker-compose`. Check both commands and use the one available on your server.

---

## Step 2: Generate Node Keypair

Install Stellar SDK:

```bash
pip3 install stellar-sdk
```

Generate a node keypair:

```bash
python3 -c "
from stellar_sdk import Keypair
kp = Keypair.random()
print('Public Key:', kp.public_key)
print('Secret Key:', kp.secret)
"
```

Example output:

```text
Public Key: GXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
Secret Key: SXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

Save both keys safely.

> The secret key is used as `NODE_PRIVATE_KEY`. It identifies the node. Do not expose it publicly.

---

## Step 3: Create Project Folder

```bash
mkdir -p ~/pi-node/data/stellar
mkdir -p ~/pi-node/data/supervisor_logs
mkdir -p ~/pi-node/data/history
cd ~/pi-node
```

---

## Step 4: Create `.env`

Create the environment file:

```bash
nano .env
```

Paste:

```env
POSTGRES_PASSWORD=YourStrongPasswordHere
NODE_PRIVATE_KEY=SXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
POSTGRES_HOST=127.0.0.1
```

Optional Horizon performance variables:

```env
HORIZON_PER_HOUR_RATE_LIMIT=0
HORIZON_MAX_DB_CONNECTIONS=500
HORIZON_ORCA_MAX_DB_CONNECTIONS=500
HORIZON_CONNECTION_TIMEOUT=55
HORIZON_HTTP_PORT=8000
HORIZON_INGEST=true
```

Save:

```text
Ctrl + X → Y → Enter
```

---

## Step 5: Create `docker-compose.yml`

Create file:

```bash
nano docker-compose.yml
```

Paste:

```yaml
version: "3.3"

services:
  mainnet:
    image: pinetwork/pi-node-docker:organization-mainnet-v1.0-p22.1
    container_name: mainnet
    env_file:
      - ./.env
    volumes:
      - ./data/stellar:/opt/stellar
      - ./data/supervisor_logs:/var/log/supervisor
      - ./data/history:/history
    ports:
      - "0.0.0.0:31401:8000"
      - "0.0.0.0:31402:31402"
      - "0.0.0.0:31403:1570"
    restart: unless-stopped
    command: --mainnet --enable-auto-migrations
    sysctls:
      - net.ipv6.conf.all.disable_ipv6=1
```

Save:

```text
Ctrl + X → Y → Enter
```

### Important Docker Image Rule

Use this image format:

```text
pinetwork/pi-node-docker:organization-mainnet-v1.0-p22.1
```

Avoid old/incorrect underscore image tags unless you intentionally need an older deployment.

---

## Step 6: Open Firewall Ports

Open node ports:

```bash
sudo ufw allow 31401/tcp
sudo ufw allow 31402/tcp
sudo ufw allow 31403/tcp
sudo ufw enable
sudo ufw reload
sudo ufw status
```

For SSL/domain routing:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw reload
```

> If you use Contabo, Hetzner, DigitalOcean, AWS, or another VPS provider, also open these ports inside the provider firewall/security panel. UFW alone may not be enough.

---

## Step 7: Disable IPv6

This is important because PostgreSQL can fail when the container tries to bind to IPv6.

Disable IPv6 now:

```bash
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```

Verify:

```bash
cat /proc/sys/net/ipv6/conf/all/disable_ipv6
```

Expected:

```text
1
```

Make permanent:

```bash
echo "net.ipv6.conf.all.disable_ipv6 = 1" | sudo tee -a /etc/sysctl.conf
echo "net.ipv6.conf.default.disable_ipv6 = 1" | sudo tee -a /etc/sysctl.conf
echo "net.ipv6.conf.lo.disable_ipv6 = 1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

---

## Step 8: Add Swap Space

For servers below 8GB RAM, add swap to prevent `stellar-core` from being killed.

Check memory:

```bash
free -h
```

Create 4GB swap:

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Verify:

```bash
free -h
```

---

## Step 9: Pull Docker Image

```bash
docker pull pinetwork/pi-node-docker:organization-mainnet-v1.0-p22.1
```

If your server uses the Docker Compose plugin, use:

```bash
docker compose pull
```

---

## Step 10: Start the Node

First run interactively to catch errors:

```bash
cd ~/pi-node
docker-compose up
```

or:

```bash
cd ~/pi-node
docker compose up
```

Wait until you see:

```text
INFO success: postgresql entered RUNNING state
INFO success: stellar-core entered RUNNING state
INFO success: horizon entered RUNNING state
```

Stop interactive mode:

```text
Ctrl + C
```

Start in background:

```bash
docker-compose up -d
```

or:

```bash
docker compose up -d
```

Verify:

```bash
docker ps
```

---

## Step 11: Verify Node Sync

Test locally:

```bash
curl -s http://localhost:31401/ | python3 -m json.tool
```

Test publicly:

```text
http://YOUR_VPS_IP:31401/
```

### Possible Responses

Still syncing:

```json
{
  "title": "Still Ingesting",
  "status": 503
}
```

Working but not fully synced:

```json
{
  "ingest_latest_ledger": 24500000,
  "core_latest_ledger": 24500000,
  "core_synced": false
}
```

Fully synced:

```json
{
  "ingest_latest_ledger": 26377096,
  "core_latest_ledger": 26377096,
  "core_synced": true
}
```

### Compare Your Node With Pi Mainnet

```bash
echo "=== YOUR NODE ===" && \
curl -s http://localhost:31401/ | python3 -m json.tool | grep ingest_latest_ledger && \
echo "=== PI MAINNET ===" && \
curl -s https://api.mainnet.minepi.com | python3 -m json.tool | grep ingest_latest_ledger
```

Watch every 30 seconds:

```bash
watch -n 30 'echo "YOUR NODE:" && curl -s http://localhost:31401/ | python3 -m json.tool | grep ingest_latest_ledger && echo "PI MAINNET:" && curl -s https://api.mainnet.minepi.com | python3 -m json.tool | grep ingest_latest_ledger'
```

Estimated sync time:

| Server Type | Estimated Time |
|---|---:|
| 8GB RAM + SSD | 4–8 hours |
| 4GB RAM + swap | 12–24 hours |
| Low spec VPS | 24–48 hours |

---

## Using the Node in Python

Install SDK:

```bash
pip3 install stellar-sdk
```

Example:

```python
from stellar_sdk import Server

server = Server("http://YOUR_VPS_IP:31401")

account = server.accounts().account_id("GXXXXXXXXXXXXXXXXXXXXXXXX").call()
print(account)
```

With HTTPS domain:

```python
from stellar_sdk import Server

server = Server("https://node1.example.com")

account = server.accounts().account_id("GXXXXXXXXXXXXXXXXXXXXXXXX").call()
print(account)
```

---

## Remove Horizon Rate Limits

If you still get `429 Too Many Requests`, editing only `~/pi-node/.env` may not be enough.

Horizon may read its real runtime config from:

```text
/opt/stellar/horizon/etc/horizon.env
```

### Correct Fix

Enter container:

```bash
docker exec -it mainnet bash
```

Check backups first:

```bash
cat /opt/stellar/migration_backups/*/horizon.env.*
```

Edit Horizon env:

```bash
cat > /opt/stellar/horizon/etc/horizon.env << 'EOF'
#!/bin/bash
export DATABASE_URL="postgres://stellar:YourPasswordHere@localhost/horizon"
export LOG_LEVEL="info"
export INGEST="true"
export ENABLE_CAPTIVE_CORE_INGESTION="true"
export INGEST_FAILED_TRANSACTIONS="true"
export PER_HOUR_RATE_LIMIT="0"
export NETWORK_PASSPHRASE="Pi Network"
export DISABLE_ASSET_STATS="true"
export HISTORY_ARCHIVE_URLS="http://localhost:1570,https://history.mainnet.minepi.com"
export ADMIN_PORT=6060
export HISTORY_RETENTION_COUNT=0
export APPLY_MIGRATIONS=true
export STELLAR_CORE_BINARY_PATH="/usr/bin/stellar-core"
export CAPTIVE_CORE_STORAGE_PATH="/opt/stellar/horizon/captive-data"
export CAPTIVE_CORE_CONFIG_PATH="/opt/stellar/horizon/etc/stellar-core-captive.yml"
export CAPTIVE_CORE_HTTP_PORT=11726
export MAX_DB_CONNECTIONS=500
export CONNECTION_TIMEOUT=55
EOF
```

Restart Horizon:

```bash
supervisorctl restart horizon
sleep 5
supervisorctl status horizon
```

Verify:

```bash
for i in $(seq 1 20); do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/; done
```

Expected: all `200`, no `429`.

> Keep the original `DATABASE_URL` format from your backup. Do not blindly copy another server’s password or DB URL.

---

## SSL, Domain Routing, and CORS

Browsers block HTTPS dashboards from calling plain HTTP nodes. This causes Mixed Content errors.

Example blocked setup:

```text
Dashboard: https://pinodes.example.com
Node:      http://203.0.113.10:31401
```

Correct setup:

```text
Dashboard: https://pinodes.example.com
Node:      https://node1.example.com
```

### 1. Add DNS A Record

In cPanel or DNS zone editor:

```text
Type: A
Name: node1
Value: YOUR_VPS_IP
TTL: 300
```

Wait for DNS propagation.

### 2. Install Nginx + Certbot

```bash
sudo apt install nginx certbot python3-certbot-nginx -y
```

### 3. Create Nginx Config

```bash
sudo nano /etc/nginx/sites-available/pi-node
```

Paste:

```nginx
server {
    listen 80;
    server_name node1.example.com;

    location / {
        proxy_pass http://127.0.0.1:31401;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Enable:

```bash
sudo ln -s /etc/nginx/sites-available/pi-node /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 4. Open SSL Ports

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw reload
```

Also open ports 80 and 443 in your VPS provider panel.

### 5. Get SSL Certificate

```bash
sudo certbot --nginx -d node1.example.com
```

Expected:

```text
Successfully received certificate
Congratulations! HTTPS enabled
```

### 6. Update Your Dashboard URL

Change:

```text
http://YOUR_VPS_IP:31401
```

to:

```text
https://node1.example.com
```

### CORS Duplicate Header Fix

If the browser shows:

```text
Access-Control-Allow-Origin contains multiple values
```

it means both Nginx and Horizon are sending CORS headers.

Remove these from Nginx if present:

```nginx
add_header Access-Control-Allow-Origin "*" always;
add_header Access-Control-Allow-Methods "GET, OPTIONS" always;
add_header Access-Control-Allow-Headers "*" always;
```

Reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Verify:

```bash
curl -I https://node1.example.com/ | grep -i "access-control"
```

Expected: only one CORS header.

---

## Cron Health Checks

Create healthcheck:

```bash
nano /root/pi-node/healthcheck.sh
```

Example:

```bash
#!/bin/bash

URL="http://localhost:31401/"
LOG="/root/pi-node/restart.log"

STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$URL")

if [ "$STATUS" != "200" ] && [ "$STATUS" != "503" ]; then
  echo "$(date) - Node unhealthy. Status: $STATUS. Restarting..." >> "$LOG"
  cd /root/pi-node && docker compose restart >> "$LOG" 2>&1
else
  echo "$(date) - Node healthy. Status: $STATUS" >> "$LOG"
fi
```

Make executable:

```bash
chmod +x /root/pi-node/healthcheck.sh
```

Open crontab:

```bash
crontab -e
```

Add:

```cron
# Check every 5 minutes and restart only if unhealthy
*/5 * * * * /root/pi-node/healthcheck.sh

# Force restart every 2 hours
0 */2 * * * cd /root/pi-node && docker compose restart >> /root/pi-node/restart.log 2>&1
```

Verify:

```bash
crontab -l
```

> Use `docker compose` if your server uses the new Docker plugin. Use `docker-compose` only if that is what is installed.

---

## Useful Management Commands

### Docker

```bash
docker ps
docker ps -a
docker logs mainnet -f
docker logs mainnet --tail=100
docker stats mainnet --no-stream
```

### Compose

```bash
cd ~/pi-node
docker compose up -d
docker compose restart
docker compose down
docker compose pull
```

Old Compose:

```bash
docker-compose up -d
docker-compose restart
docker-compose down
```

### Inside Container

```bash
docker exec -it mainnet bash
supervisorctl status
supervisorctl restart horizon
supervisorctl restart postgresql
supervisorctl restart stellar-core
```

### Test API

```bash
curl -s http://localhost:31401/ | python3 -m json.tool
curl -I http://localhost:31401/
```

### Check Ports

```bash
sudo lsof -i :31401 -i :31402 -i :31403
sudo netstat -tulpn | grep -E "31401|31402|31403"
```

---

## PostgreSQL Tuning

Enter container:

```bash
docker exec -it mainnet bash
```

Edit persistent config inside mounted volume:

```bash
cat >> /opt/stellar/postgresql/etc/postgresql.conf << 'EOF'
max_connections = 500
shared_buffers = 2GB
effective_cache_size = 8GB
work_mem = 16MB
maintenance_work_mem = 512MB
synchronous_commit = off
checkpoint_completion_target = 0.9
wal_buffers = 64MB
EOF
```

Restart PostgreSQL:

```bash
supervisorctl stop postgresql
sleep 3
supervisorctl start postgresql
sleep 5
```

Verify as postgres user:

```bash
su - postgres -c "psql -c \"SHOW max_connections;\""
su - postgres -c "psql -c \"SHOW shared_buffers;\""
su - postgres -c "psql -c \"SHOW work_mem;\""
su - postgres -c "psql -c \"SHOW wal_buffers;\""
su - postgres -c "psql -c \"SHOW synchronous_commit;\""
```

> Do not run `psql -U postgres` directly as root if peer authentication is enabled. Use `su - postgres -c`.

---

## Troubleshooting

### `sudo: unable to resolve host`

Cause: hostname missing in `/etc/hosts`.

Fix:

```bash
echo "127.0.0.1 $(hostname)" | sudo tee -a /etc/hosts
```

---

### Compose error: `'name' does not match any of the regexes '^x-'`

Cause: old `docker-compose` does not support top-level `name:`.

Fix:

- Remove `name:` from `docker-compose.yml`.
- Add:

```yaml
version: "3.3"
```

---

### `docker-compose: command not found`

Cause: server uses new Docker plugin.

Fix:

Use:

```bash
docker compose
```

instead of:

```bash
docker-compose
```

Or install old Compose if needed:

```bash
sudo apt install docker-compose -y
```

---

### `ping failed: failed to connect to DB after 30 attempts`

Cause: PostgreSQL/IPv6 connection issue.

Fix:

```bash
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```

If first run already corrupted data:

```bash
cd ~/pi-node
docker compose down
sudo rm -rf ~/pi-node/data/stellar/*
docker compose up -d
```

---

### `stellar-core exited, terminated by SIGKILL`

Cause: not enough RAM.

Fix: add swap.

```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

---

### Port already in use: `31401`, `31402`, or `31403`

Diagnose:

```bash
sudo lsof -i :31401 -i :31402 -i :31403
```

Kill ghost Docker proxy processes:

```bash
sudo kill -9 $(sudo lsof -i :31401 -i :31402 -i :31403 | grep LISTEN | awk '{print $2}' | sort -u) 2>/dev/null
```

Clean Docker leftovers:

```bash
docker container prune -f
docker network prune -f
```

Restart:

```bash
cd ~/pi-node
docker compose up -d
```

---

### `Waiting for postgres to be available` loop

Common causes:

- IPv6 got re-enabled after reboot.
- PostgreSQL failed to start.
- DB config was changed inside container only and did not persist.

Fix:

```bash
cat /proc/sys/net/ipv6/conf/all/disable_ipv6
```

Expected:

```text
1
```

If not:

```bash
sudo sysctl -p
```

Then:

```bash
docker exec -it mainnet supervisorctl status
docker logs mainnet --tail=100
```

---

### Node shows `Up`, but no ports are listed

Cause: container still starting internally.

Fix:

Wait 60 seconds, then:

```bash
docker exec -it mainnet supervisorctl status
```

All should show:

```text
horizon       RUNNING
postgresql    RUNNING
stellar-core  RUNNING
```

Then test:

```bash
curl -s http://localhost:31401/ | python3 -m json.tool
```

---

### Mixed Content browser error

Cause: HTTPS dashboard is calling HTTP node.

Fix:

Use Nginx + SSL and change node URL to:

```text
https://node1.example.com
```

---

### CORS error with multiple `Access-Control-Allow-Origin` values

Cause: duplicate CORS headers from Nginx and Horizon.

Fix: remove CORS `add_header` lines from Nginx and let Horizon send CORS.

---

### `429 Too Many Requests`

Cause: Horizon rate limit still active.

Fix:

Set `PER_HOUR_RATE_LIMIT="0"` inside:

```text
/opt/stellar/horizon/etc/horizon.env
```

Restart Horizon:

```bash
supervisorctl restart horizon
```

---

## Security Notes

- Never commit `.env`.
- Never expose `NODE_PRIVATE_KEY`.
- Use strong PostgreSQL password.
- Restrict SSH login and use SSH keys.
- Use UFW and VPS provider firewall together.
- Use HTTPS for browser dashboards.
- Do not expose unnecessary ports.
- Keep server updated:

```bash
sudo apt update && sudo apt upgrade -y
```

Recommended `.gitignore`:

```gitignore
.env
data/
restart.log
*.log
```

---

## Maintenance Checklist

Daily:

```bash
docker ps
curl -s http://localhost:31401/ | python3 -m json.tool
```

Weekly:

```bash
docker logs mainnet --tail=200
df -h
free -h
crontab -l
```

Monthly:

```bash
sudo apt update && sudo apt upgrade -y
docker system df
```

After every VPS reboot:

```bash
cat /proc/sys/net/ipv6/conf/all/disable_ipv6
docker ps
docker exec -it mainnet supervisorctl status
curl -s http://localhost:31401/ | python3 -m json.tool
```

---

## Recommended Production Setup

For stable production use:

```text
User App / Dashboard
        ↓ HTTPS
https://node1.example.com
        ↓ Nginx reverse proxy
http://127.0.0.1:31401
        ↓ Docker container
Horizon + Stellar Core + PostgreSQL
```

Recommended features:

- Domain + SSL with Certbot.
- Cron healthcheck.
- Provider firewall + UFW.
- Swap enabled on low RAM servers.
- Persistent `/opt/stellar` mounted volume.
- Regular disk and log monitoring.
- No secrets committed to Git.

---

## License

Private/internal documentation. Use responsibly and adapt to your own VPS, domain, and infrastructure.
