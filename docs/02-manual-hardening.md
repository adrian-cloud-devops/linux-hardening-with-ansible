[← Previous: Threat Model](01-threat-model.md)    
[Back to README](../README.md)    
[Next: Ansible Automation →](03-ansible-automation.md)
# Manual Hardening Phase

## 1. SSH Hardening

### Risk

Secure Shell (SSH) is the primary method used for remote administration of the server.  
Default SSH configurations may expose the system to brute-force attacks or unauthorized access attempts.

If password authentication or root login is enabled, attackers may attempt to gain access through automated login attempts.

### Manual Solution

To reduce the risk of unauthorized access, the SSH configuration was hardened by:

• disabling root login  
• enforcing key-based authentication  
• limiting authentication attempts  
• configuring session timeouts  

This ensures that only users with a valid SSH key can access the system and reduces the risk of brute-force attacks.



### Commands


Edit the SSH configuration file:

```bash
sudo nano /etc/ssh/sshd_config
```
Apply the following configuration changes:

```text
PermitRootLogin no 
PasswordAuthentication no 
PubkeyAuthentication yes 
MaxAuthTries 3 
LoginGraceTime 30 
ClientAliveInterval 300 
ClientAliveCountMax 2 
```
Configuration explanation:

- PermitRootLogin no – disables direct SSH login as root
- PasswordAuthentication no – disables password-based authentication
- PubkeyAuthentication yes – allows authentication using SSH keys
- MaxAuthTries 3 – limits the number of failed login attempts per connection
- LoginGraceTime 30 – limits the time allowed for authentication
- ClientAliveInterval 300 – sends keepalive messages every 300 seconds
- ClientAliveCountMax 2 – terminates inactive SSH sessions after missed keepalive responses

Restart the SSH service:
```bash
sudo systemctl restart sshd
```
Validate the SSH configuration:
```bash
sshd -t
```
Test SSH login using key-based authentication to confirm that access is still possible after applying the configuration.

## 2. User Account Hardening

### Risk

Using default system users for administrative access may introduce security risks.  
Default accounts may be known to attackers and could become targets for brute-force attacks or privilege escalation attempts.

Additionally, granting administrative access to multiple accounts without proper separation may increase the attack surface.



### Manual Solution

To improve access control and follow the principle of least privilege, a dedicated administrative user was created.

The new user was granted sudo privileges and configured to use SSH key authentication for secure remote access.

This approach allows administrative actions to be performed using a non-root account while still enabling privileged operations when required.



### Commands

Create a new administrative user:

```bash
sudo useradd -m adrian
``` 

Add the user to the wheel group to grant sudo privileges:
```bash
sudo usermod -aG wheel adrian
``` 
Create the SSH directory for the user:
```bash
sudo mkdir -p /home/adrian/.ssh
``` 
Copy the authorized SSH key:
```bash
sudo cp /home/ec2-user/.ssh/authorized_keys /home/adrian/.ssh/
``` 
Set correct ownership:
```bash
sudo chown -R adrian:adrian /home/adrian/.ssh
``` 
Set secure permissions:
```bash
sudo chmod 700 /home/adrian/.ssh
sudo chmod 600 /home/adrian/.ssh/authorized_keys
``` 
Testing SSH Access

Before modifying any SSH access restrictions, a login test was performed to confirm that the new user can authenticate successfully.

A second SSH session was opened and the following command was executed:
```bash
ssh -i "$env:USERPROFILE\Downloads\key.pem" adrian@<server-ip>
```
Successful login should display a shell prompt similar to:

```bash
[adrian@ip-172-xxx-xxx-xxx ~]$
```

Testing Sudo Access

After logging in as the new user, sudo privileges were verified:
```bash
sudo whoami
```
Expected output:
```bash
root
```
This confirms that the user has administrative privileges through sudo.



## 3. Firewall Hardening

### Risk

Without a properly configured firewall, unnecessary network services may be exposed to the internet.
This increases the attack surface and allows attackers to scan for open ports or attempt brute-force attacks against exposed services.

A host-based firewall helps enforce a minimal network exposure policy by allowing only required services.



### Manual Solution

The system firewall firewalld was configured to restrict network access and allow only SSH connections required for administration.

Additional steps were taken to remove unnecessary services and implement connection rate limiting for SSH to mitigate brute-force attacks.

The configuration includes:

- enabling the firewall service
- allowing only SSH traffic
- removing unused default services
- limiting SSH connection attempts



### Commands

Check if firewalld is installed:
```bash
sudo systemctl status firewalld
```
If firewalld is not installed:
```bash
sudo dnf install firewalld -y
```
Enable and start the firewall service:
```bash
sudo systemctl enable firewalld
sudo systemctl start firewalld
```
Verify that the firewall is running:
```bash
sudo firewall-cmd --state
```

