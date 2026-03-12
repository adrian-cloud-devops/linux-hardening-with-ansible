[← Previous: Ansible Automation](03-ansible-automation.md)    
[Back to README](../README.md)
# Security Validation

## Overview

After applying the hardening configuration manually and later automating it using Ansible, the final step of the project was to verify that the system configuration matches the intended secure baseline.

The validation phase confirms that all security controls are active and correctly enforced on the hardened EC2 instance.

The verification was performed manually on the target server after executing the full Ansible automation workflow.



# SSH Hardening Verification

Check SSH configuration:

```bash
sudo cat /etc/ssh/sshd_config
```
Verify the following parameters:
```bash
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
AllowUsers adrian
```
Attempt login using the default EC2 user:
```bash
ssh ec2-user@<server-ip>
```
Expected result:
```bash
Permission denied
```

Verify login using the hardened administrative user:
```bash
ssh adrian@<server-ip>
```
Expected result:
```bash
Successful login.
```
# Firewall Verification

Verify active firewall configuration:
```bash
sudo firewall-cmd --list-all
```
Expected configuration includes:
```bash
services: ssh
rich rules:
rule service name="ssh" accept limit value="10/m"
```
Verify firewall service status:
```bash
systemctl status firewalld
```
Expected:
```bash
active (running)
```
# Fail2Ban Verification

Verify that Fail2Ban service is running:
```bash
sudo systemctl status fail2ban
```
Verify active jails:
```bash
sudo fail2ban-client status
```
Expected output should include:
```bash
Jail list: sshd
```
Verify SSH jail status:
```bash
sudo fail2ban-client status sshd
```
# Automatic Security Updates Verification

Verify that automatic updates timer is active:
```bash
systemctl status dnf-automatic.timer
```
Expected status:
```bash
active (waiting)
```
# Auditd Verification

Verify auditd service status:
```bash
sudo systemctl status auditd
```
List active audit rules:
```bash
sudo auditctl -l
```
Expected rules include:
```bash
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_changes
-w /etc/sudoers -p wa -k sudoers_changes
-w /var/log/secure -p wa -k auth_logs
```
Example search for events related to user database changes:
```bash
sudo ausearch -k passwd_changes
```

# File Permission Verification

Verify permissions of the admin home directory and SSH configuration:
```bash
ls -ld /home/adrian
ls -ld /home/adrian/.ssh
ls -l /home/adrian/.ssh
```
Expected permissions:
```bash
/home/adrian        755
/home/adrian/.ssh   700
authorized_keys     600
```
Verify permissions of critical system files:
```bash
ls -l /etc/passwd
ls -l /etc/shadow
ls -l /etc/sudoers
```
Expected permissions:
```bash
/etc/passwd   644
/etc/shadow   600
/etc/sudoers  440
```

# Disabled Services Verification

Verify running services:
```bash
systemctl list-units --type=service --state=running
```
Confirm that unnecessary services such as:
```text
acpid
gssproxy
systemd-homed
```
are not active.

## Summary

The validation process confirms that all hardening controls were successfully applied and the system meets the intended security baseline.

All services, configurations, and file permissions match the expected secure configuration defined during the manual hardening phase and later enforced through Ansible automation.


[⬆ Back to top](#security-validation)

---
[← Previous: Ansible Automation](03-ansible-automation.md)   
[Back to README](../README.md)