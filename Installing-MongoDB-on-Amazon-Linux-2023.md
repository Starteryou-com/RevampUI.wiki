# Installing MongoDB on Amazon Linux 2023

This guide provides step-by-step instructions for installing MongoDB on Amazon Linux 2023.

## Prerequisites

- An EC2 instance running Amazon Linux 2023.
- Access to the terminal with `sudo` privileges.

## Installation Steps

### 1. Remove Previous MongoDB Repository Configuration

If you have previously added a MongoDB repository, you may need to remove it:

```bash
sudo rm -f /etc/yum.repos.d/mongodb-org-4.4.repo
```

### 2. Add the MongoDB Repository

Create a new repository file for MongoDB 6.0, which is compatible with Amazon Linux 2023:

```bash
sudo tee /etc/yum.repos.d/mongodb-org-6.0.repo <<EOF
[mongodb-org-6.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/9/mongodb-org/6.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-6.0.asc
EOF
```

### 3. Install MongoDB

Now, install MongoDB using the following command:

```bash
sudo yum install -y mongodb-org
```

### 4. Install OpenSSL

Ensure that OpenSSL and its development libraries are installed:

```bash
sudo yum install -y openssl openssl-devel
```

### 5. Start and Enable MongoDB Service

After installation, start the MongoDB service and enable it to run on boot:

```bash
sudo systemctl start mongod
sudo systemctl enable mongod
```

### 6. Check MongoDB Status

Verify that MongoDB is running correctly:

```bash
sudo systemctl status mongod
```

## Troubleshooting

If you encounter issues during the installation, check the following:

- Ensure your EC2 instance has internet access to download packages.
- Verify that the repository file was created correctly.
- Review any error messages for guidance.

## Conclusion

Following these steps will successfully install MongoDB on your Amazon Linux 2023 instance.