# SSH Tunneling for MongoDB Access

## Overview
SSH tunneling (also known as SSH port forwarding) allows secure connections to services over the SSH protocol. This is particularly useful for accessing databases like MongoDB securely without exposing them to the public internet. This document outlines the steps to set up SSH tunneling for MongoDB access.

## Benefits
- **Secure Data Transfer**: Encrypts data in transit, protecting it from eavesdropping.
- **Limited Exposure**: Restricts access to the database, allowing only authenticated users to connect.
- **Firewall-Friendly**: Avoids the need to open additional ports on the firewall.

## Prerequisites
- An AWS EC2 instance with MongoDB installed.
- SSH access to the EC2 instance (with an associated key pair).
- MongoDB running on the instance, typically listening on port **27017**.
- Public IP address of the EC2 instance.

## Steps to Set Up SSH Tunneling

### 1. Configure AWS Security Group
- **Close Public Access to MongoDB**: 
  - Edit the inbound rules of your AWS Security Group to remove any rules that allow access to port 27017 from all IPs (`0.0.0.0/0`).
  - Ensure that port 22 (SSH) is open for your team’s IP addresses.

### 2. Create the SSH Tunnel
- Open a terminal on your local machine.
- Use the following command to create the SSH tunnel:
  ```bash
  ssh -i /path/to/your-ssh-key.pem -L 27017:localhost:27017 ec2-user@<Public-IP>
  ```
  Replace the placeholders:
  - `/path/to/your-ssh-key.pem`: Path to your SSH private key.
  - `ec2-user`: Your instance’s SSH username (e.g., `ubuntu` for Ubuntu instances).
  - `<Public-IP>`: The public IP of your EC2 instance (e.g., `54.196.202.145`).

### 3. Connect to MongoDB
- With the SSH tunnel established, connect to MongoDB using the following command:
  ```bash
  mongo --host 127.0.0.1 --port 27017
  ```
- This command connects to the local port that forwards traffic to MongoDB on the remote server.

### 4. Verify the Connection
- Ensure that the MongoDB connection is successful through the tunnel.
- Optionally, test that MongoDB is not accessible directly via the public IP by attempting to connect directly to `54.196.202.145:27017`.

## Additional Tips
- **Persistent Tunnels**: Consider using `autossh` to maintain a persistent SSH tunnel.
- **Automate SSH Connections**: Create scripts to simplify the SSH tunnel setup for team members.
- **Security Best Practices**: Regularly update your SSH keys, enforce strong password policies, and educate team members about security risks.

## Conclusion
SSH tunneling provides a secure method for accessing MongoDB without exposing it to the internet. By following the steps outlined above, you can ensure that only authenticated users can connect to the database, enhancing your overall security posture.

--- 

Feel free to modify or expand any sections to better fit your team’s needs!