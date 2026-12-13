# 🔐 Phase 2: System Hardening

## Project Information

- **Project:** Security Operations Center (SOC) Home Lab
- **Date:** December 2026
- **Phase:** 2 - System Hardening
- **Status:** Technical Implementation Completed

## 1. Objective

The objective of this phase was to strengthen the security of the Ubuntu server established during Phase 1 and create a secure system baseline for future Security Operations Center (SOC) activities.

This phase focused on system patching, firewall configuration, secure remote administration, automatic security updates, persistent system logging, and security event monitoring.

The security controls were reviewed and tested to verify their functionality before introducing additional security monitoring and threat detection tools.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host System | Apple MacBook Air |
| Virtualization | UTM / QEMU |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Architecture | ARM64 |
| Hostname | soc-server |
| CPU | 4 Virtual CPUs |
| RAM | 8 GB |
| Storage | Approximately 75 GB Root Filesystem |
| Swap | 4 GB |
| Kernel Version | 6.8.0-155-generic |
| Remote Access | OpenSSH |
| SSH Port | TCP 22 |
| Authentication | ED25519 SSH Key |
| Host Firewall | Uncomplicated Firewall (UFW) |
| System Logging | systemd-journald |
| Automatic Security Updates | unattended-upgrades |

## 3. Pre-Upgrade Backup and Integrity Verification

Before performing system updates, I created a backup of the Ubuntu virtual machine to reduce the risk of data loss or system failure during the upgrade process.

I shut down the virtual machine and located the original UTM virtual machine package. I then created a separate backup copy in a dedicated SOC lab backup directory.

### Backup Information

| Component | Details |
|---|---|
| Original Virtual Machine | SOC-Server-Ubuntu.utm |
| Backup | SOC-Server-Ubuntu-Phase2-PreUpgrade.utm |
| Backup Size | Approximately 6.82 GB |
| Backup Method | Offline Virtual Machine Copy |
| Verification Method | Recursive File Comparison |
| Verification Result | Passed |

### Backup Verification

I used the following command structure from the macOS Terminal to compare the original virtual machine package with the backup.

```bash
diff -qr "<ORIGINAL_VM_PATH>" "<BACKUP_VM_PATH>"
echo $?
```

The actual local file paths have been omitted from this documentation.

During the initial verification attempt, the command returned an error because the original virtual machine was stored within the UTM application container rather than the standard macOS Documents directory.

After identifying the correct location, I repeated the comparison.

### Results

```text
0
```

The exit code of 0 confirmed that no differences were detected between the compared file contents.

This verification increased confidence in the backup before performing system maintenance. A full restoration test was not performed during this phase.

### Security Significance

Creating and verifying backups before implementing system changes supports disaster recovery, operational continuity, and change management.

## 4. System Updates and Kernel Upgrade

I updated the Ubuntu server packages to reduce exposure to known software vulnerabilities and maintain a current operating system environment.

The following commands were used to perform system maintenance.

```bash
sudo apt update
sudo apt upgrade
```

During the upgrade process, Ubuntu installed an updated Linux kernel.

| Component | Version |
|---|---|
| Previous Kernel | 6.8.0-151-generic |
| Updated Kernel | 6.8.0-155-generic |

The system reported that a reboot was required to load the updated kernel.

I restarted the Ubuntu server and verified the running kernel using:

```bash
uname -r
```

### Results

```text
6.8.0-155-generic
```

The updated kernel was successfully loaded following the reboot.

### Security Significance

Regular system patching helps reduce exposure to known vulnerabilities that could otherwise be exploited by unauthorized users or malicious software.

## 5. Post-Upgrade System Health Verification

After restarting the server, I performed additional checks to verify that the system remained operational and that the available package updates had been installed.

### Package Verification

```bash
sudo apt update
apt list --upgradable
```

### System Service Verification

```bash
sudo systemctl --failed --no-pager
```

### Results