Remove services that are not required on a cloud server:
```bash
sudo firewall-cmd --permanent --remove-service=mdns
sudo firewall-cmd --permanent --remove-service=dhcpv6-client
```
Limit SSH connection attempts to reduce brute-force attacks:
```bash
sudo firewall-cmd --permanent --add-rich-rule='rule service name="ssh" limit value="10/m" accept'
```
This configuration allows:

- SSH connections
- maximum 10 new connections per minute

Reload firewall configuration
```bash
sudo firewall-cmd --reload
```
Verify firewall configuration
```bash
sudo firewall-cmd --list-all
```
Expected output:
```
public
  target: default
  icmp-block-inversion: no
  interfaces:
  sources:
  services: ssh
  ports:
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
        rule service name="ssh" accept limit value="10/m"
```

## 4. Fail2Ban Intrusion Prevention

### Risk

Even after securing SSH configuration and limiting firewall access, attackers may still attempt automated brute-force attacks against the SSH service.

Public servers are frequently scanned by bots attempting thousands of login attempts using common usernames and passwords.

Without additional protection, these repeated attempts may lead to:

- unauthorized access if weak authentication is used
- log flooding
- unnecessary load on the SSH service

Fail2Ban mitigates this risk by automatically banning IP addresses that generate multiple failed login attempts.


### Manual Solution

Fail2Ban was installed and configured to monitor SSH authentication logs.

When an IP address generates multiple failed login attempts within a defined time window, Fail2Ban automatically blocks the IP address using firewall rules.

This provides automated protection against brute-force attacks targeting the SSH service.

### Commands

Install Fail2Ban:
```bash
sudo dnf install fail2ban -y
```
Enable and start the service:

```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```
Create a custom configuration file:

```bash
sudo nano /etc/fail2ban/jail.local
```
Configuration used:

```text
[DEFAULT]

bantime = 1h
findtime = 10m
maxretry = 5
backend = systemd

[sshd]

enabled = true
port = ssh
logpath = /var/log/secure
```

Restart Fail2Ban to apply the configuration:
```bash
sudo systemctl restart fail2ban
```
Verify that Fail2Ban is running:
```bash
sudo systemctl status fail2ban
```
Check active jails:
```bash
sudo fail2ban-client status
```
Check SSH jail status:
```bash
sudo fail2ban-client status sshd
```

## 5. Automatic Security Updates

### Risk

Outdated software packages may contain known security vulnerabilities that can be exploited by attackers.

If security updates are not applied regularly, the system may remain exposed to publicly known exploits.

Manual patch management is often unreliable and may lead to delayed updates or missed security patches.

Automating security updates helps ensure that critical patches are applied in a timely manner.

### Manual Solution

To ensure that security updates are installed automatically, the dnf-automatic package was installed and configured.

This service periodically checks for available updates, downloads them, and applies them automatically without manual intervention.

A systemd timer was enabled to run the update process on a scheduled basis.

### Commands

Install the automatic update package:
```bash
sudo dnf install dnf-automatic -y
```
Edit the configuration file:
```bash
sudo nano /etc/dnf/automatic.conf
```
Modify the following parameters:
```text
download_updates = yes
apply_updates = yes
```
This configuration ensures that the system:

- downloads available updates
- automatically installs them

Enable and start the automatic update timer:
```bash
sudo systemctl enable --now dnf-automatic.timer
```
Verify that the timer is active:
```bash
systemctl status dnf-automatic.timer
```

## 6. System Auditing with auditd

### Risk

Critical system files such as user accounts, password databases, and privilege configurations must be monitored for unauthorized changes.

If these files are modified by an attacker or misconfigured by an administrator, it may lead to privilege escalation or unauthorized system access.

Without proper auditing, such changes may go unnoticed and make incident investigation difficult.

The Linux auditd subsystem provides detailed logging of security-relevant events and allows administrators to track modifications to sensitive system files.

### Manual Solution

The auditd service was installed and configured to monitor critical system files and authentication logs.

Custom audit rules were created to detect changes to important security-related files such as:

- user account database
- password storage
- sudo configuration
- authentication logs

These rules allow the system to record events whenever these files are modified.

### Commands

Install auditd:
```bash
sudo dnf install audit -y
```
Enable and start the audit service:
```bash
sudo systemctl enable auditd
sudo systemctl start auditd
```
Verify that the service is running:
```bash
sudo systemctl status auditd
```

