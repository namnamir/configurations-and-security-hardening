# Self-Hosted Vaultwarden (Dual-Stack IPv4/IPv6 Primary + Standby + Cloudflare R2 Backups)

A lightweight, zero-lockout team password manager deployment using **Vaultwarden** + **Caddy** (automatic Let's Encrypt HTTPS) on a dual-stack **IPv4 + IPv6** primary VPS, hardened with **Cloudflare Zero Trust, Dual-Stack Origin IP Lockdown & SMTP**, backed up with **automated integrity verification and GFS tiered retention** to both an **on-premises Proxmox standby VM** and **Cloudflare R2**, with zero-port-forwarding failover and failback via **Cloudflare Tunnel**.

---

## Architecture Overview

* **Primary Node (`example.com`):** Dual-stack Cloud VPS (1–2 vCPU, 1–2 GB RAM, IPv4 + IPv6) running Docker, Vaultwarden, and Caddy behind Cloudflare Proxy (`Full (strict)` TLS). Origin ports `80`/`443` are restricted exclusively to Cloudflare IPv4 & IPv6 ranges.
* **Email Delivery:** Outbound transactional SMTP via **Cloudflare Email Service** (`smtp.mx.cloudflare.net:465`).
* **3-Tier Verified Backup Strategy (GFS Retention):**
  1. **Primary VPS Staging:** Consistent online SQLite snapshots (`sqlite3 .backup`) created every 6 hours.
  2. **On-Premises Standby Server (Proxmox VM):** Pulls snapshots over SSH (`rsync`), runs automated `PRAGMA integrity_check` and archive verification, keeps **7 days** of local archives, and pings a dead-man's-switch heartbeat URL.
  3. **Cloudflare R2 Off-Site Cloud Storage:** Uploads verified archives into tiered **Daily (14d)**, **Weekly (90d)**, and **Monthly (365d)** folders so storage never balloons.
* **Instant Failover & Failback:** If the Primary VPS goes offline, the Standby Proxmox VM starts behind a pre-configured **Cloudflare Tunnel** (supports IPv4 & IPv6 automatically) without opening ports `80`/`443` on your local router.

---

## Phase 1: Dual-Stack DNS & Primary VPS Preparation

1. **Configure Dual-Stack DNS (IPv4 + IPv6):**
   * Create an **A record** pointing `example.com` to `<PRIMARY_VPS_IPV4>`.
   * Create an **AAAA record** pointing `example.com` to `<PRIMARY_VPS_IPV6>`.
   * *(Leave both records as **DNS Only / Grey Cloud** until Caddy obtains the initial Let's Encrypt certificate, then switch both to **Proxied / Orange Cloud**.)*
2. **Verify IPv6 Connectivity on Primary VPS:**
   ```bash
   ip -6 addr show scope global
   ping6 -c 2 cloudflare.com
   ```
3. **Install Dependencies (Primary VPS):**
   * **Debian / Ubuntu:**
     ```bash
     apt update && apt install -y curl sqlite3 rsync ufw unattended-upgrades
     dpkg-reconfigure -plow unattended-upgrades
     curl -fsSL https://docker.com | sh
     systemctl enable --now docker
     ```
   * **Alpine Linux:**
     ```sh
     sed -i '/community/s/^#//' /etc/apk/repositories
     apk update && apk add docker docker-cli-compose openssl sqlite rsync
     rc-update add docker default && service docker start
     ```
4. **Enable IPv6 in UFW & Harden SSH (Debian / Ubuntu):**
   * Ensure `IPV6=yes` is set in `/etc/default/ufw`:
     ```bash
     sed -i 's/^IPV6=.*/IPV6=yes/' /etc/default/ufw
     ```
   * Disable password SSH logins (`PasswordAuthentication no` in `/etc/ssh/sshd_config`) and reload SSH (`systemctl reload ssh` or `service sshd reload`).

---

## Phase 2: Deploy Vaultwarden + Caddy on Primary VPS

1. **Create the project directory and generate `docker-compose.yml`:**
   *(Docker binds `0.0.0.0:80/443` and `[::]:80/443` automatically on dual-stack hosts so Caddy answers both IPv4 and IPv6 requests.)*
   ```bash
   mkdir -p /opt/vaultwarden && cd /opt/vaultwarden
   ADMIN_TOKEN=\$(openssl rand -hex 24)
   echo "SAVE THIS ADMIN TOKEN: \$ADMIN_TOKEN"

   cat << EOF > /opt/vaultwarden/docker-compose.yml
   services:
     vaultwarden:
       image: vaultwarden/server:latest
       container_name: vaultwarden
       restart: unless-stopped
       environment:
         DOMAIN: "https://example.com"
         SIGNUPS_ALLOWED: "false"
         INVITATIONS_ALLOWED: "true"
         SHOW_PASSWORD_HINT: "false"
         IP_HEADER: "CF-Connecting-IP"
         ADMIN_TOKEN: "\$ADMIN_TOKEN"
       volumes:
         - ./vw-data:/data
       logging:
         driver: "json-file"
         options:
           max-size: "10m"
           max-file: "3"

     caddy:
       image: caddy:2-alpine
       container_name: caddy
       restart: unless-stopped
       ports:
         - "80:80"
         - "443:443"
       volumes:
         - ./Caddyfile:/etc/caddy/Caddyfile:ro
         - ./caddy-data:/data
         - ./caddy-config:/config
       logging:
         driver: "json-file"
         options:
           max-size: "10m"
           max-file: "3"
   EOF
   ```

2. **Create `Caddyfile`:**
   ```bash
   cat << 'EOF' > /opt/vaultwarden/Caddyfile
   example.com {
     encode gzip
     reverse_proxy vaultwarden:80 {
       header_up X-Real-IP {http.request.header.CF-Connecting-IP}
     }
   }
   EOF
   ```

3. **Open Temporary Ports `80`/`443` & Launch Stack:**
   ```bash
   ufw allow 22/tcp
   ufw allow 80/tcp
   ufw allow 443/tcp
   ufw --force enable

   cd /opt/vaultwarden && docker compose up -d
   ```
   Confirm `https://example.com` loads over both IPv4 and IPv6 (`curl -4I https://example.com` and `curl -6I https://example.com`), then switch both the **A** and **AAAA** records in Cloudflare DNS to **Proxied (Orange Cloud)**.

---

## Phase 3: Cloudflare Security Hardening (IPv4 + IPv6) & Outbound SMTP

### 1. Cloudflare TLS & WAF Settings
* **SSL/TLS > Overview:** Set encryption mode to **Full (strict)**.
* **SSL/TLS > Edge Certificates:** Enable **Always Use HTTPS**, **Automatic HTTPS Rewrites**, and set **Minimum TLS Version** to **TLS 1.2**.
* **Network:** Ensure **IPv6 Compatibility** is toggled **On**.
* **Security > WAF > Rate Limiting:** Add a rule matching `(http.request.uri.path contains "/identity/connect/token")` to rate-limit brute-force login attempts (max 10 requests per minute per IP).
* **Bot Fight Mode:** Keep disabled or exempt `/api/*` and `/identity/*` so mobile and browser clients are not challenged.

### 2. Lock Down Origin VPS Firewall to Cloudflare IPv4 & IPv6 Ranges Only
Prevent bots from bypassing Cloudflare WAF by hitting `<PRIMARY_VPS_IPV4>` or `<PRIMARY_VPS_IPV6>` directly on ports `80`/`443` (run on Debian/Ubuntu with `ufw`):
```bash
ufw --force reset
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp

for ip in (curl -fsSL https://cloudflare.com) (curl -fsSL https://cloudflare.com); do
  ufw allow proto tcp from "\$ip" to any port 80,443
done

ufw --force enable
ufw status numbered
```

### 3. Protect `/admin` With Cloudflare Zero Trust Access
Do **not** gate the root domain (`example.com*`) behind Cloudflare Access, as official Bitwarden mobile/desktop clients require direct API access:
1. Open **Cloudflare Zero Trust > Access > Applications > Add an application > Self-hosted**.
2. Set **Application domain** to `example.com` and **Path** to `admin`.
3. Add an **Allow** policy restricting access strictly to your admin email address(es).

### 4. Configure Outbound SMTP via Cloudflare Email Service
*(Note: Workers Free plan restricts sending to verified destination addresses; sending to arbitrary external team addresses requires the Workers Paid plan.)*
1. In **Cloudflare Dashboard > Compute (Workers) > Email Service > Email Sending**, click **Onboard Domain** and select `example.com` to auto-configure SPF, DKIM, DMARC, and bounce records.
2. Create an API token under **My Profile > API Tokens** with **`Account` -> `Email Sending` -> `Edit`** permission.
3. Log into `https://example.com` -> **Settings > SMTP Email Settings**:
   * **Enable SMTP:** `true`
   * **Host:** `smtp.mx.cloudflare.net`
   * **Security:** `Force TLS` (Implicit TLS)
   * **Port:** `465`
   * **From Address:** `vaultwarden@example.com`
   * **Username:** `api_token`
   * **Password:** `<CLOUDFLARE_EMAIL_API_TOKEN>`
   * **Auth Mechanism:** `Plain` (or `Login`)
4. Save and send a test email to verify delivery.

---

## Phase 4: Initial Account, Team Governance & Migration

1. **Register the First Admin Account:**
   * Temporarily enable signups:
     ```bash
     sed -i 's/SIGNUPS_ALLOWED: "false"/SIGNUPS_ALLOWED: "true"/' /opt/vaultwarden/docker-compose.yml
     docker compose -f /opt/vaultwarden/docker-compose.yml up -d vaultwarden
     ```
   * Browse to `https://example.com`, create the primary admin account, and immediately lock signups again:
     ```bash
     sed -i 's/SIGNUPS_ALLOWED: "true"/SIGNUPS_ALLOWED: "false"/' /opt/vaultwarden/docker-compose.yml
     docker compose -f /opt/vaultwarden/docker-compose.yml up -d vaultwarden
     ```
2. **Enable Two-Step Login (2FA) & Emergency Access:**
   * Go to **Account settings > Security > Two-step login** -> enable **Authenticator App** (save the recovery code offline) and register FIDO2 hardware keys under **Passkey / FIDO2 WebAuthn**.
   * Under **Account settings > Emergency Access**, designate a trusted co-founder or partner with a **7-day waiting period** as a safeguard against Master Password loss.
3. **Create Organization, Policies & Shared Collections:**
   * Click **`+ New organization`** in the left sidebar -> open the Organization **Admin Console**.
   * Under **Settings > Policies**, enable **Two-step Login Required** and **Master Password Complexity** (minimum 14 characters) for all team members.
   * Create **Collections** (e.g., *Infrastructure*, *Finance*, *Operations*) -> invite members under **Members**.
   * After a teammate registers and accepts their invite, click the three-dots menu next to their name and click **Confirm** to complete encryption key exchange.
4. **Import Existing Vault Data:**
   * Export your previous password manager as **JSON** (preserves folders and TOTP 2FA secrets), import via **Tools > Import**, verify TOTP codes, and permanently delete the plaintext export file.
5. **Connect Clients & Monitoring:**
   * Install official **Bitwarden** apps (iOS, Android, Desktop, Browser) -> select **Self-hosted** on the login screen -> enter `https://example.com` -> log in.
   * Monitor `https://example.com` every 60 seconds with **Uptime Kuma** (or an external dual-stack monitor) for downtime and TLS certificate expiry alerts.

---

## Phase 5: 3-Tier Verified Backup Strategy (GFS Retention)

### Tier 1: Hot SQLite Snapshots on the Primary VPS
Create `/usr/local/bin/vw-snapshot.sh` on the **Primary VPS**:

```bash
cat << 'EOF' > /usr/local/bin/vw-snapshot.sh
#!/bin/sh
set -eu

STAGE_DIR="/opt/vw-snapshot"
mkdir -p "\$STAGE_DIR"

# Consistent online SQLite backup
sqlite3 /opt/vaultwarden/vw-data/db.sqlite3 ".backup '\$STAGE_DIR/db.sqlite3'"

# Copy keys, config, and attachments
cp -a /opt/vaultwarden/vw-data/rsa_key* "\$STAGE_DIR/" 2>/dev/null || true
cp -a /opt/vaultwarden/vw-data/config.json "\$STAGE_DIR/" 2>/dev/null || true
if [ -d /opt/vaultwarden/vw-data/attachments ]; then
  rsync -a --delete /opt/vaultwarden/vw-data/attachments/ "\$STAGE_DIR/attachments/"
fi
EOF

chmod +x /usr/local/bin/vw-snapshot.sh
```

Schedule every 6 hours on the **Primary VPS** (`crontab -e`):
```cron
0 */6 * * * /usr/local/bin/vw-snapshot.sh
```

---

### Tier 2: Cloudflare R2 Off-Site Bucket Setup
1. In **Cloudflare Dashboard > R2 Object Storage**, create a private bucket named `vaultwarden-backups`.
2. Go to **R2 > Manage R2 API Tokens > Create API Token** with **Object Read & Write** permissions for `vaultwarden-backups`.
3. Copy the **Access Key ID**, **Secret Access Key**, and **S3 Endpoint** (`https://<CLOUDFLARE_ACCOUNT_ID>.r2.cloudflarestorage.com`).

---

### Tier 3: Local Standby Server (Proxmox VM) + Verified GFS R2 Sync
On your **Local Standby Server** (e.g., Alpine Linux or Debian VM on Proxmox — works over IPv4 or IPv6):

1. **Install Dependencies (`sqlite`, `rclone`, `rsync`, `curl`, `openssh-client`):**
   * **Alpine Linux:**
     ```sh
     apk add sqlite rclone rsync curl openssh-client
     ```
   * **Debian / Ubuntu:**
     ```bash
     apt update && apt install -y sqlite3 rclone rsync curl openssh-client
     ```

2. **Configure `rclone` for Cloudflare R2:**
   ```bash
   mkdir -p ~/.config/rclone
   cat << 'EOF' > ~/.config/rclone/rclone.conf
   [r2]
   type = s3
   provider = Cloudflare
   access_key_id = <R2_ACCESS_KEY_ID>
   secret_access_key = <R2_SECRET_ACCESS_KEY>
   endpoint = https://<CLOUDFLARE_ACCOUNT_ID>.r2.cloudflarestorage.com
   acl = private
   EOF
   chmod 600 ~/.config/rclone/rclone.conf
   ```

3. **Authorize Passwordless SSH to Primary VPS:**
   *(Use `<PRIMARY_VPS_IPV4>` or `[<PRIMARY_VPS_IPV6>]` — set `PRIMARY_HOST` consistently in the sync script below.)*
   ```bash
   ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
   ssh-copy-id root@<PRIMARY_VPS_IP>
   ```

4. **Pre-Stage Standby Vaultwarden + Cloudflare Tunnel (`cloudflared`):**
   * In **Cloudflare Zero Trust > Networks > Tunnels**, create a tunnel named `vaultwarden-standby`, copy `<CLOUDFLARE_TUNNEL_TOKEN>`, and route `example.com` -> `http://vaultwarden:80`.
   * Create `/opt/vaultwarden/docker-compose.yml` on the **Standby Server**:
     ```bash
     mkdir -p /opt/vaultwarden/vw-data

     cat << 'EOF' > /opt/vaultwarden/docker-compose.yml
     services:
       vaultwarden:
         image: vaultwarden/server:latest
         container_name: vaultwarden
         restart: unless-stopped
         environment:
           DOMAIN: "https://example.com"
           SIGNUPS_ALLOWED: "false"
           INVITATIONS_ALLOWED: "true"
           SHOW_PASSWORD_HINT: "false"
           IP_HEADER: "CF-Connecting-IP"
           ADMIN_TOKEN: "<SAME_ADMIN_TOKEN_AS_PRIMARY>"
         volumes:
           - ./vw-data:/data
         logging:
           driver: "json-file"
           options:
             max-size: "10m"
             max-file: "3"

       cloudflared:
         image: cloudflare/cloudflared:latest
         container_name: cloudflared
         restart: unless-stopped
         command: tunnel --no-autoupdate --edge-ip-version auto run --token <CLOUDFLARE_TUNNEL_TOKEN>
         logging:
           driver: "json-file"
           options:
             max-size: "10m"
             max-file: "3"
     EOF
     ```
     *(Note: `--edge-ip-version auto` lets `cloudflared` connect over both IPv4 and IPv6. Pre-pull images with `cd /opt/vaultwarden && docker compose pull`, then leave containers stopped until failover.)*

5. **Create Verified GFS Backup Script (`/usr/local/bin/vw-pull-backup.sh`):**
   * Edit `PRIMARY_HOST` (set to `<PRIMARY_VPS_IPV4>` or `[<PRIMARY_VPS_IPV6>]` for `rsync`) and `HEALTHCHECK_URL` before running:
   ```bash
   cat << 'EOF' > /usr/local/bin/vw-pull-backup.sh
   #!/bin/sh
   set -eu

   PRIMARY_HOST="<PRIMARY_VPS_IP>"
   HEALTHCHECK_URL="<OPTIONAL_HEALTHCHECKS_PING_URL>"
   LOCAL_ARCHIVE_DIR="/opt/vw-archives"
   LIVE_STANDBY_DATA="/opt/vaultwarden/vw-data"
   DATE=\$(date +%Y-%m-%d_%H%M)
   DAY_OF_WEEK=\$(date +%u) # 7 = Sunday
   DAY_OF_MONTH=\$(date +%d)
   ARCHIVE_FILE="\(LOCAL_ARCHIVE_DIR/vw-backup-\)DATE.tar.gz"

   mkdir -p "\(LOCAL_ARCHIVE_DIR" "\)LIVE_STANDBY_DATA"

   # 1. Pull latest snapshot from Primary VPS into local hot-standby data folder
   rsync -az --delete "root@\({PRIMARY_HOST}:/opt/vw-snapshot/" "\)LIVE_STANDBY_DATA/"

   # 2. Verify SQLite database integrity before archiving
   INTEGRITY=(sqlite3 "LIVE_STANDBY_DATA/db.sqlite3" "PRAGMA integrity_check;")
   if [ "\$INTEGRITY" != "ok" ]; then
     echo "ERROR: SQLite integrity check failed (\$INTEGRITY)" >&2
     exit 1
   fi

   # 3. Create compressed local archive & verify critical files exist inside
   tar -czf "\(ARCHIVE_FILE" -C "\)LIVE_STANDBY_DATA" .
   tar -tzf "\$ARCHIVE_FILE" | grep -q "db.sqlite3"
   tar -tzf "\$ARCHIVE_FILE" | grep -q "rsa_key.pem"

   # 4. Local retention: keep last 7 days on Proxmox VM
   find "\$LOCAL_ARCHIVE_DIR" -type f -name "*.tar.gz" -mtime +7 -delete

   # 5. Off-site GFS retention on Cloudflare R2
   rclone copy "\$ARCHIVE_FILE" r2:vaultwarden-backups/daily/
   rclone delete --min-age 14d r2:vaultwarden-backups/daily/

   if [ "\$DAY_OF_WEEK" = "7" ]; then
     rclone copy "\$ARCHIVE_FILE" r2:vaultwarden-backups/weekly/
     rclone delete --min-age 90d r2:vaultwarden-backups/weekly/
   fi

   if [ "\$DAY_OF_MONTH" = "01" ]; then
     rclone copy "\$ARCHIVE_FILE" r2:vaultwarden-backups/monthly/
     rclone delete --min-age 365d r2:vaultwarden-backups/monthly/
   fi

   # 6. Ping dead-man's-switch monitor on success
   if [ -n "\(HEALTHCHECK_URL" ] && [ "\)HEALTHCHECK_URL" != "<OPTIONAL_HEALTHCHECKS_PING_URL>" ]; then
     curl -fsS -m 10 --retry 3 "\$HEALTHCHECK_URL" >/dev/null
   fi
   EOF

   chmod +x /usr/local/bin/vw-pull-backup.sh
   ```

6. **Test & Schedule Every 6 Hours (`crontab -e` on Local Standby Server):**
   ```sh
   # Run manually once to verify SQLite check, local archive, and R2 upload
   /usr/local/bin/vw-pull-backup.sh
   ls -lh /opt/vw-archives/
   rclone ls r2:vaultwarden-backups/daily/
   ```
   Add to `crontab -e` (15 minutes after every Primary VPS snapshot):
   ```cron
   15 */6 * * * /usr/local/bin/vw-pull-backup.sh
   ```
   *(On Alpine Linux, ensure `crond` is active: `rc-update add crond default && service crond start`. Also schedule nightly Proxmox VM snapshots on the Standby VM.)*

---

## Phase 6: Disaster Recovery — Failover & Failback Runbook

### A. Failover (Primary VPS -> Local Standby Server)
If the **Primary VPS** becomes unreachable:
1. **Pause the backup pull job on the Standby Server** (prevents an empty/broken source from overwriting local data):
   ```bash
   crontab -l | sed 's|^15 \*/6|#15 */6|' | crontab -
   ```
2. **Start Vaultwarden + Cloudflare Tunnel on the Standby Server:**
   ```bash
   cd /opt/vaultwarden && docker compose up -d
   ```
3. **Switch DNS to the Cloudflare Tunnel (Covers Both IPv4 & IPv6 Automatically):**
   * In Cloudflare DNS, delete both the `<PRIMARY_VPS_IPV4>` **A record** and `<PRIMARY_VPS_IPV6>` **AAAA record** for `example.com`, and create a single **Proxied CNAME** record pointing `example.com` -> `<TUNNEL_ID>.cfargotunnel.com`.
4. **Verify Access:**
   * Within ~60 seconds, all Bitwarden web, desktop, browser, and mobile apps reconnect automatically over IPv4 and IPv6 with zero port forwarding.

### B. Failback (Local Standby Server -> Recovered Primary VPS)
Once the **Primary VPS** is healthy again and you want to move traffic back without losing any passwords added during failover:
1. **Create a clean SQLite snapshot on the Standby Server:**
   ```bash
   sqlite3 /opt/vaultwarden/vw-data/db.sqlite3 ".backup '/tmp/failback-db.sqlite3'"
   ```
2. **Stop Vaultwarden on the Primary VPS:**
   ```bash
   ssh root@<PRIMARY_VPS_IP> "cd /opt/vaultwarden && docker compose stop vaultwarden"
   ```
3. **Sync Standby data back to the Primary VPS:**
   ```bash
   rsync -az --exclude 'db.sqlite3*' /opt/vaultwarden/vw-data/ root@<PRIMARY_VPS_IP>:/opt/vaultwarden/vw-data/
   scp /tmp/failback-db.sqlite3 root@<PRIMARY_VPS_IP>:/opt/vaultwarden/vw-data/db.sqlite3
   rm -f /tmp/failback-db.sqlite3
   ```
4. **Start Primary VPS & Switch Dual-Stack DNS Back:**
   * Start Vaultwarden on the Primary VPS (`ssh root@<PRIMARY_VPS_IP> "cd /opt/vaultwarden && docker compose start vaultwarden"`).
   * In Cloudflare DNS, delete the `cfargotunnel.com` CNAME and restore both the **Proxied A record** (`<PRIMARY_VPS_IPV4>`) and **Proxied AAAA record** (`<PRIMARY_VPS_IPV6>`).
5. **Return Standby Server to Passive Mode:**
   ```bash
   cd /opt/vaultwarden && docker compose down
   crontab -l | sed 's|^#15 \*/6|15 */6|' | crontab -
   ```

### C. Full Bare-Metal Restore From Cloudflare R2
If both servers are lost simultaneously:
1. Provision a fresh dual-stack server with Docker and `rclone`, download the latest archive from `r2:vaultwarden-backups/daily/`, extract into `/opt/vaultwarden/vw-data/`, and run `docker compose up -d`.

---

## Maintenance & Quarterly Drills

* **Update Containers Cleanly:**
  ```bash
  cd /opt/vaultwarden && docker compose pull && docker compose up -d && docker image prune -f
  ```
* **Quarterly Restore Drill:** Once every 3 months, start the Standby container on an isolated local port, verify you can unlock the vault with your Master Password, and review your printed offline **Break-Glass Recovery Sheet** (Vaultwarden Master Password, 2FA Recovery Code, Cloudflare login/recovery codes).
