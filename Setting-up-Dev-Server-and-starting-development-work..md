## Development Server Setup Guide

**URL:** http://54.196.202.145:8080/

### Objective:
This guide explains how to build, run, and manage the **StarterYou UI Development Server** using Docker on port 8080.

---

### 1. **Pre-requisites:**
   - Ensure Docker is installed on your server.
   - The security group for your EC2 instance (or the server's firewall) must allow inbound traffic on port **8080** for HTTP access.
   - Access to the server via SSH.

---

### 2. **Steps for Setting Up the Development Environment:**

#### Step 1: SSH into your server
Connect to your server via SSH. Use the following command (assuming you're using an EC2 instance and have the correct `.pem` file for access):

```bash
ssh -i path_to_your_pem_file.pem ec2-user@54.196.202.145
```

#### Step 2: Navigate to Your Project Directory
Ensure you're in the correct directory that contains your `Dockerfile`:

```bash
cd /path/to/starteryou-ui
```

#### Step 3: Build the Docker Image
Build the Docker image using the `docker build` command. This command will create a Docker image called `starteryou-ui-dev` from the contents of your `Dockerfile`.

```bash
docker build -t starteryou-ui-dev .
```

> **Explanation**:  
> The `-t` flag allows you to tag the image with a meaningful name (`starteryou-ui-dev`).

#### Step 4: Run the Docker Container
Once the Docker image has been built successfully, run the container and expose it on port **8080**:

```bash
docker run -d -p 8080:8080 --name starteryou-ui-dev-container starteryou-ui-dev
```

> **Explanation**:  
> The `-d` flag runs the container in detached mode (in the background).  
> The `-p 8080:8080` option maps port **8080** of the container to port **8080** of the host machine (your server).  
> The `--name` option gives the running container a meaningful name (`starteryou-ui-dev-container`).

#### Step 5: Verify the Container is Running
Use the `docker ps` command to verify that your container is running properly:

```bash
docker ps
```

You should see an output similar to this:

```bash
CONTAINER ID   IMAGE                COMMAND                  CREATED        STATUS        PORTS                    NAMES
c3fb2e4a3e2a   starteryou-ui-dev    "nginx -g 'daemon of…"   5 seconds ago  Up 5 seconds  0.0.0.0:8080->8080/tcp   starteryou-ui-dev-container
```

#### Step 6: Access the Development Server
Once the container is running, you can access your development server by going to the following URL in your browser:

```
http://54.196.202.145:8080/
```

---

### 3. **Additional Docker Commands:**

#### Stopping the Container:
If you want to stop the running container:

```bash
docker stop starteryou-ui-dev-container
```

#### Restarting the Container:
If you need to restart the container after stopping it:

```bash
docker start starteryou-ui-dev-container
```

#### Removing the Container:
If you want to delete the container entirely (after stopping it):

```bash
docker rm starteryou-ui-dev-container
```

#### Rebuilding the Image:
If you made changes to your code and want to rebuild the Docker image:

```bash
docker build -t starteryou-ui-dev .
```

#### Removing the Image:
If you want to remove the Docker image entirely:

```bash
docker rmi starteryou-ui-dev
```

---

### 4. **Troubleshooting:**

#### Checking Logs:
If you encounter any issues, you can check the logs of the running container:

```bash
docker logs starteryou-ui-dev-container
```

#### Checking Docker Status:
If Docker isn't running correctly, you can check the status of Docker:

```bash
sudo systemctl status docker
```

If it's inactive, start it:

```bash
sudo systemctl start docker
```

---

### 5. **Updating Security Group (for EC2):**

Make sure your EC2 security group allows inbound traffic on port **8080**:

1. Navigate to **EC2 Dashboard** > **Security Groups**.
2. Select the relevant **Security Group** attached to your instance.
3. Click **Edit Inbound Rules**.
4. Add a rule:
   - Type: **HTTP**
   - Protocol: **TCP**
   - Port Range: **8080**
   - Source: **0.0.0.0/0** (or specify your IP range).