# DevOps Project 9: Ansible for 2-Tier App Deployment

## Overview

This project demonstrates how to use Infrastructure as Code (IaC) and Configuration Management to deploy a two-tier application on AWS. We use:
- Terraform for infrastructure provisioning
- Ansible for configuration management
- Node.js v20 for the application tier
- MongoDB v7.0 for the database tier

## Architecture

```mermaid
graph TB
    subgraph AWS_VPC["AWS VPC - 172.31.0.0/16"]
        subgraph "Infrastructure Provisioning"
            T[Terraform]-->|Creates|SG[Security Groups]
            T-->|Provisions|EC2s[EC2 Instances]
        end
        
        subgraph "Security Groups"
            SG-->|Inbound Rules|Rules[
                - SSH: 22 from specific IP
                - HTTP: 80 from anywhere
                - Node.js: 3000 from anywhere
                - MongoDB: 27017 from VPC
                - All outbound traffic allowed
            ]
        end
        
        subgraph "Configuration Management"
            AC[Ansible Controller]-->|SSH|AN[App Node]
            AC-->|SSH|DN[DB Node]
            
            subgraph "Controller Components"
                AC---INV[inventory.yml]
                AC---CFG[ansible.cfg]
                AC---PB[Playbooks]
            end
            
            subgraph "App Node"
                AN---NJS[Node.js v20]
                AN---PM2[PM2 Process Manager]
            end
            
            subgraph "DB Node"
                DN---MDB[MongoDB 7.0]
            end
        end
        
        NJS-->|Port 3000|MDB
        Internet-->|HTTP/3000|NJS
    end

    classDef aws fill:#ff9900,stroke:#232f3e,stroke-width:2px
    classDef security fill:#ff0000,stroke:#232f3e,stroke-width:2px
    classDef ansible fill:#1A1918,stroke:#232f3e,stroke-width:2px
    classDef app fill:#68b723,stroke:#232f3e,stroke-width:2px
    classDef db fill:#0066ff,stroke:#232f3e,stroke-width:2px
    
    class AWS_VPC aws
    class SG,Rules security
    class AC,INV,CFG,PB ansible
    class AN,NJS,PM2 app
    class DN,MDB db
```


## Day 1: Infrastructure and App Node Setup

### 1. Infrastructure Provisioning with Terraform

#### EC2 Instance Creation
```hcl
# main.tf
provider "aws" {
  region = "eu-west-1"
}

data "aws_vpc" "default" {
  default = true
}

resource "aws_instance" "app_instance" {
  ami                         = var.instance_ami_id  # Ubuntu 22.04 LTS
  key_name                    = var.ssh_key_name
  instance_type               = var.instance_type    # t3.micro
  associate_public_ip_address = var.enable_public_ip
  vpc_security_group_ids      = [aws_security_group.app_sg.id]

  tags = {
    Name = var.app_instance_name
  }
}

resource "aws_instance" "db_instance" {
  ami                         = var.instance_ami_id
  key_name                    = var.ssh_key_name
  instance_type               = var.instance_type
  associate_public_ip_address = var.enable_public_ip
  vpc_security_group_ids      = [aws_security_group.app_sg.id]

  tags = {
    Name = var.db_instance_name
  }
}
```

#### Security Group Configuration
```hcl
# security-group.tf
resource "aws_security_group" "app_sg" {
  name        = var.security_group_name
  vpc_id      = data.aws_vpc.default.id

  # SSH access from specific IP
  ingress {
    description = "Allow SSH from specific IP"
    from_port   = 22
    to_port     = 22
    protocol    = var.protocol
    cidr_blocks = [var.ssh_allowed_cidr]
  }

  # Internal SSH within VPC
  ingress {
    description = "Allow internal SSH"
    from_port   = 22
    to_port     = 22
    protocol    = var.protocol
    cidr_blocks = ["172.31.0.0/16"]
  }

  # HTTP access
  ingress {
    description = "Allow HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = var.protocol
    cidr_blocks = [var.public_access_cidr]
  }

  # Node.js app access
  ingress {
    description = "Allow inbound Node.js traffic"
    from_port   = 3000
    to_port     = 3000
    protocol    = var.protocol
    cidr_blocks = [var.public_access_cidr]
  }

  # MongoDB access
  ingress {
    description = "Allow MongoDB traffic"
    from_port   = 27017
    to_port     = 27017
    protocol    = var.protocol
    cidr_blocks = [var.public_access_cidr]
  }

  # All outbound traffic
  egress {
    description = "Allow all outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [var.public_access_cidr]
  }
}
```

