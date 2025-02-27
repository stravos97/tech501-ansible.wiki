# DevOps Project: Ansible for 2-Tier App Deployment
## A Beginner-Friendly Guide

## Table of Contents

- [Overview](#Overview)
- [Architecture](#Architecture)
- [Key Concepts](https://github.com/stravos97/tech501-ansible/wiki/Key-Concepts)
- [Day 1: Infrastructure and App Node Setup](https://github.com/stravos97/tech501-ansible/wiki/Day-1:-Infrastructure-and-App-Node-Setup)
- [Day 2: Database Node Setup and Integration](https://github.com/stravos97/tech501-ansible/wiki/Day-2:-Database-Node-Setup-and-Integration)
- [Step-by-Step Implementation Guide](https://github.com/stravos97/tech501-ansible/wiki/Step-by-Step-Implementation-Guide)
- [Troubleshooting Guide](https://github.com/stravos97/tech501-ansible/wiki/Troubleshooting-Guide)
- [Learning Outcomes](https://github.com/stravos97/tech501-ansible/wiki/Learning-Outcomes)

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
