# Multi-Website Hosting Using Ansible & Apache2

This project automates the setup of hosting multiple websites on a single server using Apache2 and Ansible. The playbook creates necessary directories, copies website files, configures virtual hosts on different ports, updates Apache port configurations, enables the sites, and restarts Apache automatically.

## Project Overview
This project deploys two websites (mysite1 and mysite2) on a single Apache server using different ports. Ansible is used to automate the entire deployment so the setup becomes repeatable, consistent, and easy to scale.

## Technologies Used
- Ansible
- Apache2
- Linux (Ubuntu/Debian)
- YAML
- Jinja2 Templates
  

## What This Playbook Does
✔ Creates directories for both websites  
✔ Copies website template files  
✔ Installs Apache2  
✔ Creates virtual host configuration files using Jinja2  
✔ Configures Apache to listen on custom ports  
    - Port 61 for mysite1  
    - Port 62 for mysite2  
✔ Enables both virtual hosts  
✔ Restarts Apache service  

## Final Output
After running the playbook:
mysite1 → http://<server-ip>:61  
mysite2 → http://<server-ip>:62  

## How to Run
ansible-playbook multihosting.yml -i hosts

## Key Learnings
- Apache virtual host configuration  
- Port-based multi-site hosting  
- Automating web deployments with Ansible  
- Using templates with Jinja2  
- Idempotent server provisioning  
- Complete end-to-end automation of website hosting# ansible-multi-website-hosting
