## Setting Passwords for Different Users in an EC2 Instance

### Overview
This guide provides step-by-step instructions to set passwords for multiple users on an Amazon EC2 instance. The process includes creating new users, assigning passwords, enabling password authentication, and allowing optional sudo access.

### Prerequisites
- You must have access to your EC2 instance via SSH using a key pair.
- You need `sudo` privileges on the instance.

### Steps

#### 1. Connect to the EC2 Instance
To begin, connect to your EC2 instance via SSH:

```bash
ssh -i path-to-your-key.pem ec2-user@your-ec2-public-ip
```

#### 2. Add a New User
Create a new user using the `adduser` command. Replace `newuser` with the desired username.

```bash
sudo adduser newuser
```

#### 3. Set a Password for the User
Assign a password to the newly created user:

```bash
sudo passwd newuser
```

Enter the password when prompted and confirm it.

#### 4. Grant Sudo Access (Optional)
To give the user administrative privileges, add them to the `sudo` group:

```bash
sudo usermod -aG sudo newuser
```

#### 5. Enable Password Authentication
By default, EC2 instances use SSH key-based authentication. To enable password-based authentication:

1. Open the SSH configuration file:
   ```bash
   sudo nano /etc/ssh/sshd_config
   ```

2. Locate the following line and change it to `yes`:
   ```bash
   PasswordAuthentication yes
   ```

3. Save the file and exit.

#### 6. Restart the SSH Service
Restart the SSH service to apply the changes:

```bash
sudo systemctl restart sshd
```

#### 7. Test User Login
You can now test logging in as the new user using their password:

```bash
ssh newuser@your-ec2-public-ip
```

---

### Notes
- If the SSH key authentication is still enabled, password authentication might not work unless you disable the key-only restriction.
- For security purposes, it is recommended to use SSH keys whenever possible and restrict password authentication.

