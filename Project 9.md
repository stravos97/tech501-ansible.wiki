# DevOps Project: Ansible for 2-Tier App Deployment
## A Beginner-Friendly Guide

## Overview

This project demonstrates how to use Infrastructure as Code (IaC) and Configuration Management to deploy a two-tier application on AWS. We use:
- **Terraform** for infrastructure provisioning (creating virtual servers and security rules)
- **Ansible** for configuration management (installing and configuring software)
- **Node.js v20** for the application tier (the website/app users interact with)
- **MongoDB v7.0** for the database tier (where data is stored)

### What This Means

This is a guide to automatically set up a complete web application with:
- **Two-tier application**: An application split into two main parts - the front-end (what users interact with) and the back-end (where data is stored)
- **Infrastructure as Code (IaC)**: Writing code to automatically set up computers and networks instead of doing it manually
- **Configuration Management**: Automating the setup and maintenance of software on computers

Think of it as a recipe for creating a fully functioning website that stores data, but instead of doing everything manually, special tools do most of the work automatically.

## Architecture

```mermaid
graph TB
 subgraph AWS_VPC["AWS Cloud Environment (VPC)"]
 subgraph "Infrastructure Provisioning"
 T[Terraform]-->|Creates|SG[Security Groups]
 T-->|Provisions|EC2s[EC2 Instances]
 end
 
 subgraph "Security Rules"
 SG-->|Inbound|SSH["SSH: 22<br>From: Specific IP"]
 SG-->|Inbound|HTTP["HTTP: 80<br>From: Anywhere"]
 SG-->|Inbound|NodeJS["Node.js: 3000<br>From: Anywhere"]
 SG-->|Inbound|MongoDB["MongoDB: 27017<br>From: VPC Only"]
 SG-->|Outbound|ALL["All Traffic<br>To: Anywhere"]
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
 NJS-->|Connects to|MDB
 Internet-->|Accesses|NJS
 end
 classDef terraform fill:#7B42BC,stroke:#333,stroke-width:1px,color:white
 classDef security fill:#FF6B6B,stroke:#333,stroke-width:1px,color:white
 classDef ansible fill:#5DADE2,stroke:#333,stroke-width:1px,color:white
 classDef app fill:#58D68D,stroke:#333,stroke-width:1px,color:white
 classDef db fill:#F4D03F,stroke:#333,stroke-width:1px,color:black
 classDef aws fill:#FF9900,stroke:#333,stroke-width:1px,color:black
 class T terraform
 class SG,SSH,HTTP,NodeJS,MongoDB,ALL security
 class AC,INV,CFG,PB ansible
 class AN,NJS,PM2 app
 class DN,MDB db
 class AWS_VPC aws
```

### Architecture Explained

This diagram shows our AWS cloud infrastructure components and their relationships.

#### 1. AWS Cloud Environment (Yellow)

- Virtual Private Cloud (VPC) providing isolated network environment
- Secure foundation for all infrastructure components

#### 2. Infrastructure Provisioning with Terraform (Purple)

- Defines and creates infrastructure as code
- Automatically provisions EC2 instances and security groups
- Ensures consistency across environments

#### 3. Security Groups and Rules (Red)

- Configured access controls:
  - SSH (22): Specific IPs only
  - HTTP (80) & Node.js (3000): Public access
  - MongoDB (27017): VPC internal only
  - All outbound traffic allowed

#### 4. Ansible Configuration Management (Blue)

- Orchestrates server configuration via SSH
- Uses inventory files and playbooks to automate setup
- Separates infrastructure (what) from configuration (how)

#### 5. Application Node (Green)

- Runs Node.js v20 for application logic
- Uses PM2 for process management and reliability
- Handles user requests and application business logic

#### 6. Database Node (Yellow)

- MongoDB 7.0 for data persistence
- Document-oriented database for flexible data storage
- Accessible only from within the VPC

#### 7. Data Flow

- Internet users connect to App Node (port 3000)
- App Node communicates with Database Node (port 27017)
- Ansible Controller maintains both nodes via SSH

#### 8. The Flow of Operations

1. **Infrastructure Creation**: Terraform code executes to provision EC2 instances and configure security groups in AWS
2. **Initial Access**: Ansible Controller connects to newly created servers via SSH
3. **App Node Setup**: Ansible installs Node.js, PM2, and deploys application code
4. **Database Setup**: Ansible installs and configures MongoDB on the DB Node
5. **Service Startup**: Application services start and establish database connection
6. **Runtime Operation**: Users connect to the application, which reads/writes data to MongoDB
7. **Ongoing Management**: Ansible handles configuration updates and maintenance tasks