- All packages were reported as up to date.
- No additional package upgrades were listed.
- The updated Linux kernel was active.
- No failed systemd units were reported.
- Remote administrative access remained available.

These checks provided evidence that the system upgrade completed without any detected service failures.

## 6. Firewall Configuration and Verification

During Phase 1, I identified that the Uncomplicated Firewall (UFW) was inactive.

An inactive host firewall means that UFW is not enforcing traffic restrictions, which may increase the system's exposure to unauthorized network connections.

To address this finding, I established a firewall configuration that permits SSH administration while denying unsolicited incoming traffic by default.

The firewall configuration was verified using:

```bash
sudo ufw status verbose
```

### Firewall Configuration

| Setting | Configuration |
|---|---|
| Firewall Status | Active |
| Default Incoming Policy | Deny |
| Default Outgoing Policy | Allow |
| Routed Traffic | Disabled |
| Firewall Logging | Enabled (Low) |
| Allowed Service | OpenSSH |
| Allowed Port | TCP 22 |
| IPv4 SSH Access | Allowed |
| IPv6 SSH Access | Allowed |

### Results

- UFW was active.
- Incoming traffic was denied by default.
- Outgoing traffic was permitted by default.
- SSH connections remained permitted.
- Firewall logging was enabled.

### Security Considerations

The current SSH firewall rule permits connections from any reachable source. Although SSH authentication has been hardened, restricting SSH access to trusted source addresses could provide an additional layer of protection in a future phase.

## 7. SSH Key-Based Authentication

To strengthen remote administrative access, I established SSH key-based authentication using an ED25519 key pair.

SSH key-based authentication uses cryptographic keys to authenticate a user rather than relying solely on a traditional account password.

The private key was protected with a passphrase and retained on the macOS host.

I tested remote access using the following command structure:

```bash
ssh -i ~/.ssh/soc_lab_ed25519 \
-o IdentitiesOnly=yes \
-o PreferredAuthentications=publickey \
socadmin@<LAB_SERVER_IP>
```

The actual lab IP address has been omitted from this documentation.

### Results

- ED25519 key-based authentication was successful.
- The private key passphrase was requested.
- An encrypted remote SSH session was established.
- Remote administration remained functional following the system upgrade.

### Security Significance

SSH key-based authentication reduces reliance on account passwords and helps protect against password guessing and credential-based attacks.

Protecting the private key with a passphrase provides an additional layer of security if the key file is obtained by an unauthorized individual.

## 8. SSH Hardening and Authentication Testing

After establishing key-based authentication, I hardened the SSH configuration to reduce the available authentication methods and prevent direct root login.

I verified the effective SSH configuration using:

```bash
sudo sshd -T | grep -E '^(passwordauthentication|pubkeyauthentication|permitrootlogin|kbdinteractiveauthentication) '
```

### Effective SSH Configuration

| Security Setting | Configuration |
|---|---|
| PermitRootLogin | no |
| PubkeyAuthentication | yes |
| PasswordAuthentication | no |
| KbdInteractiveAuthentication | no |

### Password Authentication Testing

To verify that password-based SSH authentication was disabled, I attempted to establish a connection from the macOS Terminal without using public key authentication.

```bash
ssh -o PubkeyAuthentication=no \
-o PreferredAuthentications=password \
-o KbdInteractiveAuthentication=no \
socadmin@<LAB_SERVER_IP>
```

### Results

```text
Permission denied (publickey).
```

The connection was rejected because the server required public key authentication.

### Security Significance

Disabling password authentication reduces exposure to SSH password guessing and brute-force attacks.

Disabling direct root login prevents remote users from authenticating directly as the root account. Administrative activities can instead be performed through an authorized user account using sudo.

Testing both successful and unsuccessful authentication attempts provided evidence that the intended security controls were functioning.

## 9. Automatic Security Updates

To support ongoing vulnerability management, I verified that Ubuntu's unattended-upgrades package was installed and configured to perform automatic security updates.

### Package Verification

