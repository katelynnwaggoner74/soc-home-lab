# 🖥️ Phase 1: Lab Infrastructure

## Project Information

- **Project:** Security Operations Center (SOC) Home Lab
- **Date:** December 3, 2026
- **Phase:** 1 - Lab Infrastructure
- **Status:** Completed

## 1. Objective

The objective of this phase was to establish a virtualized Linux server environment that will serve as the foundation for my Security Operations Center (SOC) home lab.

This environment will allow me to develop practical experience in Linux administration, system hardening, network security, security monitoring, threat detection, and incident response.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host System | Apple MacBook Air |
| Virtualization | QEMU |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Architecture | ARM64 |
| Hostname | soc-server |
| CPU | 4 Virtual CPUs |
| RAM | 8 GB |
| Storage | Approximately 75 GB Root Filesystem |
| Swap | 4 GB |
| Remote Access | OpenSSH |
| SSH Port | TCP 22 |

## 3. Virtual Machine Deployment

I deployed an Ubuntu Server virtual machine using QEMU on my MacBook Air.

Ubuntu Server was selected to provide a Linux-based environment for practicing server administration and defensive cybersecurity techniques.

The virtual machine was allocated CPU, memory, and storage resources to support the initial lab environment and future security tools.

## 4. System Configuration and Verification

After installing Ubuntu Server, I configured the server hostname, reviewed system resources, and updated the operating system packages.

The following commands provide useful methods for verifying and maintaining the server.

| Command | Purpose |
|---|---|
| `hostnamectl` | Displays hostname and system information |
| `lscpu` | Displays CPU information |
| `free -h` | Displays memory and swap usage |
| `df -h` | Displays filesystem storage usage |
| `ip a` | Displays network interfaces and IP addresses |
| `sudo apt update` | Refreshes package information |
| `sudo apt upgrade` | Installs available package updates |

### Results

- Ubuntu Server was successfully deployed.
- The server hostname was configured.
- System resources were reviewed.
- Network connectivity was established.
- No immediately available package updates were reported.

## 5. SSH Remote Administration

I established remote access to the Ubuntu server using Secure Shell (SSH).

SSH provides an encrypted communication channel for remotely administering a system.

### SSH Service Verification

I checked the status of the SSH service using:

```bash
sudo systemctl status ssh
```

The SSH service initially displayed an inactive status. I investigated further by checking the SSH socket.

```bash
sudo systemctl status ssh.socket
```

The SSH socket was active and listening on TCP port 22.

### Findings

Ubuntu was using socket-based activation for SSH. This allows systemd to start the SSH service when an incoming connection requires it.

An inactive SSH service did not necessarily indicate that SSH was unavailable.

## 6. SSH Host Fingerprint Verification

Before establishing remote access, I retrieved the server's ED25519 host key fingerprint.

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

I compared the server fingerprint with the fingerprint presented by my SSH client during the initial connection.

This verification helps confirm the identity of the remote server and reduces the risk of connecting to an impersonated system.

## 7. Remote Connection Testing

From the macOS Terminal, I initiated an SSH connection to the Ubuntu server.

```bash
ssh socadmin@<LAB_SERVER_IP>
```

The actual lab IP address has been omitted from this documentation.

### Troubleshooting

During the initial connection attempt, the SSH client reported that the connection had been closed by the remote server.

A subsequent connection attempt successfully established an SSH session.

The exact cause of the initial disconnection was not confirmed.

### Results

- SSH host fingerprint verified.
- Remote server identity confirmed.
- SSH connection successfully established.
- Ubuntu server accessible through macOS Terminal.

## 8. Initial Security Assessment

Before implementing additional security controls, I checked the status of the Ubuntu firewall.

```bash
sudo ufw status verbose
```

### Findings

```text
Status: inactive
```

The Uncomplicated Firewall (UFW) was inactive at the time of the assessment.

### Security Risk

An inactive host firewall means that UFW is not enforcing inbound and outbound traffic restrictions. This may increase exposure to unauthorized network connections, depending on other network security controls.

### Recommended Remediation

- Configure firewall rules.
- Permit authorized SSH connections.
- Enable UFW.
- Verify firewall functionality.
- Confirm that authorized remote access remains available.

These actions will be addressed during Phase 2: System Hardening.

## 9. Technical Skills Demonstrated

- Virtual machine deployment
- Linux server installation
- Linux system administration
- System resource verification
- Package management
- Network configuration verification
- SSH remote administration
- SSH host fingerprint verification
- Technical troubleshooting
- Initial security assessment
- Technical documentation

## 10. Lessons Learned

During this phase, I learned how to establish a virtualized Linux server and configure remote administrative access.

One important lesson was understanding the difference between an SSH service and an SSH socket. Initially, the inactive SSH service appeared to indicate a problem, but further investigation showed that the SSH socket was actively listening for incoming connections.

I also learned the importance of verifying SSH host fingerprints before trusting a remote system and reviewing existing security controls before implementing changes.

This phase helped me develop a foundation for troubleshooting, system administration, and defensive security.

## 11. Supporting Evidence

Screenshots will be collected and added to demonstrate:

- Ubuntu Server deployment
- System resource verification
- SSH socket status
- SSH host fingerprint verification
- Successful remote SSH connection
- Initial firewall status

Sensitive information will be removed before screenshots are published.

## 12. Next Steps

Phase 2: System Hardening

- [ ] Configure and enable UFW firewall
- [ ] Configure SSH key authentication
- [ ] Harden SSH configuration
- [ ] Configure security logging
- [ ] Establish a secure system baseline

---

[Return to Project Overview](../README.md)