---
## Key Concepts

Before diving into the implementation, let's understand some key concepts:

### Infrastructure as Code (IaC)
- **What it is**: Writing code to create and manage computer infrastructure
- **Traditional way**: Manually clicking through web interfaces to create servers
- **IaC way**: Writing code that automatically creates servers with exact specifications
- **Benefits**: Reproducibility, version control, consistency, and automation

### Configuration Management
- **What it is**: Automating the setup and maintenance of software on computers
- **Traditional way**: Manually installing software and editing configuration files
- **Modern way**: Using tools like Ansible to automatically install and configure software
- **Benefits**: Consistency, scalability, and reduced human error

### Two-Tier Architecture
- **What it is**: Separating an application into two main parts
- **Application tier**: Handles user interactions and business logic
- **Database tier**: Stores and manages data
- **Benefits**: Better security, easier maintenance, and improved performance

### What is Ansible?
Ansible is an open-source automation tool that:
- Uses SSH for server communication
- Requires no agents on target machines
- Uses YAML for configuration files
- Follows a declarative approach
- Is idempotent (safe to run multiple times)

#### Industry Usage
Companies using Ansible include:
- NASA
- Red Hat
- Siemens
- Cisco
- Twitter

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

#### Code Explanation

This Terraform code creates our virtual computers in AWS. Let's break it down line by line:

1. `provider "aws" { region = "eu-west-1" }`:
   - This tells Terraform we're using AWS
   - We're creating our resources in the EU West (Ireland) region

2. `data "aws_vpc" "default" { default = true }`:
   - A VPC is a private network in AWS
   - This line finds the default VPC that comes with your AWS account

3. `resource "aws_instance" "app_instance" { ... }`:
   - This creates our first virtual computer (EC2 instance) for the application
   - Inside the curly braces are all the settings for this computer

4. Inside the app_instance settings:
   - `ami`: The operating system image (Ubuntu 22.04)
   - `key_name`: The SSH key used to securely connect to the instance
   - `instance_type`: The size/power of the computer (t3.micro is small and inexpensive)
   - `associate_public_ip_address`: Gives the computer a public IP address so we can access it
   - `vpc_security_group_ids`: Applies our security rules to this computer
   - `tags`: Gives the computer a name for easy identification

5. `resource "aws_instance" "db_instance" { ... }`:
   - This creates our second virtual computer for the database
   - It has the same settings as the app instance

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

#### Security Group Explanation

This code creates a virtual firewall (security group) that controls who can access our computers. Think of it like setting up security guards with specific instructions:

1. `resource "aws_security_group" "app_sg" { ... }`:
   - Creates a security group named according to var.security_group_name
   - Applies it to our default VPC

2. Each `ingress` block is a rule that allows incoming traffic:
   - `from_port` and `to_port`: The range of ports to allow (when they're the same, it's just that specific port)
   - `protocol`: The type of connection (tcp is the most common)
   - `cidr_blocks`: The IP addresses allowed to connect (in CIDR notation)

3. The specific rules are:
   - **SSH access (port 22)**: Allows remote command-line access from a specific IP address (var.ssh_allowed_cidr)
   - **Internal SSH**: Allows SSH connections between computers within our VPC (172.31.0.0/16)
   - **HTTP access (port 80)**: Allows web traffic from anywhere (var.public_access_cidr is 0.0.0.0/0, which means "anywhere")
   - **Node.js access (port 3000)**: Allows access to our Node.js application from anywhere
   - **MongoDB access (port 27017)**: Allows access to our database from anywhere

4. The `egress` block allows outgoing traffic:
   - It allows all outgoing traffic to anywhere
   - `protocol = "-1"` means "all protocols"

**Security Note**: In a production environment, you would typically restrict MongoDB access to only come from your application servers, not from anywhere on the internet. This setup is simplified for learning purposes.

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

#### Ansible Installation Explained

These commands install Ansible on the controller machine. Let's break them down:

1. `sudo apt update`:
   - Updates the list of available software packages
   - Like checking for the latest catalog before shopping

2. `sudo apt install -y software-properties-common`:
   - Installs a package that helps manage software repositories
   - The `-y` flag automatically answers "yes" to any prompts