Create custom audit rules:
```bash
sudo nano /etc/audit/rules.d/hardening.rules
```
Add the following rules:
```bash
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_changes
-w /etc/sudoers -p wa -k sudoers_changes
-w /var/log/secure -p wa -k auth_logs
```
Explanation of monitored files:

- /etc/passwd	- user account database
- /etc/shadow -	password storage
- /etc/sudoers -	sudo privilege configuration
- /var/log/secure -	authentication and security logs

Load the new audit rules:
```bash
sudo augenrules --load
```
Alternatively restart the service:
```bash
sudo systemctl restart auditd
```
Verify that the rules are active:
```bash
sudo auditctl -l
```
Check audit logs related to user database changes:
```bash
sudo ausearch -k passwd_changes
```
This command displays audit events associated with modifications to /etc/passwd.

## 7. File Permission Hardening

### Risk

Incorrect file permissions on sensitive system files may allow unauthorized users to read or modify critical configuration data.

Files related to user authentication, privilege management, and SSH access must have strict permissions to prevent information disclosure or privilege escalation.

Improper permissions may allow attackers to access authentication data or modify system configuration.

### Manual Solution

File permissions were verified and adjusted for critical directories and system files.

Particular attention was given to:

• SSH configuration directories
• user authentication files
• privilege configuration files

Ensuring correct ownership and restrictive permissions helps prevent unauthorized access to sensitive system resources.

### Commands

Verify permissions of the user home directory and SSH configuration:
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
If permissions are incorrect, apply the following fixes:
```bash
chmod 755 /home/adrian
chmod 700 /home/adrian/.ssh
chmod 600 /home/adrian/.ssh/authorized_keys
chown -R adrian:adrian /home/adrian/.ssh
```
Verify permissions of critical system files:
```bash
ls -l /etc/passwd
ls -l /etc/shadow
ls -l /etc/sudoers
```
Expected permissions:
```text
/etc/passwd   644
/etc/shadow   600
/etc/sudoers  440
```
If permissions are incorrect, they can be restored using:
```bash
sudo chmod 644 /etc/passwd
sudo chmod 600 /etc/shadow
sudo chmod 440 /etc/sudoers
```

### Permission Model Explanation

Linux file permissions were configured according to common security best practices.

Different files require different levels of access depending on their purpose and sensitivity.

| Path | Permissions | Reason |
|-----|-----|-----|
| /home/adrian | 755 | Allows the owner full access while permitting other users to traverse the directory |
| /home/adrian/.ssh | 700 | Restricts SSH configuration access to the owner only |
| authorized_keys | 600 | Prevents other users from reading or modifying SSH authentication keys |
| /etc/passwd | 644 | User account information must be readable by the system but not writable |
| /etc/shadow | 600 | Contains password hashes and must only be accessible by root |
| /etc/sudoers | 440 | Restricts modification of sudo privileges to prevent privilege escalation |


## 8. Disable Unnecessary Services

### Risk

Running unnecessary services increases the system attack surface.

Each active service may expose additional sockets, system interfaces, or background processes that could potentially contain vulnerabilities.

Disabling services that are not required for the server's intended purpose reduces the number of possible entry points for attackers.

### Manual Solution

The list of running services was inspected using systemctl.

Services that were not required for the operation of the server were identified and disabled.

Examples include services related to hardware event handling and authentication mechanisms that are not used in the current environment.

### Commands

List currently running services:
```bash
systemctl list-units --type=service --state=running
```
Example output some unnecessary services:
```text
acpid.service                 loaded active running ACPI Event Daemon
gssproxy.service              loaded active running GSSAPI Proxy Daemon
systemd-homed.service         loaded active running Home Area Manager
```
Disable the ACPI daemon (not required in cloud environments):
```bash
sudo systemctl disable --now acpid.service
```
Disable GSSAPI proxy (not required without Kerberos or Active Directory integration):
```bash
sudo systemctl disable --now gssproxy.service
```
Disable systemd home directory management service:
```bash
sudo systemctl disable --now systemd-homed.service
```
Verify running services again:
```bash
systemctl list-units --type=service --state=running
```

## Summary

The manual hardening phase established a secure baseline for the Linux server.

Each security control was applied directly on the EC2 instance and validated to ensure the expected behavior before introducing automation.

This approach helped confirm the effectiveness of the configuration changes and provided a clear understanding of how each control affects the system.

After validating the manual configuration, the same security controls were translated into Ansible playbooks to make the hardening process repeatable and easier to manage.

The automation phase of the project is described in the next document.

[⬆ Back to top](#manual-hardening-phase)

---
[← Previous: Threat Model](01-threat-model.md) | 
[Back to README](../README.md) | 
[Next: Ansible Automation →](03-ansible-automation.md)