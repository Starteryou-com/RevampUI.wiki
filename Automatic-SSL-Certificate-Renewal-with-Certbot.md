# Automatic SSL Certificate Renewal with Certbot

## Overview

Let's Encrypt provides free SSL/TLS certificates, which are essential for securing web traffic. These certificates need to be renewed regularly (typically every 90 days). Certbot automates the process of obtaining and renewing these certificates.

## Prerequisites

1. **Server Requirements:**
   - A Linux-based server (e.g., Ubuntu, CentOS).
   - Nginx or Apache web server installed.
   - Root or sudo access.

2. **Certbot Installation:**
   Ensure Certbot is installed on your server. You can install it using the package manager:

   ```bash
   # For Ubuntu/Debian
   sudo apt update
   sudo apt install certbot

   # For CentOS/RHEL
   sudo yum install certbot
   ```

## Step 1: Obtain Your SSL Certificate

If you haven’t obtained your SSL certificate yet, run the following command:

```bash
sudo certbot --nginx -d starteryou.com -d www.starteryou.com
```

Replace `--nginx` with `--apache` if you're using Apache. This command will configure your web server automatically.

## Step 2: Verify Existing Automatic Renewal

### Check for Cron Job

1. Open the root user's crontab:

   ```bash
   sudo crontab -l
   ```

2. Look for an entry that resembles the following:

   ```bash
   0 */12 * * * certbot renew --quiet
   ```

### Check for Systemd Timer

For systems using systemd, check if the timer is active:

```bash
sudo systemctl list-timers
```

Look for `certbot.timer` in the list.

## Step 3: Set Up Automatic Renewal

If no automatic renewal is found, set it up using one of the following methods:

### Option A: Using a Cron Job

1. Open the root user's crontab:

   ```bash
   sudo crontab -e
   ```

2. Add the following line to schedule daily renewal at midnight:

   ```bash
   0 0 * * * /usr/bin/certbot renew --quiet
   ```

### Option B: Using a Systemd Timer

1. Create a new timer file for Certbot:

   ```bash
   sudo nano /etc/systemd/system/certbot.timer
   ```

2. Add the following content:

   ```ini
   [Unit]
   Description=Certbot timer

   [Timer]
   OnCalendar=*-*-* *:00:00
   Persistent=true

   [Install]
   WantedBy=timers.target
   ```

3. Create the corresponding service file:

   ```bash
   sudo nano /etc/systemd/system/certbot.service
   ```

4. Add the following content:

   ```ini
   [Unit]
   Description=Certbot

   [Service]
   Type=oneshot
   ExecStart=/usr/bin/certbot renew --quiet
   ```

5. Enable and start the timer:

   ```bash
   sudo systemctl enable certbot.timer
   sudo systemctl start certbot.timer
   ```

## Step 4: Testing Automatic Renewal

To test the renewal process without actually renewing the certificate, run:

```bash
sudo certbot renew --dry-run
```

This command simulates the renewal process and helps identify potential issues.

## Conclusion

With these steps completed, your SSL certificate from Let's Encrypt should now renew automatically, ensuring continued security for your web traffic. For additional information and troubleshooting, refer to the [Certbot documentation](https://certbot.eff.org/docs/).