3. `sudo add-apt-repository --yes --update ppa:ansible/ansible`:
   - Adds the official Ansible repository to get the latest version
   - A repository is like a specialized software store
   - `ppa:ansible/ansible` is the address of the Ansible repository
   - `--yes --update` automatically confirms and updates the package list

4. `sudo apt install -y ansible`:
   - Installs Ansible itself
   - Again, `-y` automatically answers "yes" to any prompts

#### Configure SSH Access
```bash
# Create SSH directory
mkdir -p ~/.ssh

# Set proper permissions
chmod 700 ~/.ssh

# Copy and secure private key
cp /path/to/your-key.pem ~/.ssh/id_rsa
chmod 600 ~/.ssh/id_rsa
```

#### SSH Configuration Explained

These commands set up secure access to our target machines:

1. `mkdir -p ~/.ssh`:
   - Creates a directory for SSH keys if it doesn't exist
   - The `-p` flag creates parent directories if needed
   - `~/.ssh` is the standard location for SSH keys

2. `chmod 700 ~/.ssh`:
   - Sets permissions so only you can access this directory
   - `700` means read, write, and execute permissions for the owner only

3. `cp /path/to/your-key.pem ~/.ssh/id_rsa`:
   - Copies your private key to the SSH directory
   - This key is like a special password that lets you access your AWS instances

4. `chmod 600 ~/.ssh/id_rsa`:
   - Sets permissions so only you can read this key file
   - `600` means read and write permission for the owner only
   - This is a security requirement for SSH keys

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

#### Inventory Explained

The inventory file tells Ansible which machines to manage and how to connect to them:

1. `all:` - This is the top-level group that includes all machines

2. `children:` - This defines subgroups of machines

3. `web:` - This is a group for our web/application servers
   - `hosts:` - The machines in this group
   - `ec2-app-vm:` - A name we give to our application server
     - `ansible_host:` - The IP address of the server
     - `ansible_user:` - The username to use when connecting (ubuntu is the default for Ubuntu AWS instances)
     - `ansible_ssh_private_key_file:` - The path to the SSH key file

4. `db:` - This is a group for our database servers
   - Similar structure to the web group, but for our database server

### 3. Ad Hoc Commands

#### What are Ad Hoc Commands?
Ad hoc commands are one-line commands used for simple tasks, like checking system status or running quick updates.

#### Example Commands:
```bash
# Ping test
ansible web -m ping

# Get system info
ansible web -m setup

# Update packages
ansible web -m apt -a "update_cache=yes upgrade=yes" --become
```

#### Methods for Update/Upgrade:

1. **Command Module:**
```bash
ansible web -m command -a "apt update && apt upgrade -y" --become
```

2. **Shell Module:**
```bash
ansible web -m shell -a "apt update && apt upgrade -y" --become
```

3. **Apt Module (Best Practice):**
```bash
ansible web -m apt -a "update_cache=yes upgrade=yes" --become
```

### 4. App Node Configuration

#### Node.js Installation Playbook
```yaml
# install_nodejs.yml
---
- name: Install Node.js and PM2
  hosts: web
  become: true
  vars:
    nodejs_version: "20.x"
    nodejs_keyring: /usr/share/keyrings/nodesource.gpg
  
  tasks:
    - name: Add NodeSource repository
      apt_repository:
        repo: "deb [signed-by={{ nodejs_keyring }}] https://deb.nodesource.com/node_{{ nodejs_version }} {{ ansible_distribution_release }} main"
        state: present

    - name: Install Node.js
      apt:
        name: nodejs
        state: present
        update_cache: yes
        
    - name: Install PM2 globally
      npm:
        name: pm2
        global: yes
```

#### Node.js Playbook Explained

This Ansible playbook installs Node.js and PM2 on our application server:

1. `---` - This marks the start of a YAML file

2. `- name: Install Node.js and PM2` - This is the name of the play (a set of tasks)

3. `hosts: web` - This tells Ansible to run this play on all machines in the "web" group

4. `become: true` - This tells Ansible to use sudo (become a superuser) for these tasks

5. `vars:` - This defines variables to use in the playbook
   - `nodejs_version: "20.x"` - The version of Node.js to install
   - `nodejs_keyring: /usr/share/keyrings/nodesource.gpg` - The path to store the package signing key

6. `tasks:` - This begins the list of tasks to perform

7. First task:
   - `name: Add NodeSource repository` - A description of what this task does
   - `apt_repository:` - Use the apt_repository module
     - `repo:` - The repository to add (using variables for flexibility)
     - `state: present` - Ensure this repository is added

