# Installing Docker Compose on Amazon Linux 2023

## Prerequisites

- Amazon Linux 2023 instance
- Docker installed on your system

## Installation Steps

1. **Update Your Package Manager**:
   Ensure that your package manager has the latest package information.

   ```bash
   sudo yum update -y
   ```

2. **Download the Docker Compose Binary**:
   Use the following command to download the latest version of Docker Compose:

   ```bash
   sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
   ```

3. **Make the Binary Executable**:
   Set the correct permissions to make the Docker Compose binary executable:

   ```bash
   sudo chmod +x /usr/local/bin/docker-compose
   ```

4. **Verify the Installation**:
   Check if Docker Compose is correctly installed by running:

   ```bash
   docker-compose --version
   ```

## Notes

- Ensure that you have Docker installed and running on your Amazon Linux 2023 instance to use Docker Compose effectively.
- You can check the [Docker Compose releases page](https://github.com/docker/compose/releases) for the latest version if needed.