```bash
dpkg -l unattended-upgrades
```

The package was installed successfully, as indicated by the installed package status.

### Automatic Update Configuration

```bash
sudo cat /etc/apt/apt.conf.d/20auto-upgrades
```

### Configuration Results

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

These settings configure daily package list updates and unattended upgrade checks.

### Effective Configuration Verification

```bash
apt-config dump | grep -E '^(APT::Periodic|Unattended-Upgrade::Allowed-Origins|Unattended-Upgrade::Origins-Pattern)'
```

I reviewed the effective configuration to verify that the permitted package origins included the Ubuntu security repositories.

### Scheduled Update Verification

```bash
sudo systemctl list-timers --all --no-pager | grep -E 'apt-daily'
```

The following scheduled timers were identified:

- apt-daily.timer
- apt-daily-upgrade.timer

Both timers displayed scheduled execution times.

### Automatic Update Testing

I performed a dry-run test to evaluate the unattended upgrade process without installing additional packages.

```bash
sudo unattended-upgrade --dry-run --debug
```

### Results

```text
InstCount=0 DelCount=0 BrokenCount=0
```

The dry-run completed without reporting broken packages or identifying packages requiring installation or removal.

### Security Significance

Automatic security updates help reduce the amount of time a system remains exposed to known vulnerabilities.

However, automated updates should be supported by regular system health checks, backup procedures, and administrative oversight.

## 10. Persistent System Logging

System logging is an important component of security monitoring because it provides records of system activity, authentication events, service changes, and administrative actions.

I verified the functionality of the systemd journal service using:

```bash
sudo systemctl status systemd-journald --no-pager
```

### Results

```text
Active: active (running)
```

The system journal service was operational and storing journal files under:

```text
/var/log/journal/
```

The service reported a journal storage maximum of approximately 2 GB.

### Log Persistence Verification

I reviewed the available system boot records using:

```bash
sudo journalctl --list-boots --no-pager
```

The output displayed five recorded boot sessions, including the current boot session and four previous sessions.

This confirmed that journal records were retained across multiple system restarts.

### Journal Consistency Verification

I checked the internal consistency of the journal files using:

```bash
sudo journalctl --verify
echo $?
```

### Results

- Journal files returned PASS results.
- Informational warnings concerning unused data entries were displayed.
- No verification failures were reported.
- The command returned an exit code of 0.

The successful verification indicated that no journal consistency failures were detected during the check.

This verification does not independently establish that the logs are tamper-proof.

### Security Significance

Persistent logging supports historical investigations by retaining system activity across reboots.

This is particularly important when investigating security incidents that may have occurred before a system restart.

## 11. Security Log Analysis

After verifying that system logging was operational, I reviewed authentication and privileged administrative activity to become familiar with the security information available within the Ubuntu journal.

### 11.1 SSH Authentication Logs

I reviewed recent SSH service events using:

```bash
sudo journalctl -u ssh.service --no-pager -n 30
```

### Observed Events

- Historical successful password authentication.
- Successful ED25519 public key authentication.
- SSH session creation and termination.
- SSH service reloads and restarts.
- Connections closed during pre-authentication.
- SSH service listening on TCP port 22.

The historical password authentication event occurred before the hardened authentication configuration was verified.

Subsequent public key authentication events provided evidence of successful key-based remote access.

The pre-authentication connection closure events demonstrated that SSH activity could be reviewed even when a connection did not establish an authenticated session.

These events alone do not establish that malicious activity occurred.

### 11.2 Privileged Administrative Activity

I reviewed recent sudo activity using:

```bash
sudo journalctl _COMM=sudo --no-pager -n 25
```

### Observed Events

- Administrative commands executed using sudo.
- Privileged session creation.
- Privileged session termination.
- Executed command paths.
- User account information.
- Command execution timestamps.

The recorded administrative activities corresponded with the system hardening and verification tasks performed during this phase.

### Security Significance