8. Second task:
   - `name: Install Node.js` - A description of what this task does
   - `apt:` - Use the apt module (for Ubuntu package management)
     - `name: nodejs` - The package to install
     - `state: present` - Ensure this package is installed
     - `update_cache: yes` - Update the package list before installing

9. Third task:
   - `name: Install PM2 globally` - A description of what this task does
   - `npm:` - Use the npm module (Node.js package manager)
     - `name: pm2` - The package to install
     - `global: yes` - Install it globally (available to all users)

This playbook is like giving instructions to a robot:
1. Add the official Node.js software repository
2. Install Node.js from that repository
3. Install PM2 globally using npm

#### App Deployment Playbook
```yaml
# deploy_app.yml
---
- name: Deploy Node.js Application
  hosts: web
  become: true
  
  tasks:
    - name: Clone application
      git:
        repo: https://github.com/stravos97/node-sparta-test-app.git
        dest: /repo
        
    - name: Install app dependencies
      npm:
        path: /repo/app
        state: present
      become: false
      
    - name: Start app with PM2
      shell: cd /repo/app && pm2 start app.js
      become: false
```

#### App Deployment Explained

This playbook deploys our Node.js application to the application server:

1. `- name: Deploy Node.js Application` - The name of the play

2. `hosts: web` - Run on all machines in the "web" group

3. `become: true` - Use sudo for these tasks (but note that some tasks override this)

4. First task:
   - `name: Clone application` - A description of what this task does
   - `git:` - Use the git module
     - `repo: https://github.com/stravos97/node-sparta-test-app.git` - The repository to clone
     - `dest: /repo` - The destination directory on the target

5. Second task:
   - `name: Install app dependencies` - A description of what this task does
   - `npm:` - Use the npm module
     - `path: /repo/app` - The directory containing package.json
     - `state: present` - Ensure dependencies are installed
   - `become: false` - Don't use sudo for this task

6. Third task:
   - `name: Start app with PM2` - A description of what this task does
   - `shell:` - Run a shell command
     - `cd /repo/app && pm2 start app.js` - Change to the app directory and start the app with PM2
   - `become: false` - Don't use sudo for this task

This playbook:
1. Clones the application code from a GitHub repository
2. Installs the application's dependencies using npm
3. Starts the application using PM2 (which keeps it running even if it crashes)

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
      ansible.builtin.shell: |
        curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
        gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
        --dearmor
      args:
        creates: /usr/share/keyrings/mongodb-server-7.0.gpg
        
    - name: Add MongoDB repository
      ansible.builtin.apt_repository:
        repo: "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu {{ ansible_distribution_release }}/mongodb-org/7.0 multiverse"
        state: present
        
    - name: Install MongoDB 7.0.6
      ansible.builtin.apt:
        name:
          - mongodb-org=7.0.6
          - mongodb-org-database=7.0.6
          - mongodb-org-server=7.0.6
        state: present
```

#### MongoDB Installation Explained

This playbook installs MongoDB on our database server:

1. `- name: Install MongoDB` - The name of the play

2. `hosts: db` - Run on all machines in the "db" group

3. `become: true` - Use sudo for these tasks

4. First task:
   - `name: Import MongoDB public key` - A description of what this task does
   - `ansible.builtin.shell:` - Run a shell command
     - The command downloads the MongoDB public key and converts it to the right format
     - `args: creates:` - Only run this command if the file doesn't exist yet

5. Second task:
   - `name: Add MongoDB repository` - A description of what this task does
   - `ansible.builtin.apt_repository:` - Use the apt_repository module (for managing APT repositories)
     - `repo:` - The repository to add, using the key we just imported
     - `state: present` - Ensure the repository is added

6. Third task:
   - `name: Install MongoDB 7.0.6` - A description of what this task does
   - `ansible.builtin.apt:` - Use the apt module
     - `name:` - A list of the specific MongoDB packages to install with exact versions
     - `state: present` - Ensure they're installed

This playbook:
1. Adds the MongoDB public key for secure package verification
2. Adds the official MongoDB repository to get the correct version
3. Installs specific versions of MongoDB packages from that repository

#### MongoDB Configuration Playbook
```yaml
# configure_mongodb.yml
---
- name: Configure MongoDB
  hosts: db
  become: true
  
  tasks:
    - name: Configure MongoDB to accept connections
      replace:
        path: /etc/mongod.conf
        regexp: 'bindIp: 127\.0\.0\.1'
        replace: "bindIp: 0.0.0.0"
      
    - name: Start and enable MongoDB
      systemd:
        name: mongod
        state: started
        enabled: yes
