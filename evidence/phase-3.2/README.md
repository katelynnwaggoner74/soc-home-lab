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


---

## Final Pre-Deployment Evidence

Additional evidence was collected from the primary SOC server
to establish a documented system baseline before SIEM deployment.

| Evidence File | Description |
|---|---|
| [pre-deployment-connectivity.txt](pre-deployment-connectivity.txt) | Network connectivity and external resource accessibility verification |
| [pre-deployment-firewall.txt](pre-deployment-firewall.txt) | Firewall status, logging, and traffic policy verification |
| [pre-deployment-health.txt](pre-deployment-health.txt) | System health and failed service verification |
| [pre-deployment-ports.txt](pre-deployment-ports.txt) | Listening ports and network service baseline |
| [pre-deployment-resources.txt](pre-deployment-resources.txt) | CPU, memory, swap, and storage availability |
| [pre-deployment-time-sync.txt](pre-deployment-time-sync.txt) | UTC configuration and NTP synchronization verification |
| [pre-deployment-utilities.txt](pre-deployment-utilities.txt) | Required installation utility availability and version verification |
| [SHA256SUMS.txt](SHA256SUMS.txt) | SHA-256 integrity manifest for the seven publication evidence files |

## Evidence Sanitization

Original evidence was preserved separately from the publication
copies to maintain the integrity of the original system records.

The publication copies were reviewed for sensitive information,
including administrative usernames, private network addresses,
host identifiers, and potential authentication credentials.

Sensitive information identified during the review was replaced
with `[REDACTED]` placeholders where appropriate.

### Redaction Summary

| Evidence File | Lines Containing Redactions |
|---|---:|
| pre-deployment-connectivity.txt | 9 |
| pre-deployment-ports.txt | 1 |
| pre-deployment-utilities.txt | 1 |
| **Total** | **11** |

The remaining four pre-deployment evidence files retained their
original SHA-256 hashes.

## Evidence Integrity Verification

SHA-256 checksums were generated for the original evidence
and separately for the sanitized publication copies.

Both evidence sets were independently verified against their
respective checksum manifests.

Following transfer into the local Git repository, the publication
evidence was verified again using:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

### Integrity Verification Results

| Verification | Result |
|---|---|
| Original evidence checksum verification | 7 of 7 passed |
| Publication evidence checksum verification | 7 of 7 passed |
| Expected modified publication files | 3 |
| Unchanged publication files | 4 |
| Post-transfer checksum verification | 7 of 7 passed |
| Verification exit code | 0 |

The checksum manifest included in this directory applies only
to the seven final pre-deployment publication evidence files.

Original evidence and its corresponding checksum manifest
remain outside the public repository.

## Additional Security Practices

- Separation of original and publication evidence.
- Sensitive information review and controlled redaction.
- SHA-256 cryptographic integrity verification.
- Independent verification of original and sanitized evidence.
- Post-transfer evidence integrity validation.
- Restricted permissions on locally preserved evidence.
- Controlled publication through Git version control.

These practices support evidence integrity, reproducibility,
information protection, and responsible technical documentation.
