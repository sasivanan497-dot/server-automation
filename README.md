# Server Configuration Automation

An Ansible-based project to automate Ubuntu server configuration and management.

## Project Overview

This project uses Ansible to automate common server administration tasks, reducing manual configuration effort.

## Technologies Used

- Ansible
- Ubuntu Linux
- Docker (Ansible managed target container)
- Nginx
- Git & GitHub
- YAML

## Project Structure

```text
server-automation/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   └── setup.yml
└── roles/
    └── docker/
        └── tasks/
            └── main.yml