```

#### MongoDB Configuration Explained

This playbook configures MongoDB to accept connections from other servers:

1. `- name: Configure MongoDB` - The name of the play

2. `hosts: db` - Run on all machines in the "db" group

3. `become: true` - Use sudo for these tasks

4. First task:
   - `name: Configure MongoDB to accept connections` - A description of what this task does
   - `replace:` - Use the replace module (for replacing text in files with regex)
     - `path: /etc/mongod.conf` - The file to modify
     - `regexp: 'bindIp: 127\.0\.0\.1'` - The text pattern to find (MongoDB's default configuration)
     - `replace: "bindIp: 0.0.0.0"` - The text to replace it with

5. Second task:
   - `name: Start and enable MongoDB` - A description of what this task does
   - `systemd:` - Use the systemd module (for managing system services)
     - `name: mongod` - The service to manage
     - `state: started` - Ensure the service is running
     - `enabled: yes` - Ensure the service starts automatically on boot

This playbook:
1. Modifies the MongoDB configuration file to accept connections from any IP address
2. Starts the MongoDB service and configures it to start automatically when the server boots

By default, MongoDB only accepts connections from the same computer (127.0.0.1). We change this to 0.0.0.0 so it accepts connections from our application server.

### 2. Complete Deployment Playbook

```yaml
# prov-app-all.yml
---
# First play: Configure MongoDB
- name: Install and configure MongoDB
  hosts: db
  become: true
  tasks:
    - name: Import MongoDB public key
      ansible.builtin.shell: |
        curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
        gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
        --dearmor
      args:
        creates: /usr/share/keyrings/mongodb-server-7.0.gpg
        
    - name: Add MongoDB repository
      ansible.builtin.apt_repository:
        repo: "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu {{ ansible_distribution_release }}/mongodb-org/7.0 multiverse"
        state: present
        
    - name: Install MongoDB 7.0.6
      ansible.builtin.apt:
        name:
          - mongodb-org=7.0.6
          - mongodb-org-database=7.0.6
          - mongodb-org-server=7.0.6
        state: present
        
    - name: Update MongoDB bindIp
      replace:
        path: /etc/mongod.conf
        regexp: 'bindIp: 127\.0\.0\.1'
        replace: "bindIp: 0.0.0.0"

    - name: Start MongoDB
      systemd:
        name: mongod
        state: started
        enabled: yes

# Second play: Configure Application
- name: Deploy Node.js Application
  hosts: web
  become: true
  
  vars:
    nodejs_version: "20.x"
    nodejs_keyring: /usr/share/keyrings/nodesource.gpg
    db_host: "mongodb://{{ hostvars['ec2-db-vm']['ansible_host'] }}:27017/posts"
  
  tasks:
    - name: Add NodeSource repository
      apt_repository:
        repo: "deb [signed-by={{ nodejs_keyring }}] https://deb.nodesource.com/node_{{ nodejs_version }} {{ ansible_distribution_release }} main"
        state: present

    - name: Install Node.js
      apt:
        name: nodejs
        state: present
        update_cache: yes
        
    - name: Install PM2 globally
      npm:
        name: pm2
        global: yes
        
    - name: Clone application
      git:
        repo: https://github.com/stravos97/node-sparta-test-app.git
        dest: /repo
        
    - name: Install app dependencies
      npm:
        path: /repo/app
        state: present
      become: false
      
    - name: Start app with PM2 and DB connection
      shell: cd /repo/app && DB_HOST={{ db_host }} pm2 start app.js
      become: false
```

#### Complete Deployment Explained

This playbook combines all the previous steps into one file. It has two plays:

**First Play: Configure MongoDB**
- Targets the "db" group
- Installs and configures MongoDB
- Makes MongoDB accept connections from other computers
- Starts the MongoDB service

**Second Play: Deploy Node.js Application**
- Targets the "web" group
- Sets variables including a `db_host` that references the IP address of the database server
- Adds the Node.js repository
- Installs Node.js
- Installs PM2 globally
- Clones the application from GitHub
- Installs the application's dependencies
- Starts the application with PM2, passing the database server's IP address as an environment variable

The most interesting part is how it connects the two tiers:
```yaml
vars:
  db_host: "mongodb://{{ hostvars['ec2-db-vm']['ansible_host'] }}:27017/posts"
