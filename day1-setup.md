# Day 1: Infrastructure and App Node Setup

## 1. Infrastructure Provisioning with Terraform

### EC2 Instance Creation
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

### Code Explanation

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

### Security Group Configuration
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

### Security Group Explanation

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

## 2. Ansible Controller Setup

### Install Ansible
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

### Ansible Installation Explained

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

### Configure SSH Access
```bash
# Create SSH directory
mkdir -p ~/.ssh

# Set proper permissions
chmod 700 ~/.ssh

# Copy and secure private key
cp /path/to/your-key.pem ~/.ssh/id_rsa
chmod 600 ~/.ssh/id_rsa
```

### SSH Configuration Explained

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

### Configure Inventory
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

### Inventory Explained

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

## 3. Ad Hoc Commands

### What are Ad Hoc Commands?
Ad hoc commands are one-line commands used for simple tasks, like checking system status or running quick updates.

### Example Commands:
```bash
# Ping test
ansible web -m ping

# Get system info
ansible web -m setup

# Update packages
ansible web -m apt -a "update_cache=yes upgrade=yes" --become
```

### Methods for Update/Upgrade:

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

## 4. App Node Configuration

### Node.js Installation Playbook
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

### Node.js Playbook Explained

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

### App Deployment Playbook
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

### App Deployment Explained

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

[Back to README](README.md)
