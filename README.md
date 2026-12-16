# 🛡️ Security Operations Center (SOC) Home Lab
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![OS](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420)
![Focus](https://img.shields.io/badge/Focus-Cybersecurity-blue)

## 📖 Project Overview

This project documents my journey in building a hands-on Security Operations Center (SOC) home lab to strengthen my practical cybersecurity skills.

The lab is designed to simulate a security monitoring environment where I can practice Linux administration, system hardening, network security, log analysis, threat detection, and incident response.

The initial lab infrastructure and system hardening phases have been completed, establishing a secure foundation for centralized security monitoring and future threat detection activities.

An additional credential recovery and security maintenance milestone (Phase 2.1) has also been completed. Secure administrative access was restored through SSH key rotation, followed by package maintenance, a controlled restart, and verification of existing security controls.

The SIEM readiness assessment and resource optimization milestone (Phase 3.1) has also been completed. This phase included evaluating system architecture, establishing baseline resource utilization, and increasing the primary virtual machine's memory allocation from 8 GiB to 10 GiB to better support future security monitoring capabilities.

Phase 3.2 focuses on SIEM platform selection and deployment preparation. A pre-SIEM virtual machine backup was created and validated to establish a recovery point before deployment. System health, resource availability, SSH authentication, and firewall configurations were verified as part of the preparation process.

A comprehensive pre-deployment system baseline was established through verification of network connectivity, firewall configuration and logging, system health, listening ports, resource availability, time synchronization, and installation utility availability. These activities provide a documented reference point for troubleshooting, evaluating system changes, and identifying unexpected behavior following SIEM deployment.

Original technical evidence was privately preserved, while separate publication copies were reviewed and sanitized to protect sensitive information. SHA-256 checksum manifests were generated and independently verified for both evidence sets. All seven final publication evidence files successfully passed post-transfer integrity verification, supporting a controlled, reproducible, and security-conscious documentation process.

Implemented security controls and capabilities include:

- Host-based firewall configuration and network access control
- SSH key-based authentication and secure remote administration
- SSH configuration hardening and password authentication restrictions
- Persistent system and security logging
- Firewall event monitoring and controlled security testing
- System security baseline assessment
- Patch management and backup integrity verification
- Automated security updates
- SSH authentication and privileged activity log analysis
- SSH credential recovery, key rotation, and revocation
- macOS Keychain integration and secure SSH alias configuration
- System resource assessment and virtual machine memory optimization
- Pre-deployment virtual machine backup creation and validation
- SSH socket activation verification and service troubleshooting
- System health assessment, security control verification, and technical documentation
- Secure evidence collection and transfer using SSH and SCP, including post-restart security validation
- Comprehensive pre-deployment security baseline establishment
- Network connectivity and listening port verification
- System time and NTP synchronization validation
- Installation dependency and utility verification
- Sensitive information identification and controlled evidence redaction
- Private preservation of original technical evidence
- SHA-256 cryptographic checksum generation and verification
- Post-transfer evidence integrity validation
- Separation of private evidence and sanitized public documentation
- Security deployment readiness assessment

The next phase of this project will focus on deploying a compatible Security Information and Event Management (SIEM) solution, centralizing security logs, configuring dashboards, and establishing security alerting capabilities.

## 🎯 Project Objectives

- Build and configure a virtualized cybersecurity lab.
- Develop practical Linux administration skills.
- Implement system and network security controls.
- Configure secure remote access.
- Deploy a Security Information and Event Management (SIEM) solution.
- Monitor and analyze security events.
- Practice threat detection and incident response.
- Document technical procedures and troubleshooting.

## 💻 Lab Environment

### Primary SOC Server

| Component | Configuration |
|---|---|
| Host System | Apple MacBook Air |
| Virtualization | UTM / QEMU |
| Virtual Machine | SOC-Server-Ubuntu |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Hostname | soc-server |
| Architecture | ARM64 |
| CPU | 4 Virtual CPUs |
| RAM | 10 GiB |
| Storage | 75 GiB Root Filesystem |
| Swap | 4 GiB |
| Remote Access | OpenSSH |
| Purpose | Primary SOC and security monitoring environment |

### Pre-SIEM Backup Virtual Machine

| Component | Configuration |
|---|---|
| Virtual Machine | SOC-Server-Ubuntu-Pre-SIEM-Backup |
| Virtualization | UTM / QEMU |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Architecture | ARM64 |
| CPU | 4 Virtual CPUs |
| RAM | 8 GiB |
| Storage | 75 GiB Root Filesystem |
| Swap | 4 GiB |
| Status | Validated and powered off |
| Purpose | Pre-deployment recovery point |

The primary SOC server was upgraded from 8 GiB to 10 GiB of allocated memory during Phase 3.1. The pre-SIEM backup retains its original 8 GiB memory configuration and was successfully booted and validated during Phase 3.2.

The backup virtual machine remains powered off during normal lab operations to conserve host resources and prevent potential network identity conflicts. Environment

| Component | Configuration |
|---|---|
| Host System | Apple MacBook Air |
| Virtualization | QEMU |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Hostname | soc-server |
| Architecture | ARM64 |
| CPU | 4 Virtual CPUs |
| RAM | 10 GB |
| Storage | 75 GB Root Filesystem |
| Swap | 4 GB |
| Remote Access | OpenSSH |


## 🏗️ Current Lab Architecture

```mermaid
flowchart TD
    A[MacBook Air - Host System]
    B[UTM / QEMU Virtualization]
    C[SSH Key-Based Remote Administration]
    D["Primary Ubuntu SOC Server<br/>ARM64 | 4 vCPU | 10 GiB RAM"]
    N["Pre-SIEM Backup VM<br/>ARM64 | 4 vCPU | 8 GiB RAM<br/>Validated - Powered Off"]

    A --> B
    A -->|Secure SSH| C
    B --> D
    B --> N
    C --> D

    subgraph Security_Controls[Implemented Security Controls]
        E[UFW Firewall]
        F[SSH Hardening]
        G[Persistent System Logging]
        H[Automated Security Updates]
        I[System Security Baseline]
    end

    D --> E
    D --> F
    D --> G
    D --> H
    D --> I

    E --> J[Local Security Log Analysis]
    F --> J
    G --> J

    J -.-> K[Future SIEM Deployment]
    K -.-> L[Security Dashboards and Alerting]
    L -.-> M[Threat Detection and Incident Response]

    classDef completed fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef planned fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef backup fill:#dbeafe,stroke:#2563eb,color:#1e3a8a

    class A,B,C,D,E,F,G,H,I,J completed
    class K,L,M planned
    class N backup
```

**Architecture Legend:**

- Green: Implemented and operational components
- Blue: Validated backup and recovery environment
- Yellow: Planned capabilities for future phases
- Solid arrows: Existing connections and relationships
- Dashed arrows: Planned integrations

**Backup and Recovery Strategy:**

The pre-SIEM backup virtual machine provides a validated recovery point before SIEM deployment. The backup retains the original 8 GiB memory allocation and is maintained in a powered-off state to preserve the recovery environment and prevent potential network or system identity conflicts with the primary SOC server.

The primary SOC server operates with an increased memory allocation of 10 GiB to support future centralized security monitoring and SIEM deployment.



## 🛠️ Technical Skills

### 🔗 Skills Demonstrated

#### Infrastructure and Linux Administration
- Virtual machine deployment and configuration
- Linux server installation and administration
- System resource verification
- Network connectivity troubleshooting
- Package management and system updates
- Virtual machine backup and integrity verification
- Post-upgrade system health validation
- Virtual machine memory allocation and resource optimization
- Pre-deployment system health and resource assessment
- Systemd service and socket activation troubleshooting
- SSH service lifecycle and listening port verification
- Virtual machine recovery environment validation
- Disaster recovery and rollback preparation

#### System Hardening and Access Control
- Linux system hardening
- UFW firewall configuration and management
- Host-based network access control
- SSH remote administration
- SSH host fingerprint verification
- SSH key-based authentication
- SSH security configuration hardening
- Password authentication restriction and validation
- Administrative access review
- Network port and running service assessment
- System security baseline assessment

#### SSH Credential Recovery and Management
- Passphrase-protected ED25519 key generation
- SHA-256 public key fingerprint verification
- SSH credential recovery through local console access
- SSH key rotation and removal of retired authorized keys
- macOS Keychain and SSH agent integration
- SSH connection alias configuration
- Secure file transfer using SCP
- Linux evidence file permission management

#### Patch and Vulnerability Management
- Pending package update assessment
- Package upgrade simulation
- Pre-upgrade resource validation
- Operating system and kernel updates
- Automated security update configuration
- Unattended-upgrades verification and testing
- Post-upgrade security control validation

#### Security Logging and Monitoring
- Systemd-journald configuration and administration
- Persistent security log storage
- Journal file consistency verification
- Firewall event monitoring and analysis
- SSH authentication log analysis
- Privileged command activity monitoring
- Controlled security event generation
- Security event retrieval and validation

#### SIEM Readiness and Deployment Preparation
- ARM64 architecture compatibility assessment
- SIEM platform resource requirement evaluation
- Baseline system resource utilization assessment
- Pre-SIEM virtual machine backup creation and validation
- Deployment risk mitigation and recovery planning
- Pre-deployment firewall and SSH security control verification
- Primary and backup environment configuration verification
- External network resource accessibility verification
- System time and NTP synchronization validation
- Installation dependency and utility version verification
- Comprehensive pre-deployment security readiness assessment
  
#### Security Documentation and Verification
- Technical procedure documentation
- Security control testing and verification
- Security evidence collection
- Sensitive information redaction
- GitHub repository management
- Infrastructure architecture documentation
- Remote evidence collection using SSH
- Secure evidence transfer and local file permission verification
- Backup validation and recovery environment documentation
- Technical command reference development and maintenance
- Pre-deployment baseline documentation
- Captured command output accuracy and completeness validation
- Controlled evidence publication using Git version control


#### Evidence Preservation and Integrity Verification
- Private preservation of original technical evidence
- Separation of original evidence and sanitized publication copies
- Controlled evidence sanitization without modifying original records
- SHA-256 cryptographic checksum generation
- Independent checksum manifest generation and verification
- Post-transfer evidence integrity validation
- Cryptographic hash comparison following controlled redaction
  
### 📈 Skills in Development

- SIEM deployment and administration
- Centralized security log collection
- Security dashboard configuration
- Security alert configuration
- Security event correlation
- Threat detection and analysis
- Security alert triage
- Incident investigation and response
- Incident investigation reporting
- Security automation

## 📋 Project Roadmap

### Phase 1: Lab Infrastructure
**Status: Completed — December 3, 2026**

- [x] Deploy Ubuntu Server
- [x] Configure server hostname
- [x] Verify CPU, memory, and storage
- [x] Update operating system packages
- [x] Verify network connectivity
- [x] Establish SSH remote access
- [x] Verify SSH host fingerprint
- [x] Create GitHub repository
- [x] Document initial firewall baseline
- [x] Collect and verify supporting screenshots
- [x] Complete Phase 1 technical documentation

📄 [View Phase 1 Documentation](documentation/01-lab-infrastructure.md)

### Phase 2: System Hardening

**Status: Completed — December 12, 2026**

- [x] Verify initial firewall status
- [x] Configure and enable UFW firewall
- [x] Verify firewall rules and SSH connectivity
- [x] Configure SSH key-based authentication
- [x] Harden SSH security configuration
- [x] Restrict SSH password authentication
- [x] Configure persistent system and security logging
- [x] Enable and verify firewall logging
- [x] Perform controlled firewall security testing
- [x] Establish a system security baseline
- [x] Review listening network ports
- [x] Review running system services
- [x] Review administrative access
- [x] Assess pending package updates
- [x] Perform package upgrade simulation
- [x] Verify pre-upgrade disk space
- [x] Create and verify virtual machine backup
- [x] Perform operating system and kernel updates
- [x] Verify post-upgrade system health
- [x] Validate post-upgrade security controls
- [x] Configure automated security updates
- [x] Verify automatic update timers
- [x] Perform unattended-upgrades dry-run testing
- [x] Verify persistent journal storage
- [x] Verify journal file consistency
- [x] Analyze SSH authentication logs
- [x] Analyze privileged administrative activity
- [x] Generate and retrieve controlled security events
- [x] Collect and redact supporting security evidence
- [x] Complete Phase 2 technical documentation

📄 [View Phase 2 Documentation](documentation/02-system-hardening.md)

### Phase 2.1: SSH Credential Recovery and Security Maintenance

**Status: Completed — December 13, 2026**

- [x] Recover administrative access through the local virtual machine console
- [x] Generate a replacement passphrase-protected ED25519 key pair
- [x] Transfer and verify the replacement public key fingerprint
- [x] Back up existing authorized keys
- [x] Verify replacement key authentication
- [x] Remove the original key from active authorization
- [x] Configure and verify macOS Keychain and SSH agent integration
- [x] Configure and test the SSH connection alias
- [x] Review and install available package updates
- [x] Perform a controlled server restart
- [x] Verify system health and SSH connectivity after restart
- [x] Validate firewall and SSH authentication settings
- [x] Collect, protect, and review verification evidence
- [x] Transfer evidence securely using SCP
- [x] Complete Phase 2.1 technical documentation
- [x] Publish supporting evidence

📄 [View Phase 2.1 Documentation](documentation/02.1-ssh-recovery-and-maintenance.md)

📂 [View Phase 2.1 Supporting Evidence](evidence/phase-2.1/)

### Phase 3: Security Monitoring

**Status: In Progress**

- [x] Phase 3.1 – SIEM Readiness Assessment and Resource Optimization
- [ ] Phase 3.2 – SIEM Platform Selection and Deployment Preparation
- [ ] Phase 3.3 – SIEM Deployment and Initial Configuration

- [x] Assess SIEM compatibility with ARM64 architecture
- [x] Evaluate system resource requirements
- [x] Establish baseline system resource utilization
- [x] Increase primary virtual machine memory allocation from 8 GiB to 10 GiB
- [ ] Select a compatible SIEM solution
- [x] Create a pre-deployment virtual machine backup
- [x] Validate the pre-SIEM backup environment
- [x] Verify backup system health and resource availability
- [x] Verify backup firewall and SSH security controls
- [x] Troubleshoot and verify SSH socket activation
- [x] Return the backup virtual machine to a powered-off state
- [x] Verify primary SOC server health and resource availability
- [x] Collect pre-deployment supporting evidence
- [x] Verify final pre-deployment network connectivity
- [x] Verify firewall configuration and logging
- [x] Verify system health and failed services
- [x] Document listening ports and network services
- [x] Verify CPU, memory, swap, and storage availability
- [x] Verify system time and NTP synchronization
- [x] Verify installation utility availability and versions
- [x] Establish final pre-deployment system baseline
- [x] Privately preserve original technical evidence
- [x] Restrict local evidence file and directory permissions
- [x] Review publication evidence for sensitive information
- [x] Complete controlled evidence redaction
- [x] Generate separate SHA-256 checksum manifests
- [x] Verify original evidence integrity
- [x] Verify sanitized publication evidence integrity
- [x] Transfer publication evidence into the local Git repository
- [x] Complete post-transfer SHA-256 integrity verification
- [x] Update Phase 3.2 evidence README
- [x] Create Phase 3.2 technical documentation
- [x] Update the technical command reference
- [ ] Finalize Phase 3.2 documentation and repository updates
- [ ] Deploy and configure the SIEM solution
- [ ] Verify SIEM service health
- [ ] Configure centralized security log collection
- [ ] Integrate SSH authentication logs
- [ ] Integrate firewall security logs
- [ ] Integrate system and administrative activity logs
- [ ] Verify security event ingestion
- [ ] Configure security dashboards
- [ ] Establish security alerting rules
- [ ] Validate security monitoring functionality
- [ ] Collect and redact supporting screenshots
- [ ] Complete Phase 3 technical documentation


### Phase 4: Threat Detection and Incident Response

**Status: Planned**

- [ ] Generate controlled security events
- [ ] Simulate unauthorized authentication attempts
- [ ] Detect suspicious administrative activity
- [ ] Investigate security alerts
- [ ] Perform security alert triage
- [ ] Analyze and correlate security events
- [ ] Develop incident timelines
- [ ] Classify security incidents
- [ ] Document incident response procedures
- [ ] Create incident investigation reports
- [ ] Document findings and lessons learned
- [ ] Collect and redact supporting evidence
- [ ] Complete Phase 4 technical documentation

## 📂 Project Documentation

This repository contains technical documentation, configuration procedures, security control verification, troubleshooting notes, and supporting evidence collected throughout the development of the SOC home lab.

### 📄 Technical Documentation

| Phase | Documentation | Status |
| --- | --- | --- |
| Phase 1 | [Lab Infrastructure](documentation/01-lab-infrastructure.md) | ✅ Completed |
| Phase 2 | [System Hardening](documentation/02-system-hardening.md) | ✅ Completed |
| Phase 2.1 | [SSH Credential Recovery and Security Maintenance](documentation/02.1-ssh-recovery-and-maintenance.md) | ✅ Completed |
| Phase 3 | Security Monitoring | 🔄 In Progress |
| Phase 3.1 | [SIEM Readiness Assessment and Resource Optimization](documentation/03.1-siem-readiness-assessment.md) | ✅ Completed |
| Phase 3.2 | [SIEM Platform Selection and Deployment Preparation](documentation/03.2-siem-platform-selection-and-deployment-preparation.md) | 🔄 In Progress |
| Phase 3.3 | SIEM Deployment and Initial Configuration | ⏳ Upcoming |
| Phase 4 | Threat Detection and Incident Response | 📋 Planned |

### 📸 Supporting Evidence

Supporting screenshots are organized chronologically and referenced throughout the technical documentation to demonstrate configuration, implementation, testing, and verification.

[View Supporting Screenshots](screenshots/)

Supporting evidence includes:

- Server configuration and system resource verification
- Network configuration and connectivity testing
- Firewall configuration and security control verification
- SSH key-based authentication and security hardening
- System security baseline assessments
- Patch management and automated security updates
- Persistent system and security logging
- Authentication and administrative activity log analysis
- Controlled security event generation and validation

#### Phase 2.1 – SSH Credential Recovery and Security Maintenance

Phase 2.1 also includes reviewed text-based verification evidence collected after credential rotation, package maintenance, and a controlled server restart.

| Evidence | Description |
|---|---|
| [System Health](evidence/phase-2.1/post-reboot-health.txt) | System uptime and failed service verification |
| [Firewall Verification](evidence/phase-2.1/post-reboot-firewall.txt) | UFW status, logging, and traffic policies |
| [SSH Security Verification](evidence/phase-2.1/post-reboot-ssh.txt) | Effective SSH authentication settings |

[View All Phase 2.1 Supporting Evidence](evidence/phase-2.1/)

#### Phase 3.1 – SIEM Readiness and Resource Optimization

Phase 3.1 includes baseline and post-upgrade verification evidence collected during the SIEM readiness assessment and virtual machine memory upgrade from 8 GiB to 10 GiB.

| Evidence | Description |
| --- | --- |
| [Operating System Information](evidence/phase-3.1/os-information.txt) | Ubuntu version and operating system identification |
| [System Architecture](evidence/phase-3.1/architecture.txt) | ARM64 architecture verification |
| [Baseline System Resources](evidence/phase-3.1/system-resources.txt) | Pre-upgrade CPU, memory, swap, and storage utilization |
| [Baseline System Health](evidence/phase-3.1/system-health.txt) | Pre-upgrade failed service verification |
| [Post-Upgrade Resources](evidence/phase-3.1/post-upgrade-resources.txt) | Resource verification following memory upgrade |
| [Post-Upgrade System Health](evidence/phase-3.1/post-upgrade-health.txt) | System uptime and failed service verification |
| [Post-Upgrade Firewall](evidence/phase-3.1/post-upgrade-firewall.txt) | UFW status, logging, and traffic policies |
| [Post-Upgrade SSH Security](evidence/phase-3.1/post-upgrade-ssh.txt) | SSH service status and effective authentication settings |

[View All Phase 3.1 Supporting Evidence](evidence/phase-3.1/)

#### Phase 3.2 – SIEM Platform Selection and Deployment Preparation

Phase 3.2 includes pre-deployment verification evidence collected during virtual machine backup validation, recovery environment testing, SSH troubleshooting, and primary SOC server readiness verification. This evidence documents the condition of both environments before SIEM deployment.

Additional evidence was collected on December 14–15, 2026, to establish a comprehensive pre-deployment system baseline. Original evidence was privately preserved, while separate publication copies were sanitized to protect sensitive information. Separate SHA-256 checksum manifests were generated and verified for both evidence sets.

| Evidence | Description |
| --- | --- |
| [Backup System Resources](evidence/phase-3.2/backup-system-resources.txt) | Backup virtual machine resource verification |
| [Backup System Health](evidence/phase-3.2/backup-system-health.txt) | Backup environment system health verification |
| [Backup Firewall](evidence/phase-3.2/backup-firewall.txt) | Backup environment firewall verification |
| [Backup SSH Activation](evidence/phase-3.2/backup-ssh-activation.txt) | SSH service and socket activation verification |
| [Backup SSH Hardening](evidence/phase-3.2/backup-ssh-hardening.txt) | Backup environment SSH security configuration verification |
| [Primary System Resources](evidence/phase-3.2/primary-system-resources.txt) | Primary SOC server resource verification before SIEM deployment |
| [Primary System Health](evidence/phase-3.2/primary-system-health.txt) | Primary SOC server health verification before SIEM deployment |
| [Pre-Deployment Connectivity](evidence/phase-3.2/pre-deployment-connectivity.txt) | Network connectivity and external resource accessibility verification |
| [Pre-Deployment Firewall](evidence/phase-3.2/pre-deployment-firewall.txt) | Firewall configuration, logging, and traffic policy verification |
| [Pre-Deployment System Health](evidence/phase-3.2/pre-deployment-health.txt) | System health and failed service verification |
| [Pre-Deployment Listening Ports](evidence/phase-3.2/pre-deployment-ports.txt) | Listening ports and network service baseline |
| [Pre-Deployment System Resources](evidence/phase-3.2/pre-deployment-resources.txt) | CPU, memory, swap, and storage availability |
| [Pre-Deployment Time Synchronization](evidence/phase-3.2/pre-deployment-time-sync.txt) | UTC configuration and NTP synchronization verification |
| [Pre-Deployment Installation Utilities](evidence/phase-3.2/pre-deployment-utilities.txt) | Installation utility availability and version verification |
| [SHA-256 Checksum Manifest](evidence/phase-3.2/SHA256SUMS.txt) | Cryptographic integrity verification manifest for the seven final publication evidence files |

All seven final publication evidence files successfully passed SHA-256 integrity verification following transfer into the local Git repository.

Original evidence and its corresponding checksum manifest remain privately preserved outside the public repository. Only sanitized publication evidence and its corresponding checksum manifest are intended for public release.

[View Phase 3.2 Evidence Preservation and Integrity Documentation](evidence/phase-3.2/README.md)

[View All Phase 3.2 Supporting Evidence](evidence/phase-3.2/)

### 🔍 Documentation Standards

Throughout this project, I document the following:

- Technical objectives and implementation procedures
- Commands and configuration changes
- Expected and observed results
- Security control testing and validation
- Troubleshooting procedures and resolutions
- Supporting screenshots and technical evidence
- Security considerations and lessons learned
- Pre-deployment system baselines and readiness assessments
- Backup creation, recovery preparation, and validation procedures
- Private preservation of original technical evidence
- Sensitive information identification and controlled evidence redaction
- Separation of original evidence and sanitized publication copies
- SHA-256 checksum manifest generation and cryptographic integrity verification
- Post-transfer evidence integrity validation

Sensitive information is reviewed and redacted where appropriate before being published to this repository.

## 🔐 Ethical Use

All security testing and simulations conducted within this project are intended for educational purposes and will be performed in authorized, controlled lab environments.

## 👩‍💻 About Me

I hold a bachelor's degree in Cybersecurity and am developing my hands-on technical experience through practical projects.

This home lab is part of my professional development journey toward a career in cybersecurity, with an emphasis on security operations, defensive security, and continuous learning.


## 📅 Project Timeline

- **Project Started:** December 3, 2026
- **Last Updated:** December 15, 2026
- **Overall Status:** In Progress
- **Latest Completed Milestone:** Phase 3.1 – SIEM Readiness Assessment and Resource Optimization
- **Current Phase:** Phase 3.2 – SIEM Platform Selection and Deployment Preparation
- **Current Progress:** Pre-SIEM backup creation and validation, recovery environment testing, SSH troubleshooting, comprehensive pre-deployment system baseline verification, private preservation of original technical evidence, controlled evidence sanitization, SHA-256 checksum manifest generation, and successful post-transfer evidence integrity validation
- **Next Phase:** Phase 3.3 – SIEM Deployment and Initial Configuration

### 🏁 Project Milestones

| Milestone | Completion Date | Status |
| --- | --- | --- |
| Project Initiation | December 3, 2026 | ✅ Completed |
| Phase 1: Lab Infrastructure | December 3, 2026 | ✅ Completed |
| Phase 2: System Hardening | December 12, 2026 | ✅ Completed |
| Phase 2.1: SSH Credential Recovery and Security Maintenance | December 13, 2026 | ✅ Completed |
| Phase 3.1: SIEM Readiness Assessment and Resource Optimization | December 13, 2026 | ✅ Completed |
| Phase 3.2: SIEM Platform Selection and Deployment Preparation | TBD | 🔄 In Progress |
| Phase 3.3: SIEM Deployment and Initial Configuration | TBD | ⏳ Upcoming |
| Phase 4: Threat Detection and Incident Response | TBD | 📋 Planned |

This project is continuously evolving as I expand my practical cybersecurity skills, implement additional security capabilities, and develop hands-on experience in security operations, threat detection, and incident response.



## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