```

This line:
1. Gets the IP address of the database server (using Ansible's variable system)
2. Formats it as a MongoDB connection string
3. Specifies the database name (`posts`)

Then, when starting the application:
```yaml
shell: cd /repo/app && DB_HOST={{ db_host }} pm2 start app.js
```

It sets the `DB_HOST` environment variable to the database server's connection string, so the application knows where to find the database.

This single playbook automates the entire deployment process from start to finish, connecting all the pieces together.

## Step-by-Step Implementation Guide

### Day 1: Setting Up Infrastructure and App Node

#### Step 1: Create EC2 Instances

1. **Controller Instance:**
```bash
# Instance details
Name: tech501-yourname-ubuntu-2204-ansible-controller
Type: t3.micro
Image: Ubuntu 22.04 LTS
Security Group: Allow SSH (22)
```

2. **App Instance:**
```bash
# Instance details
Name: tech501-yourname-ubuntu-2204-ansible-target-node-app
Type: t3.micro
Image: Ubuntu 22.04 LTS
Security Group: Allow SSH (22), HTTP (80), Node.js (3000)
```

3. **Database Instance:**
```bash
# Instance details
Name: tech501-yourname-ubuntu-2204-ansible-node-db
Type: t3.micro
Image: Ubuntu 22.04 LTS
Security Group: Allow SSH (22), MongoDB (27017)
```

#### Step 2: Set Up the Ansible Controller

1. **SSH into the Controller**
   ```bash
   ssh -i ~/.ssh/your-key.pem ubuntu@<controller_public_ip>
   ```
   
   **What this does**: Connects to your controller instance
   
   **Expected output**: Welcome message from Ubuntu

2. **Install Ansible**
   ```bash
   sudo apt update
   sudo apt install -y software-properties-common
   sudo add-apt-repository --yes --update ppa:ansible/ansible
   sudo apt install -y ansible
   ```
   
   **What this does**: Installs Ansible on the controller
   
   **Expected output**: Success messages for each command

3. **Verify Ansible Installation**
   ```bash
   ansible --version
   ```
   
   **What this does**: Checks that Ansible is installed correctly
   
   **Expected output**: Ansible version information

#### Step 3: Configure SSH Access

1. **Create SSH Directory**
   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   ```
   
   **What this does**: Creates a secure directory for SSH keys
   
   **Expected output**: No output if successful

2. **Copy Your Private Key**
   
   You need to copy your private key to the controller. From your local machine:
   ```bash
   scp -i ~/.ssh/your-key.pem ~/.ssh/your-key.pem ubuntu@<controller_public_ip>:~/.ssh/id_rsa
   ```
   
   **What this does**: Copies your private key to the controller
   
   **Expected output**: Confirmation that the file was transferred

3. **Set Proper Permissions**
   
   Back on the controller:
   ```bash
   chmod 600 ~/.ssh/id_rsa
   ```
   
   **What this does**: Sets the correct permissions for the SSH key
   
   **Expected output**: No output if successful

#### Step 4: Create Ansible Configuration

1. **Create ansible.cfg**
   ```bash
   cat > ~/ansible.cfg << 'CONFIG'
   [defaults]
   inventory = hosts.yml
   remote_user = ubuntu
   private_key_file = ~/.ssh/id_rsa
   host_key_checking = False
   timeout = 30

   [ssh_connection]
   ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no
   CONFIG
   ```
   
   **What this does**: Creates a configuration file for Ansible
   
   **Expected output**: No output if successful

2. **Create Inventory File**
   ```bash
   cat > ~/hosts.yml << 'HOSTS'
   all:
     children:
       web:
         hosts:
           ec2-app-vm:
             ansible_host: <app_instance_private_ip>
             ansible_user: ubuntu
       db:
         hosts:
           ec2-db-vm:
             ansible_host: <db_instance_private_ip>
             ansible_user: ubuntu
   HOSTS
   ```
   
   **What this does**: Creates an inventory file that tells Ansible about your servers
   
   **Expected output**: No output if successful

3. **Test Connectivity**
   ```bash
   ansible all -m ping
   ```
   
   **What this does**: Tests if Ansible can connect to all servers
   
   **Expected output**: Success messages for each server

#### Step 5: Install Node.js on the App Server

