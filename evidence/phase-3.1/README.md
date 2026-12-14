# Phase 3.1 – Supporting Evidence

## Overview

This directory contains supporting evidence collected during the
Phase 3.1 system readiness assessment and virtual machine resource
upgrade for the SOC Home Lab.

The evidence establishes a pre-SIEM system baseline and verifies
that existing security controls remained operational following
the virtual machine memory upgrade from 8 GiB to 10 GiB.

## Baseline Evidence

| Evidence File | Description |
|---|---|
| architecture.txt | ARM64 processor and package architecture verification |
| os-information.txt | Ubuntu operating system information |
| system-health.txt | Initial failed system unit verification |
| system-resources.txt | Initial CPU, memory, swap, and storage baseline |

## Post-Upgrade Evidence

| Evidence File | Description |
|---|---|
| post-upgrade-resources.txt | Updated CPU, memory, swap, and storage verification |
| post-upgrade-health.txt | System uptime and failed unit verification |
| post-upgrade-firewall.txt | Firewall status and traffic policy verification |
| post-upgrade-ssh.txt | SSH service and authentication configuration verification |

## Evidence Protection

- Evidence directory permissions restricted to 700.
- Individual evidence file permissions restricted to 600.
- Evidence reviewed for sensitive information.
- Files transferred securely using SCP over SSH.
- Original baseline evidence preserved for comparison.

## Verification Results

- ARM64 architecture confirmed.
- Four virtual CPU cores retained.
- Virtual machine memory increased from 8 GiB to 10 GiB.
- Approximately 9.7 GiB of usable memory verified.
- Zero failed system units detected.
- UFW firewall remained active.
- SSH public key authentication remained enabled.
- Root SSH login and password authentication remained disabled.

## Purpose

This evidence documents system readiness, resource planning,
security control persistence, and change validation before
SIEM deployment.
