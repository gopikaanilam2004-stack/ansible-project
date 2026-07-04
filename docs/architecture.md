# Architecture Overview

## Infrastructure Components

* AWS EC2 Instance
* Nginx Web Server
* PHP-FPM
* MariaDB Database
* WordPress
* phpMyAdmin
* Firewalld
* Let's Encrypt SSL
* Ansible Automation

---

## Deployment Flow

```
Developer
     │
     ▼
GitHub Repository
     │
     ▼
Ansible Playbook
     │
     ▼
AWS EC2 Instance
     │
 ┌───┴──────────────┐
 │                  │
 ▼                  ▼
Nginx          MariaDB
 │
 ▼
PHP-FPM
 │
 ▼
WordPress
```

---

## Ansible Roles

| Role       | Purpose                               |
| ---------- | ------------------------------------- |
| common     | Install common packages               |
| swap       | Configure swap                        |
| firewall   | Configure Firewalld                   |
| nginx      | Install and configure Nginx           |
| php        | Install PHP-FPM                       |
| mariadb    | Install and configure MariaDB         |
| wordpress  | Deploy WordPress                      |
| phpmyadmin | Install phpMyAdmin                    |
| ssl        | Configure Let's Encrypt SSL           |
| users      | Create Linux user and web directories |

---

## Security Features

* Firewall enabled
* HTTPS using Let's Encrypt
* Hidden Nginx version
* Protected `wp-config.php`
* Production directory structure
* Role-based configuration
* Centralized variables
`
