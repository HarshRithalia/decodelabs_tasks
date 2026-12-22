# Project 2: The Server Commander – Linux Server Management

## Objective
To provision and manage a Linux server on AWS EC2 and host a website using a web server.

## Implementation
- Launched an EC2 instance using Amazon Linux 2023.
- Configured SSH access using an EC2 key pair.
- Configured security group rules for SSH and HTTP traffic.
- Connected to the instance using SSH from Windows PowerShell.
- Installed and configured Nginx.
- Enabled the Nginx service to start automatically.
- Hosted a custom HTML welcome page.
- Verified website accessibility through the EC2 public IP.

## Commands Practised
- `sudo dnf install nginx -y`
- `sudo systemctl start nginx`
- `sudo systemctl enable nginx`
- `sudo systemctl status nginx`
- `sudo nginx -t`
- `curl -I http://localhost`

## Technologies Used
- Amazon EC2
- Amazon Linux 2023
- Nginx
- SSH
- Linux commands

## Outcome
Successfully provisioned a Linux server, configured Nginx and hosted a custom website on AWS EC2.
