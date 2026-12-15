# Phase 3.2 – Supporting Evidence

## Overview

This directory contains supporting evidence collected during Phase 3.2 of the SOC Home Lab project, focusing on SIEM platform selection and deployment preparation.

The evidence documents the creation and validation of a pre-SIEM virtual machine backup, verification of existing security controls, and confirmation of primary server readiness before SIEM deployment.

## Backup and Primary Server Configuration

| Component | Backup VM | Primary VM |
|---|---|---|
| Architecture | ARM64 | ARM64 |
| CPU | 4 vCPU | 4 vCPU |
| Allocated Memory | 8 GiB | 10 GiB |
| Root Filesystem | 75 GB | 75 GB |
| Swap | 4 GiB | 4 GiB |
| Failed System Services | 0 | 0 |

The backup retains its original 8 GiB memory configuration, while the primary server maintains the upgraded 10 GiB configuration established during Phase 3.1.

## Supporting Evidence

| Evidence File | Description |
|---|---|
| [Backup Firewall Verification](backup-firewall.txt) | UFW status, logging, and traffic policies |
| [Backup SSH Activation](backup-ssh-activation.txt) | SSH socket activation and service availability |
| [Backup SSH Hardening](backup-ssh-hardening.txt) | Effective SSH authentication and security settings |
| [Backup System Health](backup-system-health.txt) | System uptime and failed service verification |
| [Backup System Resources](backup-system-resources.txt) | CPU, memory, swap, and storage verification |
| [Primary System Health](primary-system-health.txt) | Primary server uptime and failed service verification |
| [Primary System Resources](primary-system-resources.txt) | Primary server resource availability before SIEM deployment |

## Verification Results

- Successfully booted and accessed the backup virtual machine.
- Confirmed zero failed system services.
- Verified SSH socket activation and remote connectivity.
- Confirmed existing firewall and SSH hardening configurations remained operational on the backup.
- Safely shut down the backup virtual machine following validation.
- Restored the primary SOC server to operation.
- Verified primary server health and resource availability.

## Security Considerations

Supporting evidence is reviewed for sensitive information before publication. Credentials, private keys, and sensitive network identifiers are excluded from the public repository.

The backup virtual machine remains powered off when not required to prevent potential network and resource conflicts.

## Conclusion

The pre-deployment backup was successfully boot-tested and validated, establishing a recovery option before SIEM installation. The primary SOC server was returned to operation and verified for system health and resource availability.
