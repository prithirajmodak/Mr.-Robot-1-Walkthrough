# MR. Robot Network Security Assessment

A practical penetration testing and network security assessment of the **MR. Robot vulnerable VM** using Kali Linux in an isolated Oracle VirtualBox environment.

## 🔍 Project Overview

The project follows a structured security assessment process:

- Target identification and network configuration
- Network discovery using **Netdiscover**
- Port and service enumeration using **Nmap**
- Web technology fingerprinting using **WhatWeb**
- Web server vulnerability analysis using **Nikto**
- Network traffic capture and analysis using **Wireshark**
- WordPress authentication testing using **WPScan**
- Security analysis and mitigation recommendations

## 🛠️ Tools & Technologies

- Kali Linux
- Oracle VirtualBox
- Netdiscover
- Nmap
- WhatWeb
- Nikto
- Wireshark
- WPScan
- WordPress

## ⚠️ Key Findings

The assessment identified several security weaknesses, including:

- Exposed sensitive resources
- Weak authentication and password security
- Username enumeration
- Unencrypted HTTP communication
- Outdated PHP and server configurations
- Missing security headers
- Insecure cookie configuration
- Exposed administrative resources

The assessment demonstrated an attack chain from **network discovery → service enumeration → information disclosure → username identification → password attack → credential recovery**.

## 🛡️ Recommendations

The project recommends:

- Strong password policies and MFA
- Account lockout/rate limiting
- HTTPS/TLS for sensitive communication
- Regular software and security updates
- Restricting access to sensitive files
- Secure web-server configuration
- Preventing username enumeration

## 📚 Documentation

The complete project report, methodology, screenshots, and experimental evidence are included in this repository.

> **Disclaimer:** This project was conducted only against an intentionally vulnerable MR. Robot VM in an isolated laboratory environment for educational and authorized security-testing purposes.
