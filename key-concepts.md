# Key Concepts

Before diving into the implementation, let's understand some key concepts:

## Infrastructure as Code (IaC)
- **What it is**: Writing code to create and manage computer infrastructure
- **Traditional way**: Manually clicking through web interfaces to create servers
- **IaC way**: Writing code that automatically creates servers with exact specifications
- **Benefits**: Reproducibility, version control, consistency, and automation

## Configuration Management
- **What it is**: Automating the setup and maintenance of software on computers
- **Traditional way**: Manually installing software and editing configuration files
- **Modern way**: Using tools like Ansible to automatically install and configure software
- **Benefits**: Consistency, scalability, and reduced human error

## Two-Tier Architecture
- **What it is**: Separating an application into two main parts
- **Application tier**: Handles user interactions and business logic
- **Database tier**: Stores and manages data
- **Benefits**: Better security, easier maintenance, and improved performance

## What is Ansible?
Ansible is an open-source automation tool that:
- Uses SSH for server communication
- Requires no agents on target machines
- Uses YAML for configuration files
- Follows a declarative approach
- Is idempotent (safe to run multiple times)

### Industry Usage
Companies using Ansible include:
- NASA
- Red Hat
- Siemens
- Cisco
- Twitter

[Back to README](README.md)