### 2. Ansible Controller Setup

#### Install Ansible
```bash
# Update package list
sudo apt update

# Install dependencies
sudo apt install -y software-properties-common

# Add Ansible repository
sudo add-apt-repository --yes --update ppa:ansible/ansible

# Install Ansible
sudo apt install -y ansible
```

#### Configure SSH Access
```bash
# Create SSH directory
mkdir -p ~/.ssh

# Set proper permissions
chmod 700 ~/.ssh

# Copy and secure private key
cp /path/to/your-key.pem ~/.ssh/
chmod 400 ~/.ssh/your-key.pem
```

#### Configure Inventory
```yaml
# inventory.yml
all:
  children:
    web:
      hosts:
        ec2-app-vm:
          ansible_host: 172.31.49.242
          ansible_user: ubuntu
          ansible_ssh_private_key_file: ~/.ssh/id_rsa
    db:
      hosts:
        ec2-db-vm:
          ansible_host: 172.31.57.64
          ansible_user: ubuntu
          ansible_ssh_private_key_file: ~/.ssh/id_rsa
```

### 3. App Node Configuration

#### Node.js Installation Playbook
```yaml
# install_nodejs.yml
---
- name: Install Node.js and PM2
  hosts: web
  become: true
  
  tasks:
    - name: Install Node.js
      apt:
        name: 
          - nodejs
          - npm
        state: present
        update_cache: yes
        
    - name: Install PM2 globally
      npm:
        name: pm2
        global: yes
```

#### App Deployment Playbook
```yaml
# deploy_app.yml
---
- name: Deploy Node.js Application
  hosts: web
  become: true
  
  tasks:
    - name: Copy app files
      synchronize:
        src: ~/app/
        dest: /home/ubuntu/app
      become: false
      
    - name: Install app dependencies
      npm:
        path: /home/ubuntu/app
        state: present
      become: false
      
    - name: Start app with PM2
      shell: cd /home/ubuntu/app && pm2 start app.js
      become: false
```

## Day 2: Database Node Setup and Integration

### 1. MongoDB Installation

#### MongoDB Installation Playbook
```yaml
# install_mongodb.yml
---
- name: Install MongoDB
  hosts: db
  become: true
  
  tasks:
    - name: Import MongoDB public key
      apt_key:
        url: https://www.mongodb.org/static/pgp/server-7.0.asc
        state: present
        
    - name: Add MongoDB repository
      apt_repository:
        repo: deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse
        state: present
        filename: mongodb-org-7.0
        
    - name: Install MongoDB
      apt:
        name: mongodb-org
        state: present
        update_cache: yes
```

#### MongoDB Configuration Playbook
```yaml
# configure_mongodb.yml
---
- name: Configure MongoDB
  hosts: db
  become: true
  
  tasks:
    - name: Configure MongoDB to accept connections
      lineinfile:
        path: /etc/mongod.conf
        regexp: '  bindIp: 127.0.0.1'
        line: '  bindIp: 0.0.0.0'
        backrefs: yes
      
    - name: Start and enable MongoDB
      service:
        name: mongod
        state: started
        enabled: yes
```

### 2. Complete Deployment Playbook

