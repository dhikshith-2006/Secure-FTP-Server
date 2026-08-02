# Secure FTP Server using vsftpd (WSL Ubuntu)

## Overview
This project demonstrates how to configure a secure FTP server using **vsftpd** on **Ubuntu (WSL2)** with **SSL/TLS encryption**. The server allows authenticated users to securely upload and download files using an FTP client such as FileZilla.

## Features
- Secure FTP with SSL/TLS
- Local user authentication
- Encrypted file transfer
- Linux user and permission management
- Service management with `systemctl`/`service`
- Tested using FileZilla Client

## Technologies Used
- Ubuntu (WSL2)
- vsftpd
- OpenSSL
- FileZilla Client

## Project Structure

```
Secure-FTP-Server/
├── configuration/
│   └── vsftpd.conf
├── screenshots/
├── report/
└── README.md
```

## Installation Steps

1. Install vsftpd
2. Create an FTP user
3. Configure `vsftpd.conf`
4. Generate a self-signed SSL certificate using OpenSSL
5. Start the FTP service
6. Connect using FileZilla over TLS

## Useful Commands

```bash
sudo apt update
sudo apt install vsftpd
sudo service vsftpd start
sudo service vsftpd status
sudo service vsftpd restart
sudo ss -tlnp | grep :21
```

## Verification

The server was verified by:
- Running the vsftpd service successfully
- Listening on port 21
- Connecting securely using FileZilla
- Authenticating with a local Linux user
- Retrieving the FTP directory listing over TLS

## Author

Dhikshith
