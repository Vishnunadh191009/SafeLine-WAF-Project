# Web Application Firewall Implementation Using SafeLine WAF  
**Author:** Vishnunadh MK  
**Role:** Cybersecurity Student  

---

# 1. Introduction
This project demonstrates how a Web Application Firewall (WAF) can protect a vulnerable web application from common cyberattacks.  
Using **Ubuntu Desktop**, **DVWA (Damn Vulnerable Web Application)**, and **SafeLine WAF**, I built a home lab environment to simulate real-world attack and defense scenarios.

The goal of this project is to understand:
- How a WAF analyzes and filters HTTP traffic  
- How SQL Injection and HTTP Flood attacks work  
- How SafeLine WAF blocks and logs malicious behavior  
- How to configure reverse proxy routing and security certificates  

This report documents the entire process—from setup to attack simulation and WAF response.

---

# 2. Background
Web Application Firewalls play a crucial role in modern cybersecurity. They inspect HTTP requests, detect malicious patterns, and block attacks before they reach the backend server.

In this project:

- **DVWA** served as the intentionally vulnerable application.  
- **SafeLine WAF** acted as the security layer that monitors and blocks attacks.  
- **Ubuntu Desktop VM** hosted DVWA and SafeLine WAF.  
- **Bridged networking** allowed VM communication similar to a real network.

This environment helped me understand how SOC teams use WAFs to secure applications.

---

# 3. Learning Objectives
The main objectives of this project were:

1. Learn how to deploy and configure a WAF.  
2. Understand how SQL Injection and HTTP Flood attacks are performed.  
3. Analyze WAF logs and dashboards.  
4. Configure SSL certificates for secure communication.  
5. Strengthen Linux, Apache, and networking skills.  
6. Build hands-on experience relevant to SOC / cybersecurity roles.  

---

# 4. Activities and Tasks

## 4.1 Lab Setup with VirtualBox
- Created an **Ubuntu Desktop VM** as the server.  
- Enabled **Bridged Adapter** to assign a local LAN IP.  
- Installed essential tools: Apache, MySQL, PHP, Git, and OpenSSL.  

---

## 4.2 Deploying DVWA on Ubuntu Desktop
Steps performed:

1. Installed Apache and PHP modules.  
2. Cloned DVWA in `/var/www/html`.  
3. Configured DVWA database in MySQL.  
4. Changed Apache port from **80 → 8080** for reverse proxy compatibility.  
5. Accessed DVWA using:  