Reviewing authentication and privileged activity logs provides visibility into how a system is being accessed and administered.

These records can support investigations involving unauthorized access, suspicious administrative commands, privilege misuse, and unexpected configuration changes.

## 12. Controlled Security Monitoring Test

To verify that a locally generated security-related event could be recorded and retrieved, I created a controlled test event using the Linux logger utility.

### Test Event Generation

```bash
logger -p authpriv.notice -t SOC-LAB-TEST "Controlled security monitoring test event"
```

The command submitted a message using the authpriv facility, notice priority, and a custom identifier.

### Test Event Retrieval

```bash
sudo journalctl -t SOC-LAB-TEST --no-pager -n 5
```

### Results

```text
soc-server SOC-LAB-TEST: Controlled security monitoring test event
```

The test event was successfully recorded and retrieved from the system journal.

The output above has been simplified to omit the timestamp and process identifier.

### Security Significance

This test demonstrated that a controlled event could be generated, collected, stored, and retrieved for analysis.

The activity established an initial foundation for future security monitoring, centralized log collection, and threat detection.

This test verified local event collection rather than automated threat detection or alert generation.

## 13. Security Baseline Assessment

At the conclusion of this phase, I reviewed the security controls implemented or verified throughout the system hardening process.

| Security Control | Initial Condition | Phase 2 Result |
|---|---|---|
| Host Firewall | Inactive | Active |
| Incoming Traffic | Not restricted by UFW | Denied by default |
| SSH Authentication | Password authentication available | Key-based authentication verified |
| SSH Password Authentication | Available | Disabled |
| Direct Root SSH Login | Not documented | Disabled |
| SSH Keyboard-Interactive Authentication | Not documented | Disabled |
| System Patching | Initial package updates completed | Current at time of verification |
| Linux Kernel | 6.8.0-151-generic | 6.8.0-155-generic |
| Automatic Security Updates | Not previously verified | Configuration and timers verified |
| Persistent Logging | Not previously verified | Verified |
| Journal Consistency | Not previously verified | Passed |
| SSH Activity Monitoring | Not previously reviewed | Verified |
| Privileged Activity Monitoring | Not previously reviewed | Verified |
| Controlled Event Collection | Not previously tested | Successful |
| Virtual Machine Backup | Not previously documented | Created and compared |
| System Health | Not previously assessed for failed units | No failed units reported |

### Remaining Security Considerations

Although the server has an improved security baseline, additional security controls and monitoring capabilities will be evaluated during future phases.

These include:

- Restricting SSH access to trusted source addresses.
- Evaluating Linux audit logging.
- Reviewing log retention requirements.
- Implementing centralized security monitoring.
- Configuring security alerts.
- Performing vulnerability assessments.
- Developing incident detection and response procedures.

System hardening is an ongoing process rather than a one-time activity.

## 14. Technical Skills Demonstrated

- Linux system administration
- Linux system hardening
- Virtual machine backup management
- Backup file comparison and verification
- System patch management
- Linux kernel maintenance
- Post-upgrade system health verification
- Host-based firewall configuration
- Network access control
- SSH key-based authentication
- SSH configuration hardening
- Authentication control testing
- Automatic security update verification
- Vulnerability management fundamentals
- Persistent system logging
- Journal consistency verification
- Authentication log analysis
- Privileged activity monitoring
- Controlled security event generation
- Security baseline assessment
- Technical troubleshooting
- Technical documentation
- Sensitive information redaction

## 15. Lessons Learned

During this phase, I learned that system hardening involves more than installing security tools or changing configuration settings. It also requires verifying that security controls function as intended.

Creating a backup before performing system updates demonstrated the importance of preparing for potential failures before implementing changes.

I also learned that installing an updated Linux kernel does not necessarily mean that the system is actively using it. A reboot and subsequent verification were required to confirm that the updated kernel was running.