1. **Create the Node.js Installation Playbook**
   ```bash
   cat > ~/install_nodejs.yml << 'PLAYBOOK'
   ---
   - name: Install Node.js and PM2
     hosts: web
     become: true
     vars:
       nodejs_version: "20.x"
       nodejs_keyring: /usr/share/keyrings/nodesource.gpg
     
     tasks:
       - name: Add NodeSource repository
         apt_repository:
           repo: "deb [signed-by={{ nodejs_keyring }}] https://deb.nodesource.com/node_{{ nodejs_version }} {{ ansible_distribution_release }} main"
           state: present

       - name: Install Node.js
         apt:
           name: nodejs
           state: present
           update_cache: yes
           
       - name: Install PM2 globally
         npm:
           name: pm2
           global: yes
   PLAYBOOK
   ```
   
   **What this does**: Creates a playbook to install Node.js and PM2
   
   **Expected output**: No output if successful

2. **Run the Node.js Installation Playbook**
   ```bash
   ansible-playbook install_nodejs.yml
   ```
   
   **What this does**: Runs the playbook to install Node.js and PM2 on the app server
   
   **Expected output**: Success messages for each task

#### Step 6: Deploy the Application

1. **Create the App Deployment Playbook**
   ```bash
   cat > ~/deploy_app.yml << 'PLAYBOOK'
   ---
   - name: Deploy Node.js Application
     hosts: web
     become: true
     
     tasks:
       - name: Clone application
         git:
           repo: https://github.com/stravos97/node-sparta-test-app.git
           dest: /repo
           
       - name: Install app dependencies
         npm:
           path: /repo/app
           state: present
         become: false
         
       - name: Start app with PM2
         shell: cd /repo/app && pm2 start app.js
         become: false
   PLAYBOOK
   ```
   
   **What this does**: Creates a playbook to deploy the application
   
   **Expected output**: No output if successful

2. **Run the App Deployment Playbook**
   ```bash
   ansible-playbook deploy_app.yml
   ```
   
   **What this does**: Deploys the application to the app server
   
   **Expected output**: Success messages for each task

3. **Test the Application**
   ```bash
   curl http://<app_instance_public_ip>:3000
   ```
   
   **What this does**: Tests if the application is running
   
   **Expected output**: Welcome message from the application

### Day 2: Setting Up the Database and Integration

#### Step 1: Install MongoDB on the Database Server

1. **Create the MongoDB Installation Playbook**
   ```bash
   cat > ~/install_mongodb.yml << 'PLAYBOOK'
   ---
   - name: Install MongoDB
     hosts: db
     become: true
     
     tasks:
       - name: Import MongoDB public key
         ansible.builtin.shell: |
           curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
           gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
           --dearmor
         args:
           creates: /usr/share/keyrings/mongodb-server-7.0.gpg
           
       - name: Add MongoDB repository
         ansible.builtin.apt_repository:
           repo: "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu {{ ansible_distribution_release }}/mongodb-org/7.0 multiverse"
           state: present
           
       - name: Install MongoDB 7.0.6
         ansible.builtin.apt:
           name:
             - mongodb-org=7.0.6
             - mongodb-org-database=7.0.6
             - mongodb-org-server=7.0.6
           state: present
   PLAYBOOK
   ```
   
   **What this does**: Creates a playbook to install MongoDB
   
   **Expected output**: No output if successful

2. **Run the MongoDB Installation Playbook**
   ```bash
   ansible-playbook install_mongodb.yml
   ```
   
   **What this does**: Installs MongoDB on the database server
   
   **Expected output**: Success messages for each task

#### Step 2: Configure MongoDB

1. **Create the MongoDB Configuration Playbook**
   ```bash
   cat > ~/configure_mongodb.yml << 'PLAYBOOK'
   ---
   - name: Configure MongoDB
     hosts: db
     become: true
     
     tasks:
       - name: Configure MongoDB to accept connections
         replace:
           path: /etc/mongod.conf
           regexp: 'bindIp: 127\.0\.0\.1'
           replace: "bindIp: 0.0.0.0"
         
       - name: Start and enable MongoDB
         systemd:
           name: mongod
           state: started
           enabled: yes
   PLAYBOOK
   ```
   
   **What this does**: Creates a playbook to configure MongoDB
   
   **Expected output**: No output if successful

2. **Run the MongoDB Configuration Playbook**
   ```bash
   ansible-playbook configure_mongodb.yml
   ```
   
   **What this does**: Configures MongoDB to accept connections from other servers
   
   **Expected output**: Success messages for each task

