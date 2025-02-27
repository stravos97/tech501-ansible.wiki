# Day 2: Database Node Setup and Integration

## 1. MongoDB Installation

### MongoDB Installation Playbook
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

### MongoDB Installation Explained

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

### MongoDB Configuration Playbook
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

### MongoDB Configuration Explained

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

## 2. Complete Deployment Playbook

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

### Complete Deployment Explained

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

[Back to README](README.md)