Another important lesson was the value of testing both successful and unsuccessful authentication attempts. Successfully connecting with an SSH key demonstrated that authorized access remained available, while the rejected password authentication attempt confirmed that the intended authentication restriction was functioning.

Reviewing SSH and sudo logs helped me understand how authentication events and administrative actions can be used to investigate system activity.

Finally, generating and retrieving a controlled security event demonstrated how system logs can provide the foundation for more advanced security monitoring and threat detection capabilities.

This phase strengthened my understanding of defensive cybersecurity, system administration, security control validation, and the importance of maintaining reliable documentation.

## 16. Supporting Evidence

The supporting screenshots document the configuration, verification, troubleshooting, and security testing performed throughout Phase 2.

The following evidence is organized by security control and technical activity. Each link provides access to a supporting screenshot captured during Phase 2.

### Firewall Configuration and Network Access Control

| Evidence | Screenshot |
|---|---|
| Host firewall configuration | [08 - Firewall Configuration](../screenshots/08-firewall-configuration.png) |
| Firewall and SSH connectivity verification | [09 - Firewall SSH Verification](../screenshots/09-firewall-ssh-verification.png) |

### SSH Authentication and Hardening

| Evidence | Screenshot |
|---|---|
| Successful SSH key-based authentication | [10 - SSH Key Authentication](../screenshots/10-ssh-key-authentication.png) |
| Initial SSH security baseline | [11a - SSH Security Baseline](../screenshots/11a-ssh-security-baseline.png) |
| SSH hardening verification | [11b - SSH Hardening Verification](../screenshots/11b-ssh-hardening-verification.png) |

### Persistent Logging Configuration

| Evidence | Screenshot |
|---|---|
| Initial journal service status | [12 - Journald Service Status](../screenshots/12-journald-service-status.png) |
| Persistent logging configuration | [13 - Journald Logging Configuration](../screenshots/13-journald-logging-configuration.png) |
| Journal service status after configuration | [14 - Journald Post-Configuration Status](../screenshots/14-journald-post-configuration-status.png) |
| Journal configuration verification | [15 - Journal Configuration Verified](../screenshots/15-journal-configuration-verified.png) |
| Security logging validation | [16 - Security Logging Validation](../screenshots/16-security-logging-validation.png) |
| Persistent logging verification | [17 - Persistent Logging Verified](../screenshots/17-persistent-logging-verified.png) |

### Firewall Logging and Controlled Testing

| Evidence | Screenshot |
|---|---|
| Firewall logging status | [18 - Firewall Logging Status](../screenshots/18-firewall-logging-status.png) |
| Controlled blocked connection test | [19 - Blocked Connection Test](../screenshots/19-blocked-connection-test.png) |
| Recorded firewall block event | [20 - Firewall Block Event Verified](../screenshots/20-firewall-block-event-verified.png) |

### System Security Baseline

| Evidence | Screenshot |
|---|---|
| Listening network ports | [21 - Listening Ports Baseline](../screenshots/21-listening-ports-baseline.png) |
| Running system services | [22 - Running Services Baseline](../screenshots/22-running-services-baseline.png) |
| Administrative access review | [23 - Administrative Access Baseline](../screenshots/23-administrative-access-baseline.png) |
| Pending package updates | [24 - Pending Package Updates Baseline](../screenshots/24-pending-package-updates-baseline.png) |

### Patch Management and Backup Verification

| Evidence | Screenshot |
|---|---|
| Package upgrade simulation | [25 - Package Upgrade Simulation](../screenshots/25-package-upgrade-simulation.png) |
| Available disk space verification | [26 - Pre-Upgrade Disk Space Validation](../screenshots/26-pre-upgrade-disk-space-validation.png) |
| Backup file comparison and verification | [27 - Backup Integrity Verification](../screenshots/27-backup-integrity-verification.png) |
| Completed system upgrade | [28 - System Upgrade Completed](../screenshots/28-system-upgrade-completed.png) |
| Updated kernel verification | [29 - Post-Upgrade Kernel Verification](../screenshots/29-post-upgrade-kernel-verification.png) |
| Package update verification | [30 - Post-Upgrade Package Verification](../screenshots/30-post-upgrade-package-verification.png) |
| System service health verification | [31 - Post-Upgrade Service Health](../screenshots/31-post-upgrade-service-health.png) |