3. **Verify MongoDB is Running**
   ```bash
   ansible db -m shell -a "systemctl status mongod" --become
   ```
   
   **What this does**: Checks if MongoDB is running
   
   **Expected output**: Active (running) status

#### Step 3: Create the Complete Deployment Playbook

1. **Create the Complete Deployment Playbook**
   ```bash
   cat > ~/deploy_all.yml << 'PLAYBOOK'
   ---
   # First play: Configure MongoDB
   - name: Install and configure MongoDB
     hosts: db
     become: true
     tasks:
       - name: Import MongoDB public key
         ansible.builtin.shell: |
           curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
           gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
           --dearmor
         args:
           creates: /usr/share/keyrings/mongodb-server-7.0.gpg
           
       - name: Add MongoDB repository
         ansible.builtin.apt_repository:
           repo: "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu {{ ansible_distribution_release }}/mongodb-org/7.0 multiverse"
           state: present
           
       - name: Install MongoDB 7.0.6
         ansible.builtin.apt:
           name:
             - mongodb-org=7.0.6
             - mongodb-org-database=7.0.6
             - mongodb-org-server=7.0.6
           state: present
           
       - name: Update MongoDB bindIp
         replace:
           path: /etc/mongod.conf
           regexp: 'bindIp: 127\.0\.0\.1'
           replace: "bindIp: 0.0.0.0"

       - name: Start MongoDB
         systemd:
           name: mongod
           state: started
           enabled: yes

   # Second play: Configure Application
   - name: Deploy Node.js Application
     hosts: web
     become: true
     
     vars:
       nodejs_version: "20.x"
       nodejs_keyring: /usr/share/keyrings/nodesource.gpg
       db_host: "mongodb://{{ hostvars['ec2-db-vm']['ansible_host'] }}:27017/posts"
     
     tasks:
       - name: Add NodeSource repository
         apt_repository:
           repo: "deb [signed-by={{ nodejs_keyring }}] https://deb.nodesource.com/node_{{ nodejs_version }} {{ ansible_distribution_release }} main"
           state: present

       - name: Install Node.js
         apt:
           name: nodejs
           state: present
           update_cache: yes
           
       - name: Install PM2 globally
         npm:
           name: pm2
           global: yes
           
       - name: Clone application
         git:
           repo: https://github.com/stravos97/node-sparta-test-app.git
           dest: /repo
           
       - name: Install app dependencies
         npm:
           path: /repo/app
           state: present
         become: false
         
       - name: Start app with PM2 and DB connection
         shell: cd /repo/app && DB_HOST={{ db_host }} pm2 start app.js
         become: false
   PLAYBOOK
   ```
   
   **What this does**: Creates a playbook that sets up both the database and application servers
   
   **Expected output**: No output if successful

2. **Run the Complete Deployment Playbook**
   ```bash
   ansible-playbook deploy_all.yml
   ```
   
   **What this does**: Sets up both servers and connects them
   
   **Expected output**: Success messages for each task

3. **Test the Complete Application**
   ```bash
   curl http://<app_instance_public_ip>:3000
   curl http://<app_instance_public_ip>:3000/posts
   ```
   
   **What this does**: Tests if the application is running and can connect to the database
   
   **Expected output**: Appropriate responses from the application

## Troubleshooting Guide

### Common Issues and Solutions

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

### Best Practices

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

## Learning Outcomes

1. **Infrastructure as Code**
   - Automated infrastructure provisioning
   - Security group configuration
   - Network setup
   - Reproducible environments

2. **Configuration Management**
   - Ansible playbook development
   - Inventory management
   - Multi-tier application deployment
   - Environment variable handling

3. **Best Practices**
   - Security considerations
   - Environment configuration
   - Application deployment strategies
   - Infrastructure documentation as code

## Conclusion

This project has demonstrated how to use Infrastructure as Code (IaC) and Configuration Management to deploy a two-tier application on AWS. By automating the setup of both the infrastructure and the application, we've created a reproducible, maintainable, and scalable deployment process.

The benefits of this approach include:
- **Consistency**: Every deployment follows the same steps
- **Version Control**: Infrastructure and configuration can be tracked in Git
- **Automation**: Reduced manual intervention means fewer errors
- **Documentation**: The code itself serves as documentation
- **Scalability**: Adding more servers is as simple as updating the inventory

As you continue your DevOps journey, you can build upon these foundations to create more complex infrastructures, implement continuous integration/continuous deployment (CI/CD) pipelines, and adopt cloud-native technologies like Kubernetes.
