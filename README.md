# Server Configuration Automation

An Ansible-based DevOps project to automate Ubuntu server configuration and Docker container lifecycle management.

## Project Overview

This project demonstrates how Ansible can automate server administration tasks and Docker container management.

It reduces manual operations by using reusable YAML playbooks and Ansible roles.

## Technologies Used

- Ansible Core
- Ubuntu Linux
- Docker Engine
- Docker SDK for Python
- Nginx
- YAML
- Git and GitHub
- SSH

## Project Structure

```text
server-automation/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   ├── setup.yml
│   ├── docker-info.yml
│   ├── docker-container.yml
│   ├── docker-start.yml
│   ├── docker-stop.yml
│   ├── docker-restart.yml
│   └── docker-remove.yml
├── roles/
│   └── common/
│       └── tasks/
│           └── main.yml
└── README.md
```

## Features

### 1. Ubuntu Server Configuration
- Update Ubuntu package cache.
- Install required packages such as Git, Curl and Nginx.
- Start and enable the Nginx service.

### 2. Docker Container Management
- Create and start Docker containers.
- Retrieve running container information.
- Stop containers.
- Start stopped containers.
- Restart containers.
- Remove test containers.

### 3. Nginx Deployment
- Deploy Nginx using Docker.
- Configure host port mapping.
- Verify the web server using HTTP requests.

### 4. Automation Testing
- Validate playbook syntax.
- Execute Ansible playbooks.
- Verify container status.
- Test Ansible idempotency.

## Playbook Commands

Run these commands from the project directory.

| Playbook | Command |
|---|---|
| Server setup | `ansible-playbook playbooks/setup.yml` |
| Docker information | `ansible-playbook playbooks/docker-info.yml` |
| Create container | `ansible-playbook playbooks/docker-container.yml` |
| Start container | `ansible-playbook playbooks/docker-start.yml` |
| Stop container | `ansible-playbook playbooks/docker-stop.yml` |
| Restart container | `ansible-playbook playbooks/docker-restart.yml` |
| Remove container | `ansible-playbook playbooks/docker-remove.yml` |

## Testing

Check Nginx response:

```bash
curl http://localhost:8082
```

Check Docker containers:

```bash
docker ps
```

Validate playbook syntax:

```bash
ansible-playbook playbooks/docker-container.yml --syntax-check
```

## Environment

- Ansible Controller: Ubuntu on WSL2
- Managed Node: Ubuntu Docker container
- Docker Host: Local Ubuntu environment
- SSH Connection: Key-based authentication

## Learning Outcomes

- Linux server administration
- Ansible inventory and playbook configuration
- Ansible roles and tasks
- SSH-based remote management
- Docker container lifecycle automation
- YAML configuration
- Idempotency
- Git and GitHub version control

## Author

Sasivanan S.

GitHub: https://github.com/sasivanan497-dot

---

**Project:** Server Configuration Automation  
**Category:** DevOps / Configuration Management
