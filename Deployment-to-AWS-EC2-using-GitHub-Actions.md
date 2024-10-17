# Deployment to AWS EC2 using GitHub Actions

## Overview

This document outlines the process of deploying a Node.js application to an AWS EC2 instance using GitHub Actions for continuous integration and continuous deployment (CI/CD). The workflow includes building the application, managing Docker containers, and ensuring that any existing services do not conflict with the deployment.

## Workflow Steps

1. **Triggering the Workflow**:
   - The workflow is triggered on pushes to the `main` branch.

2. **Job Configuration**:
   - The deployment runs on an `ubuntu-latest` environment.

3. **Checkout Code**:
   - The code is checked out from the repository using the `actions/checkout@v2` action.

4. **Set Up Node.js**:
   - Node.js version 16 is set up using the `actions/setup-node@v2` action.

5. **Install Dependencies**:
   - Dependencies for the application are installed using `npm install`, executed within the specified working directory.

6. **Build the Application**:
   - The application is built using `npm run build`.

7. **Prepare SSH Key**:
   - An SSH key is prepared for accessing the EC2 instance securely. The SSH key is stored in GitHub Secrets and added to the SSH configuration.

8. **Deploy to AWS EC2 via SSH**:
   - The deployment process is executed via SSH. The steps include:
     - Navigating to the project directory on the EC2 instance.
     - Cleaning up old Docker images and volumes using `docker system prune -a --volumes -f`.
     - Stopping and removing any existing Docker container with the name `starteryou-ui-dev-container` if it exists.
     - Checking if Nginx is running on port 8080, and stopping it to avoid conflicts.
     - Building a new Docker image from the Dockerfile located in the project directory.
     - Running the new Docker container, exposing port 8080.
     - Checking if the new container is running, and logging its output if it fails to start.

## Final GitHub Actions YAML Configuration

```yaml
name: Deploy to AWS EC2

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16' # Adjust to your Node.js version

    - name: Install dependencies
      working-directory: Starteryou # Update this if your path is different
      run: npm install

    - name: Build the app
      working-directory: Starteryou # Update this if your path is different
      run: npm run build

    - name: Prepare SSH key
      run: |
        mkdir -p ~/.ssh
        echo "${{ secrets.EC2_SSH_KEY }}" > ~/.ssh/id_rsa
        chmod 600 ~/.ssh/id_rsa
        ssh-keyscan -H ${{ secrets.EC2_IP }} >> ~/.ssh/known_hosts

    - name: Deploy to AWS EC2 via SSH
      run: |
        ssh -v -o StrictHostKeyChecking=no ec2-user@${{ secrets.EC2_IP }} << 'EOF'
          cd /home/ec2-user/RevampUI/Starteryou # Navigate to the project directory on EC2

          # Clean up old Docker images and volumes
          docker system prune -a --volumes -f

          # Check if the old container exists and stop/remove it
          if [ "$(docker ps -q -f name=starteryou-ui-dev-container)" ]; then
              echo "Stopping existing container..."
              docker stop starteryou-ui-dev-container
          fi

          if [ "$(docker ps -aq -f name=starteryou-ui-dev-container)" ]; then
              echo "Removing existing container..."
              docker rm starteryou-ui-dev-container
          fi

          # Check if Nginx is running and using port 8080, then stop it
          if sudo lsof -i :8080; then
              echo "Nginx is running on port 8080. Stopping Nginx..."
              sudo systemctl stop nginx
          else
              echo "No service is using port 8080."
          fi

          # Build the new Docker image
          docker build -t starteryou-ui-dev . -f /home/ec2-user/RevampUI/Starteryou/Dockerfile

          # Run the new Docker image
          docker run -d -p 8080:8080 --name starteryou-ui-dev-container starteryou-ui-dev

          # Check if the container is running
          if [ "$(docker ps -q -f name=starteryou-ui-dev-container)" ]; then
              echo "Container is running."
          else
              echo "Container failed to start. Checking logs..."
              docker logs starteryou-ui-dev-container
              exit 1 # Exit with error if the container is not running
          fi
        EOF
```

## Conclusion

The above GitHub Actions configuration automates the deployment of a Node.js application to an AWS EC2 instance, ensuring that any existing containers or services do not interfere with the deployment process. This CI/CD approach simplifies application updates, enhances deployment efficiency, and minimizes downtime.