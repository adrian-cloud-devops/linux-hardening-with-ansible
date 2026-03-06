## Table of Contents

- [Project Overview](#project-overview)
- [Architecture / Workflow](#architecture--workflow)
- [Project Structure](#project-structure)
- [Threat Model](#threat-model)
- [Security Controls Implemented](#security-controls-implemented)
- [Manual Hardening Phase](#manual-hardening-phase)


## Project Overview
# Linux Server Hardening with Ansible

This project demonstrates a security hardening workflow for a Linux server running on AWS EC2, including manual security configuration and full automation.

The goal of the project is to design and implement a secure Linux host baseline and automate the configuration using Ansible.

The project consists of two main phases:

1. Manual server hardening and validation
2. Infrastructure automation using Ansible playbooks

## Architecture / Workflow

The project follows a typical infrastructure security workflow:  

![tekst](resources/Linux_hardening_workflow.jpg)

## Project Structure

```text
linux-hardening-project
├── README.me                          # Project overview
├── docs                               # Documentation
│   ├── 01-threat-model.md             # Security risks identified
│   ├── 02-manual-hardening.md         # Manual hardening steps
```

## Threat Model

Before implementing security controls, a simple threat model was created to identify the main risks affecting an internet-facing Linux server.

The goal of the threat modeling phase was to determine:

• what potential attackers could target  
• which system components are exposed  
• what security controls are required to reduce the attack surface  

The threat model focuses on common risks such as:

• SSH brute-force attacks  
• privilege escalation through misconfigured users  
• unnecessary exposed services  
• weak file permissions  
• lack of auditing and security monitoring  

Based on these risks, a set of security controls was designed and later implemented during the hardening phase.

A detailed description of the threat model can be found in:


[Threat Model Documentation](docs/01-threat-model.md)

## Security Controls Implemented

The following security mechanisms were implemented:

- SSH hardening
- User account hardening
- Firewall configuration using firewalld
- Fail2ban intrusion prevention
- Automatic security updates
- System auditing with auditd
- Removal of unnecessary services
- File permission hardening


## Manual Hardening Phase

The initial security baseline was implemented manually on an AWS EC2 instance.

This phase allowed validation of each security control before introducing automation.

Each configuration step was tested directly on the server to ensure the expected behavior and to understand the underlying system changes.

The detailed step-by-step commands and explanations are documented in:

[Manual Hardening Documentation](docs/02-manual-hardening.md)

