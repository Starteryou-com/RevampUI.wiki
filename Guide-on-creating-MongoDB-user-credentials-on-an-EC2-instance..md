### MongoDB User Credential Creation on EC2

This guide walks you through creating MongoDB user credentials on an EC2 instance.

---

#### Prerequisites
1. **MongoDB Installed**: Ensure MongoDB is already installed and running on the EC2 instance.
2. **EC2 Access**: You should have SSH access to the EC2 instance with a PEM key or relevant authentication.

---

#### Steps

1. **SSH into the EC2 Instance**
   - Open your terminal and connect to your EC2 instance using SSH:
     ```bash
     ssh -i your-key.pem ec2-user@your-ec2-public-dns
     ```

2. **Access the MongoDB Shell**
   - Start the MongoDB shell by entering the command below. If authentication is required, include the necessary credentials.
     ```bash
     mongosh
     ```

3. **Switch to the `admin` Database**
   - Once inside the MongoDB shell, switch to the `admin` database. This is recommended for managing users:
     ```javascript
     use admin
     ```

4. **Create a New User**
   - Run the following command to create a new user with a username, password, and access roles. Customize the values as needed:
     ```javascript
     db.createUser({
       user: "your_username",
       pwd: "your_password",
       roles: [
         { role: "readWrite", db: "your_database" }
       ]
     })
     ```
   - **Explanation**:
     - `user`: Specifies the desired username.
     - `pwd`: Sets the password for the user.
     - `roles`: Defines the user’s access roles. `readWrite` provides read and write access on the specified database (`your_database`).

5. **Enable MongoDB Authentication (Optional but Recommended)**
   - To secure MongoDB, enable authentication in the MongoDB configuration file. This step is essential if it’s not already configured:
     - Open the configuration file:
       ```bash
       sudo nano /etc/mongod.conf
       ```
     - Add the following lines under the `security` section to enable authorization:
       ```yaml
       security:
         authorization: enabled
       ```
     - Save and exit the file.

6. **Restart the MongoDB Service**
   - Restart MongoDB to apply authentication settings:
     ```bash
     sudo systemctl restart mongod
     ```

7. **Verify User Credentials**
   - Use the new credentials to log in and confirm access:
     ```bash
     mongo -u your_username -p your_password --authenticationDatabase your_database
     ```

---

#### Summary

By following these steps, you’ll have created a MongoDB user with custom credentials and access permissions on your EC2 instance. Optional steps include enabling authentication to enhance security.

