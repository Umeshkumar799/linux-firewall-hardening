# Linux Firewall Configuration and System Hardening

## Objective
Allow only required services and block insecure ports.

## Tools
Ubuntu Linux, UFW, Command Line

## Commands
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw deny 21/tcp
sudo ufw deny 23/tcp
sudo ufw enable
sudo ufw status verbose

## Result
Required services allowed; FTP and Telnet blocked.
