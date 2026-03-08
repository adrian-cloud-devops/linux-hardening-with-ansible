## Table of Contents

- [Project Overview](#project-overview)
- [Architecture / Workflow](#architecture--workflow)
- [Project Structure](#project-structure)
- [Threat Model](#threat-model)
- [Security Controls Implemented](#security-controls-implemented)
- [Manual Hardening Phase](#manual-hardening-phase)
- [Ansible Automation Phase](#ansible-automation-phase)
- [Validation](#validation--verification)
- [How to Run](#how-to-run)
- [Key Takeaways](#key-takeaways)

## Project Overview
# Linux Server Hardening with Ansible

This project demonstrates a security hardening workflow for a Linux server running on AWS EC2, including manual security configuration and full automation.

The goal of the project is to design and implement a secure Linux host baseline and automate the configuration using Ansible.

The project consists of two main phases:

1. Threat modeling and identification of security risks
2. Manual server hardening and validation
3. Infrastructure automation using Ansible playbooks
4. Validation/verification of the final product 

## Architecture / Workflow

The project follows a typical infrastructure security workflow:  

![tekst](resources/Linux_hardening_workflow.jpg)

## Project Structure

```text
linux-hardening-project
│
├── README.md                         # Project overview and documentation entry point
│
├── docs                              # Detailed project documentation
│   ├── 01-threat-model.md            # Identified security threats
│   ├── 02-manual-hardening.md        # Manual hardening steps performed on the server
│   ├── 03-ansible-automation.md      # Automation of hardening using Ansible
│   └── 04-validation.md              # Post-hardening validation and verification
│
├── ansible                           # Infrastructure automation
│   │
│   ├── ansible.cfg                   # Ansible configuration
│   ├── inventory.ini                 # Target hosts configuration
│   ├── site.yml                      # Main playbook orchestrating all hardening tasks
│   │
│   └── playbooks                     # Individual hardening playbooks
│       ├── user-hardening.yml
│       ├── ssh-hardening.yml
│       ├── disable-default-user.yml
│       ├── firewall-hardening.yml
│       ├── fail2ban-hardening.yml
│       ├── automatic-security-updates.yml
│       ├── auditd-hardening.yml
│       ├── file-permissions-hardening.yml
│       └── service-hardening.yml
│
└── resources                         # Project diagrams and visual resources
    └── Linux_hardening_workflow.jpg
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
- Disabling the default EC2 administrative user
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

## Ansible Automation Phase

After validating the hardening steps manually, the same controls were translated into Ansible playbooks.

The automation phase was designed to make the hardening process:

- repeatable
- idempotent
- easier to audit
- easier to reapply on a fresh EC2 instance

The playbooks were orchestrated through a central `site.yml` file, which executes the hardening workflow in the intended order.

[Ansible Automation Documentation](docs/03-ansible-automation.md)

## Validation

After completing the manual hardening phase and implementing the Ansible automation, the final system configuration was verified to confirm that all security controls were correctly applied.

The purpose of this phase was to ensure that the automated configuration produced the same secure baseline that had previously been validated during the manual hardening stage.

The verification process involved connecting to the EC2 instance and inspecting the system configuration to confirm that the expected security posture was in place.

Rather than repeating all configuration steps, the validation focused on confirming that the system state matched the intended hardening baseline.

Detailed validation steps and verification commands are documented in:

[Validation Documentation](docs/04-validation.md)

## How to Run

The project can be executed against a fresh Linux server using Ansible.

### Requirements

- Linux control machine (WSL / Linux / macOS)
- Ansible installed
- SSH access to the target EC2 instance
- Python installed on the target host

### Run the automation

Navigate to the Ansible directory:

```bash
cd ansible
```

Execute the main playbook:

```bash
ansible-playbook -i inventory.ini site.yml
```

This command applies all hardening playbooks sequentially to the target host.

## Key Takeaways

This project helped demonstrate several important DevOps and security engineering concepts:

- translating manual system configuration into automated infrastructure code
- building idempotent Ansible playbooks
- reducing server attack surface through security hardening
- implementing host-level intrusion prevention mechanisms
- validating security controls after automation

The project also highlights the importance of designing a secure baseline before automating infrastructure.

[⬆ Back to top](#)