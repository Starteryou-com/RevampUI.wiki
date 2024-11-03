# Uninstalling MongoDB on Amazon Linux

This guide provides step-by-step instructions to uninstall MongoDB from an Amazon Linux instance, specifically Amazon Linux 2.

## Steps to Uninstall MongoDB

### 1. Stop the MongoDB Service
Before uninstalling MongoDB, stop the service if it is currently running:

```bash
sudo systemctl stop mongod
```

### 2. Remove MongoDB Packages
To uninstall MongoDB packages, execute the following command:

```bash
sudo yum remove mongodb-org*
```

This command will remove all packages related to MongoDB.

### 3. Remove Data and Log Directories
If you want to delete the database files and log files, remove the default data and log directories where MongoDB stores its information. By default, MongoDB data is stored in `/var/lib/mongo` and logs in `/var/log/mongo`:

```bash
sudo rm -r /var/lib/mongo
sudo rm -r /var/log/mongo
```

### 4. Remove MongoDB Repository (Optional)
If you added the MongoDB repository to your system, you may want to remove it. The repository file can usually be found in `/etc/yum.repos.d/`. To remove it, execute:

```bash
sudo rm /etc/yum.repos.d/mongodb-org-*.repo
```

### 5. Clean Up YUM Cache (Optional)
You can clean up the YUM cache to remove any cached package files:

```bash
sudo yum clean all
```

## Conclusion
After completing these steps, MongoDB will be fully uninstalled from your Amazon Linux instance. If you have specific configurations or data you wish to keep, ensure to back them up before removing the directories.

For further assistance or questions, feel free to ask!

---

You can copy and paste this formatted wiki entry into your preferred wiki platform or documentation tool. If you need any modifications or additional sections, let me know!