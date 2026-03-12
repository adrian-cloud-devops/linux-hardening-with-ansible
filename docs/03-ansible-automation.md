[← Previous: Manual Hardening](02-manual-hardening.md)    
[Back to README](../README.md)    
[Next: Validation →](04-validation.md)
# Ansible Automation Phase

## Overview

After validating all security controls manually, the next step was to automate the entire hardening process using Ansible.

Automation ensures that the server configuration is:

- reproducible
- consistent
- version controlled
- easy to deploy on new infrastructure

Instead of manually applying security configurations on each server, Ansible playbooks allow the entire hardening baseline to be deployed automatically.

The automation phase converts all previously validated manual steps into infrastructure automation.



## Automation Architecture

The Ansible automation follows a simple controller → target model.

Controller:
Local machine running WSL with Ansible installed.

Target:
AWS EC2 instance running Amazon Linux 2023.

Connection method:
SSH using key-based authentication.

Ansible executes tasks remotely on the target host and applies configuration changes defined in playbooks.



## Project Structure

The automation layer is organized into the following structure:

```text
ansible
├── ansible.cfg
├── inventory.ini
├── site.yml
└── playbooks
    ├── auditd-hardening.yml
    ├── automatic-security-updates.yml
    ├── disable-default-user.yml
    ├── fail2ban-hardening.yml
    ├── file-permissions-hardening.yml
    ├── firewalld-hardening.yml
    ├── service-hardening.yml
    ├── ssh-hardening.yml
    └── user-hardening.yml
```

Each playbook implements one specific security control.

This modular approach improves maintainability and allows individual components to be reused independently.



## Inventory Configuration

The inventory file defines the target hosts that Ansible manages.

Example inventory:

```bash
[hardening]
ec2 ansible_host=<server-ip> ansible_user=ec2-user ansible_ssh_private_key_file=<path-to-key>
```

This configuration allows the Ansible controller to connect to the EC2 instance using SSH.



## Playbook Orchestration

To simplify execution, all hardening playbooks are orchestrated using a master playbook.

The `site.yml` file defines the execution order of all security configurations.

Example structure:

```bash
---
- import_playbook: playbooks/user-hardening.yml

- import_playbook: playbooks/ssh-hardening.yml

- import_playbook: playbooks/disable-default-user.yml

- import_playbook: playbooks/firewalld-hardening.yml

- import_playbook: playbooks/fail2ban-hardening.yml

- import_playbook: playbooks/automatic-security-updates.yml

- import_playbook: playbooks/auditd-hardening.yml

- import_playbook: playbooks/service-hardening.yml

- import_playbook: playbooks/file-permissions-hardening.yml
```


This ensures that security controls are applied in the correct order.



## Idempotent Configuration

All Ansible playbooks were designed to be **idempotent**.

Idempotency means that running the playbooks multiple times will not produce unintended side effects.

If a configuration already exists, Ansible detects the current state and does not reapply unnecessary changes.

This ensures safe re-execution of automation.

Example:


ok=20 changed=0 unreachable=0 failed=0


This indicates that the system is already compliant with the defined configuration.



## Security Controls Implemented via Automation

The following hardening controls were implemented using Ansible automation:

- User account hardening  
Creation of a dedicated administrative user and secure SSH access configuration.

- SSH hardening  
Disabling root login, disabling password authentication, and limiting login attempts.

- Firewall hardening  
Restricting network exposure using firewalld and rate limiting SSH connections.

- Fail2Ban protection  
Automated banning of IP addresses after repeated failed login attempts.

- Automatic security updates  
Ensuring regular patch installation using dnf-automatic.

- System auditing  
Monitoring critical system files using auditd.

- File permission hardening  
Ensuring secure permissions on authentication and privilege configuration files.

- Service minimization  
Disabling unnecessary background services to reduce the attack surface.


## Benefits of Automation

Using Ansible provides several advantages:

- Consistency  
All servers receive identical security configurations.

- Speed  
New hardened servers can be deployed in minutes.

- Repeatability  
The entire configuration can be reproduced reliably.

- Auditability  
All security changes are tracked in version control.

- Scalability  
The same automation can be applied to multiple servers.



## Summary

The automation phase converts manual security hardening into reproducible infrastructure code.

Using Ansible ensures that secure server configurations can be deployed


[⬆ Back to top](#ansible-automation-phase)

---
[← Previous: Manual Hardening](02-manual-hardening.md)    
[Back to README](../README.md)    
[Next: Validation →](04-validation.md)