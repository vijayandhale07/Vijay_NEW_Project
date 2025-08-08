# DevOps Lab Project

This project sets up a complete DevOps lab environment using Vagrant, Git, Apache Tomcat, MySQL/PostgreSQL, HTTPS, and a simple frontend for push/pull operations.

## Features

- ✅ Git integration for version control
- 🖥️ Vagrant-based VM provisioning
- 🛠️ Apache Tomcat server setup
- 🗃️ MySQL or PostgreSQL database installation
- 🔐 HTTPS server configuration using self-signed certificates
- 🔄 Pull and push requests from a basic HTML frontend

## Project Structure

- `scripts/` - Helper and installation scripts
- `provisioning/` - Vagrant and shell provisioning files
- `webapp/` - HTML + JS frontend for push/pull
- `backend/` - Flask or Node.js app for handling requests
- `certs/` - SSL certificate generation scripts

## Setup Instructions

1. Clone the repo
2. Run `vagrant up` to provision the environment
3. Access Tomcat on `http://localhost:8080` and HTTPS page on `https://localhost:8443`

