[Back to README](../README.md)  
[Next: Manual Hardening →](02-manual-hardening.md)
 

# Threat Model

## Overview

This document describes the threat model used for the Linux server hardening project.

The goal of the threat model is to identify potential security risks for a Linux server running on AWS EC2 and define mitigation strategies that reduce the attack surface.

The server is assumed to be exposed to the internet and accessible via SSH.



## System Context

The hardened system consists of:

• AWS EC2 instance  
• Amazon Linux 2023 operating system  
• SSH remote administration  
• Internet exposure via public IP

Administrative access is performed through SSH using key-based authentication.



## Threat Assumptions

The following assumptions were made when designing the threat model:

• The server is accessible from the internet  
• Attackers may attempt automated SSH attacks  
• Misconfigured permissions may allow privilege escalation  
• Unnecessary services increase the attack surface  
• Lack of logging can prevent detection of malicious activity



## Identified Threats

The following threats were identified as relevant for the system:

### 1. SSH Brute Force Attacks

Attackers may attempt to gain access by repeatedly trying different login credentials.

Mitigation:

• Disable password authentication  
• Allow only key-based authentication  
• Limit login attempts using Fail2ban



### 2. Privilege Escalation

Improper user configuration or weak sudo policies may allow attackers to escalate privileges.

Mitigation:

• Create a dedicated administrative user  
• Restrict root login via SSH  
• Control sudo privileges



### 3. Unnecessary Open Services

Running unnecessary services increases the system attack surface.

Mitigation:

• Disable unused system services  
• Minimize running processes



### 4. Unauthorized Network Access

Unrestricted network access may allow attackers to probe or exploit services.

Mitigation:

• Configure host-based firewall (firewalld)  
• Allow only required services (SSH)



### 5. Lack of Security Monitoring

Without auditing and logging, malicious activities may remain undetected.

Mitigation:

• Enable auditd for security event logging  
• Monitor authentication logs



### 6. Weak File Permissions

Improper permissions on sensitive files may allow unauthorized access.

Mitigation:

Harden permissions for sensitive files such as:

- /etc/passwd  
- /etc/shadow  
- /etc/sudoers  
- SSH configuration directories

## Summary

The threat modeling phase helped identify the most relevant security risks for an internet-facing Linux server.

Based on these risks, a set of security controls was defined to reduce the attack surface and improve the security posture of the system.

These controls were first implemented manually and later automated using Ansible to ensure repeatability, consistency, and easier infrastructure management.

The implementation of these controls is described in the next phase of the project.



[⬆ Back to top](#threat-model)

---

[Back to README](../README.md)    
[Next: Manual Hardening →](02-manual-hardening.md)