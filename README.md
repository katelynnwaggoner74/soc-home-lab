# 🛡️ Security Operations Center (SOC) Home Lab
![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![OS](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420)
![Focus](https://img.shields.io/badge/Focus-Cybersecurity-blue)

## 📖 Project Overview

This project documents my journey in building a hands-on Security Operations Center (SOC) home lab to strengthen my practical cybersecurity skills.

The lab is designed to simulate a security monitoring environment where I can practice Linux administration, system hardening, network security, log analysis, threat detection, and incident response.

The initial lab infrastructure and system hardening phases have been completed, establishing a secure foundation for centralized security monitoring and future threat detection activities.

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
- Security control verification and technical documentation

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

| Component | Configuration |
|---|---|
| Host System | Apple MacBook Air |
| Virtualization | QEMU |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Hostname | soc-server |
| Architecture | ARM64 |
| CPU | 4 Virtual CPUs |
| RAM | 8 GB |
| Storage | 75 GB Root Filesystem |
| Swap | 4 GB |
| Remote Access | OpenSSH |

## 🏗️ Current Lab Architecture

```mermaid
flowchart TD
    A[MacBook Air - Host System]
    B[QEMU Virtualization]
    C[SSH Key-Based Remote Administration]
    D[Ubuntu SOC Server]

    A --> B
    A -->|Secure SSH| C
    B --> D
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

    class A,B,C,D,E,F,G,H,I,J completed
    class K,L,M planned
```

**Architecture Legend:**

- Green: Implemented and operational components
- Yellow: Planned capabilities for future phases
- Solid arrows: Existing connections and relationships
- Dashed arrows: Planned integrations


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

#### Security Documentation and Verification
- Technical procedure documentation
- Security control testing and verification
- Security evidence collection
- Sensitive information redaction
- GitHub repository management
- Infrastructure architecture documentation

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
**Status: In Progress**

- [x] Verify firewall status
- [ ] Configure and enable UFW firewall
- [ ] Configure SSH key authentication
- [ ] Harden SSH configuration
- [ ] Configure security logging
- [ ] Establish a secure system baseline

### Phase 3: Security Monitoring
- [ ] Deploy a compatible SIEM solution
- [ ] Configure log collection
- [ ] Configure security dashboards
- [ ] Establish alerting rules

### Phase 4: Threat Detection and Incident Response
- [ ] Generate controlled security events
- [ ] Investigate security alerts
- [ ] Analyze authentication logs
- [ ] Document incident response procedures
- [ ] Create incident investigation reports

## 📂 Project Documentation

Technical documentation, configuration procedures, screenshots, troubleshooting notes, and security investigations will be added as the lab develops.

## 🔐 Ethical Use

All security testing and simulations conducted within this project are intended for educational purposes and will be performed in authorized, controlled lab environments.

## 👩‍💻 About Me

I hold a bachelor's degree in Cybersecurity and am developing my hands-on technical experience through practical projects.

This home lab is part of my professional development journey toward a career in cybersecurity, with an emphasis on security operations, defensive security, and continuous learning.

## 📅 Project Timeline

- **Started:** December 3, 2026
- **Status:** In Progress

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