```yaml
# deploy_all.yml
---
- name: Configure MongoDB
  hosts: db
  become: true
  
  tasks:
    - name: Import MongoDB public key
      apt_key:
        url: https://www.mongodb.org/static/pgp/server-7.0.asc
        state: present
        
    - name: Add MongoDB repository
      apt_repository:
        repo: deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse
        state: present
        filename: mongodb-org-7.0
        
    - name: Install MongoDB
      apt:
        name: mongodb-org
        state: present
        update_cache: yes
        
    - name: Configure MongoDB to accept connections
      lineinfile:
        path: /etc/mongod.conf
        regexp: '  bindIp: 127.0.0.1'
        line: '  bindIp: 0.0.0.0'
        backrefs: yes
      
    - name: Start and enable MongoDB
      service:
        name: mongod
        state: started
        enabled: yes

- name: Deploy Node.js Application
  hosts: web
  become: true
  
  vars:
    db_host: "{{ hostvars[groups['db'][0]]['ansible_host'] }}"
  
  tasks:
    - name: Install Node.js
      apt:
        name: 
          - nodejs
          - npm
        state: present
        update_cache: yes
        
    - name: Install PM2 globally
      npm:
        name: pm2
        global: yes
        
    - name: Copy app files
      synchronize:
        src: ~/app/
        dest: /home/ubuntu/app
      become: false
      
    - name: Install app dependencies
      npm:
        path: /home/ubuntu/app
        state: present
      become: false
      
    - name: Start app with PM2 and DB connection
      shell: cd /home/ubuntu/app && DB_HOST={{ db_host }} pm2 start app.js
      become: false
```

## Implementation Steps

### Day 1

1. **Create Infrastructure**
   ```bash
   cd /path/to/terraform
   terraform init
   terraform plan
   terraform apply
   ```

2. **Setup Ansible Controller**
   ```bash
   # Install Ansible
   sudo apt update
   sudo apt install -y ansible
   
   # Configure SSH
   chmod 400 ~/.ssh/your-key.pem
   ```

3. **Test Connectivity**
   ```bash
   # Test SSH access
   ssh -i ~/.ssh/your-key.pem ubuntu@app-node-ip
   ssh -i ~/.ssh/your-key.pem ubuntu@db-node-ip
   
   # Test Ansible connectivity
   ansible all -m ping
   ```

4. **Deploy App Node**
   ```bash
   # Install Node.js
   ansible-playbook install_nodejs.yml
   
   # Deploy app
   ansible-playbook deploy_app.yml
   ```

### Day 2

1. **Deploy Database**
   ```bash
   # Install and configure MongoDB
   ansible-playbook install_mongodb.yml
   ansible-playbook configure_mongodb.yml
   ```

2. **Complete Deployment**
   ```bash
   # Deploy everything
   ansible-playbook deploy_all.yml
   ```

3. **Verify Deployment**
   ```bash
   # Check MongoDB status
   ansible db -m shell -a "systemctl status mongod" --become
   
   # Check Node.js app
   ansible web -m shell -a "pm2 status" --become
   
   # Test application
   curl http://app-node-ip:3000
   curl http://app-node-ip:3000/posts
   ```

## Troubleshooting Guide

### Common Issues and Solutions

1. **SSH Connection Problems**
   - Check security group allows SSH (port 22)
   - Verify key permissions (chmod 400)
   - Confirm correct IP addresses in inventory

2. **MongoDB Connection Issues**
   - Verify MongoDB is running: `systemctl status mongod`
   - Check MongoDB configuration: `cat /etc/mongod.conf`
   - Confirm security group allows port 27017

3. **Node.js App Problems**
   - Check PM2 logs: `pm2 logs`
   - Verify Node.js version: `node --version`
   - Check environment variables: `env | grep DB_HOST`

### Best Practices

1. **Security**
   - Use specific CIDR blocks for SSH access
   - Implement MongoDB authentication
   - Keep security group rules minimal

2. **Maintenance**
   - Regularly update Node.js and MongoDB
   - Monitor PM2 processes
   - Backup MongoDB data

3. **Scalability**
   - Use dynamic inventory
   - Implement load balancing
   - Consider containerization

## Learning Outcomes

1. **Infrastructure as Code**
   - Terraform for AWS resource management
   - Security group configuration
   - Network setup

2. **Configuration Management**
   - Ansible playbook development
   - Inventory management
   - Multi-tier application deployment

3. **Best Practices**
   - Security considerations
   - Environment configuration
   - Application deployment strategies
