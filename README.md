# Wazuh SIEM & Security Monitoring

## Overview

This project explores Security Information and Event Management (SIEM) using Wazuh to monitor endpoints, detect suspicious activities, and investigate security events in an isolated virtual lab.

<img width="1344" height="756" alt="wazuh" src="https://github.com/user-attachments/assets/8885e72b-d9d0-4e0c-90e9-f237cf10d532" />

## Objectives

- Deploy Wazuh Manager, Indexer, and Dashboard.
- Install and connect a Wazuh agent to an Ubuntu endpoint.
- Monitor SSH and Apache logs.
- Detect SSH brute-force attempts and web attacks.
- Investigate security alerts and their severity.
- Explore active response and MITRE ATT&CK mapping.

## Lab Environment

- Wazuh 4.14.11
- Ubuntu Server
- Kali Linux
- DVWA (Damn Vulnerable Web Application)
- Apache and OpenSSH
- VirtualBox isolated network

## Main Activities

### 1. SIEM Deployment
- Deployed the Wazuh platform.
- Connected an Ubuntu endpoint using the Wazuh agent.
- Verified agent connectivity through the dashboard.

### 2. Attack Detection
- Generated SSH brute-force attempts from Kali Linux.
- Monitored authentication and Apache logs.
- Investigated alerts related to SSH and web activity.

### 3. Security Monitoring & Investigation
- Examined alert details, rule IDs, and severity levels.
- Explored event correlation and MITRE ATT&CK mapping.
- Studied active response and file integrity monitoring (FIM).


## Key Concepts

- SIEM
- Endpoint Monitoring
- Log Analysis
- SSH Brute Force Detection
- Web Attack Detection
- Active Response
- File Integrity Monitoring (FIM)
- MITRE ATT&CK