### Post-Upgrade Security Validation

| Evidence | Screenshot |
|---|---|
| Firewall configuration verification | [32 - Post-Upgrade Firewall Verification](../screenshots/32-post-upgrade-firewall-verification.png) |
| Successful SSH key authentication | [33 - Post-Upgrade SSH Key Authentication](../screenshots/33-post-upgrade-ssh-key-authentication.png) |
| Effective SSH security configuration | [34 - Post-Upgrade SSH Security Configuration](../screenshots/34-post-upgrade-ssh-security-configuration.png) |
| Rejected SSH password authentication | [35 - Post-Upgrade SSH Password Rejection](../screenshots/35-post-upgrade-ssh-password-rejection.png) |

### Automatic Security Updates

| Evidence | Screenshot |
|---|---|
| Unattended-upgrades package verification | [36 - Unattended Upgrades Package Verification](../screenshots/36-unattended-upgrades-package-verification.png) |
| Automatic update configuration | [37 - Automatic Update Configuration](../screenshots/37-automatic-update-configuration.png) |
| Security update repository verification | [38 - Security Update Repository Verification](../screenshots/38-security-update-repository-verification.png) |
| Scheduled automatic update timers | [39 - Automatic Update Timers](../screenshots/39-automatic-update-timers.png) |
| Unattended upgrade dry-run test | [40 - Unattended Upgrades Dry Run](../screenshots/40-unattended-upgrades-dry-run.png) |

### System Journal Verification

| Evidence | Screenshot |
|---|---|
| System journal service verification | [41 - System Journal Service Verification](../screenshots/41-system-journal-service-verification.png) |
| Persistent journal storage verification | [42 - Persistent Log Storage Verification](../screenshots/42-persistent-log-storage-verification.png) |
| Journal file consistency verification | [43 - Journal Log Integrity Verification](../screenshots/43-journal-log-integrity-verification.png) |

### Security Log Analysis

| Evidence | Screenshot |
|---|---|
| SSH authentication log analysis | [44 - SSH Authentication Log Monitoring](../screenshots/44-ssh-authentication-log-monitoring.png) |
| Privileged administrative activity analysis | [45 - Privileged Command Log Monitoring](../screenshots/45-privileged-command-log-monitoring.png) |

### Controlled Security Monitoring Test

| Evidence | Screenshot |
|---|---|
| Controlled security event generation and retrieval | [46 - Test Event Generation Validation](../screenshots/46-test-event-generation-validation.png) |

---

[View All Supporting Screenshots](../screenshots)

### Security and Privacy Considerations

Screenshots are intended to demonstrate technical skills and provide evidence of completed lab activities.

Sensitive information, including personal usernames, local file paths, network addresses, SSH key fingerprints, machine identifiers, and boot identifiers, is redacted where appropriate before public disclosure.

Private SSH keys, passwords, passphrases, and other authentication secrets are not included in the public repository.

All activities were conducted within a personally controlled lab environment for educational and professional development purposes.

## 17. Next Steps

The next phase will focus on expanding the security monitoring and threat detection capabilities of the SOC home lab.

Planned activities include:

- [ ] Evaluate centralized security monitoring solutions
- [ ] Verify software compatibility with the ARM64 lab environment
- [ ] Deploy a compatible security monitoring solution
- [ ] Configure security log collection
- [ ] Establish security monitoring dashboards
- [ ] Configure and test security alerts
- [ ] Generate controlled security events
- [ ] Analyze detected security activity
- [ ] Document findings and troubleshooting procedures

---

[Previous Phase: Lab Infrastructure](01-lab-infrastructure.md)

[Return to Project Overview](../README.md)
