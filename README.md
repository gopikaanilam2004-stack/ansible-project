# WordPress Infrastructure Automation using Ansible

## Overview

This project automates the deployment of a production-ready WordPress environment on AWS EC2 using Ansible.

The deployment installs and configures all required services including Nginx, PHP-FPM, MariaDB, phpMyAdmin, FirewallD and Let's Encrypt SSL.

The project follows a modular role-based Ansible architecture and is designed to be repeatable, maintainable and idempotent.

---

## Features

- Automated server provisioning
- Modular Ansible roles
- Nginx Web Server
- PHP-FPM
- MariaDB Database
- WordPress Deployment
- phpMyAdmin
- Firewalld Configuration
- Let's Encrypt SSL
- Variable-driven configuration
- Idempotent deployment

---

## Project Structure
wordpress-ansible-deployment/
├── docs/
├── group_vars/
├── roles/
├── LICENSE
├── README.md
├── ansible.cfg
├── inventory
└── site.yml


---

## Roles

| Role | Purpose |
|------|----------|
| common | Install common packages |
| users | Create Linux user |
| swap | Configure swap memory |
| firewall | Configure Firewalld |
| nginx | Install and configure Nginx |
| php | Install PHP-FPM |
| mariadb | Configure MariaDB |
| wordpress | Install WordPress |
| phpmyadmin | Install phpMyAdmin |
| ssl | Configure Let's Encrypt SSL |

---

## Technologies

- Ansible
- AWS EC2
- Amazon Linux 2023
- Nginx
- PHP 8.x
- MariaDB
- WordPress
- Firewalld
- Certbot
- Git

---

## Deployment

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/wordpress-ansible-deployment.git

Edit configuration

group_vars/all.yml

Run

ansible-playbook site.yml

## Security

Firewall enabled
HTTPS using Let's Encrypt
Sensitive configuration excluded using .gitignore
wp-config.php protected

Future Improvements

Docker support
CI/CD using GitHub Actions
Multi-environment inventories
Automated backups
Monitoring using Prometheus & Grafana

License

MIT License
