# Step-by-Step Implementation Guide

## Day 1: Setting Up Infrastructure and App Node

### Step 1: Create EC2 Instances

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

### Step 2: Set Up the Ansible Controller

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

### Step 3: Configure SSH Access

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

### Step 4: Create Ansible Configuration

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

### Step 5: Install Node.js on the App Server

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

### Step 6: Deploy the Application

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

## Day 2: Setting Up the Database and Integration

### Step 1: Install MongoDB on the Database Server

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

### Step 2: Configure MongoDB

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

### Step 3: Create the Complete Deployment Playbook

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

[Back to README](README.md)
