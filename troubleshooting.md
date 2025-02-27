# Troubleshooting Guide

## Common Issues and Solutions

1. **SSH Connection Problems**
   - **Issue**: Cannot connect to servers via SSH
   - **Solutions**:
     - Check security group allows SSH (port 22)
     - Verify key permissions (chmod 400 for key.pem, chmod 600 for id_rsa)
     - Confirm correct IP addresses in inventory
   - **Verification**: `ssh -i ~/.ssh/id_rsa -v ubuntu@<instance-ip>` (verbose mode shows more details)

2. **MongoDB Connection Issues**
   - **Issue**: Application cannot connect to database
   - **Solutions**:
     - Verify MongoDB is running: `systemctl status mongod`
     - Check MongoDB configuration: `cat /etc/mongod.conf`
     - Confirm security group allows port 27017
     - Ensure proper bindIp setting (0.0.0.0 to accept all connections)
   - **Verification**: `telnet <db_instance_ip> 27017` from the app server

3. **Node.js App Problems**
   - **Issue**: Application doesn't start or crashes
   - **Solutions**:
     - Check PM2 logs: `pm2 logs`
     - Verify Node.js version: `node --version`
     - Check environment variables: `env | grep DB_HOST`
     - Ensure application dependencies are installed: `cd /repo/app && npm list`
   - **Verification**: `pm2 status` to check if the app is running

4. **Ansible Playbook Failures**
   - **Issue**: Playbook execution fails
   - **Solutions**:
     - Run with `-v` flag for more verbose output: `ansible-playbook -v deploy_all.yml`
     - Check syntax: `ansible-playbook --syntax-check deploy_all.yml`
     - Run in check mode first: `ansible-playbook --check deploy_all.yml`
   - **Verification**: Check each task's output for specific errors

## Best Practices

1. **Security**
   - Use specific CIDR blocks for SSH access, not 0.0.0.0/0 (anywhere)
   - Implement MongoDB authentication
   - Keep security group rules minimal
   - Use SSH keys instead of passwords
   - Regularly update system packages

2. **Maintenance**
   - Regularly update Node.js and MongoDB
   - Monitor PM2 processes
   - Backup MongoDB data
   - Version control your infrastructure code
   - Use clear naming conventions for EC2 instances and security groups

3. **Scalability**
   - Use dynamic inventory
   - Implement load balancing
   - Consider containerization
   - Create reusable roles for common tasks
   - Test playbooks in development before deploying to production

[Back to README](README.md)
