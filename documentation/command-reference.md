# SOC Home Lab Command Reference Guide
Version 1.0 | December 13, 2026 | Phase 3.1 starting. Historical = shown in prior work or recovered instructions (not every execution independently verified). Reference = reconstructed or useful related syntax, not confirmed used. Planned = upcoming or conditional; do not run as a batch. Private lab addresses are examples from the lab; replace or redact before public posting. Commands containing filename/source/destination are templates. No SIEM installer is approved yet.
Public version: replace angle-bracket address placeholders with actual lab values before running commands.

## Quick reference
Mac = local Terminal; Ubuntu = SSH session or UTM console. Read = inspection; change = writes/configuration; caution = access, deletion, or disruption.
### Linux fundamentals
| Command | Where | Status | Purpose |
|---|---|---|---|
| `whoami` | Both | Historical | Show current user |
| `hostname` | Both | Historical | Show machine name |
| `pwd` | Both | Reference | Print working directory |
| `cd ~/.ssh` | Both | Reference | Change directory |
| `ls -la ~/.ssh` | Both | Historical | List files including hidden entries |
| `ls -lh ~/soc-evidence` | Both | Historical | List file sizes |
| `mkdir -p ~/soc-evidence` | Both | Historical | Create directory |
| `cat ~/soc-evidence/post-reboot-health.txt` | Both | Historical | Display text file |
| `nano filename.txt` | Both | Reference | Edit text |
| `cp source destination` | Both | Historical | Copy file |
| `rm -f ~/new_soc_key.pub` | Both | Historical | Remove temporary public key |
| `rmdir ~/soc-key-transfer` | Mac | Historical | Remove empty directory |
| `open ~/soc-phase-2.1-evidence` | Mac | Historical | Open folder in Finder |
### System readiness
| Command | Where | Status | Purpose |
|---|---|---|---|
| `cat /etc/os-release` | Ubuntu | Planned | Identify OS |
| `uname -m` | Ubuntu | Planned | Identify processor architecture |
| `dpkg --print-architecture` | Ubuntu | Planned | Identify package architecture |
| `nproc` | Ubuntu | Planned | Count available CPUs |
| `free -h` | Ubuntu | Planned | Show RAM and swap |
| `df -h /` | Ubuntu | Planned | Show root filesystem space |
| `uptime` | Ubuntu | Historical | Show uptime and load |
| `systemctl --failed` | Ubuntu | Historical | List failed systemd units |
| `hostname -I` | Ubuntu | Historical | Show assigned IP addresses |
| `ip addr show` | Ubuntu | Reference | Show interfaces and addresses |
| `ip route` | Ubuntu | Reference | Show routing table |
| `ifconfig \| grep 'inet <VM_SUBNET_PREFIX>'` | Mac | Historical | Find host-side VM network address |
### Permissions and users
| Command | Where | Status | Purpose |
|---|---|---|---|
| `chmod 700 ~/soc-evidence` | Ubuntu | Historical | Restrict directory access |
| `chmod 600 ~/soc-evidence/post-reboot-*.txt` | Ubuntu | Historical | Restrict evidence files |
| `id` | Ubuntu | Reference | Show user and group IDs |
| `getent group sudo` | Ubuntu | Reference | List sudo group entry |
| `sudo -l` | Ubuntu | Reference | List permitted sudo commands |
| `sudo chown socadmin:socadmin filename` | Ubuntu | Reference | Change file owner and group |
### SSH access
| Command | Where | Status | Purpose |
|---|---|---|---|
| `ssh soc-lab` | Mac | Historical | Connect using SSH alias |
| `ssh socadmin@<VM_IP>` | Mac | Historical | Connect by address |
| `sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | Ubuntu | Historical | Display server host fingerprint |
| `ssh -G soc-lab` | Mac | Reference | Show resolved client settings |
| `ssh -v soc-lab` | Mac | Reference | Debug SSH connection |
| `exit` | Both | Reference | Leave current shell |
| `systemctl is-active ssh` | Ubuntu | Historical | Check SSH service |
| `systemctl status ssh.socket` | Ubuntu | Reference | Inspect SSH socket |
| `sudo sshd -t` | Ubuntu | Reference | Validate SSH configuration |
| `sudo sshd -T \| grep -E '^(permitrootlogin\|passwordauthentication\|pubkeyauthentication\|kbdinteractiveauthentication) '` | Ubuntu | Historical | Inspect effective SSH settings |
| `sudo systemctl reload ssh` | Ubuntu | Reference | Reload SSH configuration |
### SSH key recovery
| Command | Where | Status | Purpose |
|---|---|---|---|
| `ssh-keygen -t ed25519 -a 100 -f ~/.ssh/soc_lab_ed25519_v2 -C 'soc-lab-admin'` | Mac | Historical | Generate replacement key |
| `ssh-add --apple-use-keychain ~/.ssh/soc_lab_ed25519_v2` | Mac | Historical | Load key and save passphrase in Keychain |
| `ssh-add -l` | Mac | Historical | List loaded key fingerprints |
| `ssh-add -d ~/.ssh/soc_lab_ed25519_v2` | Mac | Historical | Remove key from agent |
| `ssh-add --apple-load-keychain` | Mac | Historical | Reload stored keys |
| `cat ~/.ssh/soc_lab_ed25519_v2.pub` | Mac | Historical | Display public key |
| `pbcopy < ~/.ssh/soc_lab_ed25519_v2.pub` | Mac | Historical | Copy public key to clipboard |
| `ssh-keygen -lf ~/.ssh/soc_lab_ed25519_v2.pub` | Mac | Historical | Check new public key fingerprint |
| `ssh-keygen -lf ~/.ssh/authorized_keys` | Ubuntu | Historical | List authorized key fingerprints |
| `ssh-keygen -lf ~/.ssh/authorized_keys.bak` | Ubuntu | Historical | Inspect backup key fingerprint |
| `mkdir -p ~/soc-key-transfer` | Mac | Historical | Create temporary transfer folder |
| `cp ~/.ssh/soc_lab_ed25519_v2.pub ~/soc-key-transfer/` | Mac | Historical | Stage public key |
| `python3 -m http.server 8000 --bind <MAC_VM_IP> --directory ~/soc-key-transfer` | Mac | Reference | Serve temporary public key |
| `curl -f http://<MAC_VM_IP>:8000/soc_lab_ed25519_v2.pub -o ~/new_soc_key.pub` | Ubuntu | Historical | Download public key |
| `ssh-keygen -lf ~/new_soc_key.pub` | Ubuntu | Historical | Verify downloaded key |
| `cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.pre-rotation` | Ubuntu | Historical | Back up authorized keys |
| `cat ~/new_soc_key.pub >> ~/.ssh/authorized_keys` | Ubuntu | Reference | Append replacement key |
| `cat ~/new_soc_key.pub > ~/.ssh/authorized_keys` | Ubuntu | Historical | Replace authorization list |
| `chmod 600 ~/.ssh/authorized_keys` | Ubuntu | Historical | Protect authorization file |
| `chmod 600 ~/.ssh/config` | Mac | Historical | Protect local SSH configuration |
| `rm ~/soc-key-transfer/soc_lab_ed25519_v2.pub` | Mac | Historical | Remove staged public key |
### Firewall and network
| Command | Where | Status | Purpose |
|---|---|---|---|
| `sudo ufw status verbose` | Ubuntu | Historical | Inspect firewall |
| `sudo ufw default deny incoming` | Ubuntu | Historical | Set inbound default policy |
| `sudo ufw default allow outgoing` | Ubuntu | Historical | Set outbound default policy |
| `sudo ufw allow OpenSSH` | Ubuntu | Historical | Allow SSH profile |
| `sudo ufw show added` | Ubuntu | Historical | Show configured rules |
| `sudo ufw enable` | Ubuntu | Historical | Activate firewall |
| `sudo ufw logging low` | Ubuntu | Reference | Enable low-volume firewall logging |
| `sudo ss -tulnp` | Ubuntu | Reference | List listening sockets |
| `systemctl list-units --type=service --state=running` | Ubuntu | Reference | List running services |
| `nc -vz <VM_IP> 22` | Mac | Reference | Test lab SSH port |
### Maintenance
| Command | Where | Status | Purpose |
|---|---|---|---|
| `sudo apt update` | Ubuntu | Historical | Refresh package indexes |
| `apt list --upgradable` | Ubuntu | Historical | List available upgrades |
| `sudo apt upgrade` | Ubuntu | Historical | Install available upgrades |
| `if [ -f /var/run/reboot-required ]; then echo 'Restart required'; else echo 'No restart required'; fi` | Ubuntu | Historical | Check reboot flag |
| `sudo reboot` | Ubuntu | Reference | Restart Ubuntu |
| `systemctl status unattended-upgrades` | Ubuntu | Reference | Check automatic update service |
| `apt-config dump \| grep -i 'APT::Periodic'` | Ubuntu | Reference | Inspect periodic update settings |
### Evidence collection
| Command | Where | Status | Purpose |
|---|---|---|---|
| `uptime > ~/soc-evidence/post-reboot-health.txt` | Ubuntu | Historical | Save uptime |
| `systemctl --failed >> ~/soc-evidence/post-reboot-health.txt` | Ubuntu | Historical | Append failed-unit check |
| `sudo ufw status verbose > ~/soc-evidence/post-reboot-firewall.txt` | Ubuntu | Historical | Save firewall evidence |
| `sudo sshd -T \| grep -E '^(permitrootlogin\|passwordauthentication\|pubkeyauthentication\|kbdinteractiveauthentication) ' > ~/soc-evidence/post-reboot-ssh.txt` | Ubuntu | Historical | Save SSH evidence |
| `mkdir -p ~/soc-phase-2.1-evidence` | Mac | Historical | Create local evidence folder |
| `scp 'soc-lab:~/soc-evidence/post-reboot-*.txt' ~/soc-phase-2.1-evidence/` | Mac | Historical | Download evidence securely |
| `ls -lh ~/soc-phase-2.1-evidence` | Mac | Historical | Verify transferred files |
### Security monitoring
| Command | Where | Status | Purpose |
|---|---|---|---|
| `sudo journalctl --disk-usage` | Ubuntu | Reference | Check journal storage |
| `sudo journalctl --list-boots` | Ubuntu | Reference | List retained boots |
| `sudo journalctl -u ssh --since today --no-pager` | Ubuntu | Reference | Review SSH events |
| `sudo journalctl -k --no-pager \| grep 'UFW BLOCK'` | Ubuntu | Reference | Review kernel firewall blocks |
| `logger -p authpriv.notice -t SOC-LAB-TEST 'Controlled security monitoring test event'` | Ubuntu | Historical | Generate benign test event |
| `sudo journalctl -t SOC-LAB-TEST --no-pager -n 5` | Ubuntu | Historical | Find test event |
| `sudo journalctl _COMM=sudo --no-pager -n 25` | Ubuntu | Historical | Review privileged activity |
| `sudo journalctl -f` | Ubuntu | Planned | Follow new events live |
| `sudo journalctl -p warning -b --no-pager` | Ubuntu | Planned | Review warnings and higher severity |
### SIEM preparation
| Command | Where | Status | Purpose |
|---|---|---|---|
| `timedatectl status` | Ubuntu | Planned | Check clock and synchronization |
| `lsblk -f` | Ubuntu | Planned | Inspect disks and filesystems |
| `sudo du -sh /var/log` | Ubuntu | Planned | Estimate log storage |
| `sudo systemctl status wazuh-manager` | Ubuntu | Planned | Inspect candidate manager service |
| `sudo systemctl status wazuh-indexer` | Ubuntu | Planned | Inspect candidate indexer |
| `sudo systemctl status wazuh-dashboard` | Ubuntu | Planned | Inspect candidate dashboard |
| `sudo tail -n 20 /var/ossec/logs/alerts/alerts.json` | Ubuntu | Planned | Inspect recent Wazuh alerts |
### Incident response
| Command | Where | Status | Purpose |
|---|---|---|---|
| `last -n 10` | Ubuntu | Planned | Review recent login history |
| `sudo lastb -n 10` | Ubuntu | Planned | Review failed login records |
| `ps aux` | Ubuntu | Planned | Inspect processes |
| `sudo journalctl --since '1 hour ago' --no-pager` | Ubuntu | Planned | Review recent timeline |
| `sha256sum ~/soc-evidence/post-reboot-health.txt` | Ubuntu | Planned | Hash evidence file |
| `shasum -a 256 ~/soc-phase-2.1-evidence/post-reboot-health.txt` | Mac | Planned | Verify transferred hash |
### Git and GitHub
| Command | Where | Status | Purpose |
|---|---|---|---|
| `git status` | Mac | Reference | Inspect working tree |
| `git clone https://github.com/katelynnwaggoner74/soc-home-lab.git` | Mac | Reference | Clone portfolio repository |
| `git diff` | Mac | Reference | Review unstaged changes |
| `git add documentation/command-reference.md` | Mac | Reference | Stage reference file |
| `git diff --cached` | Mac | Reference | Review staged changes |
| `git commit -m 'Add SOC command reference'` | Mac | Reference | Commit staged changes |
| `git push origin main` | Mac | Reference | Publish local commits |
| `git pull --ff-only` | Mac | Reference | Update local branch |
| `git log --oneline -5` | Mac | Reference | Review recent commits |
## Detailed reference
Use the prompt to identify your terminal: Mac ends in `%`; Ubuntu shows `socadmin@soc-server`. Never paste the prompt itself. Ctrl+C stops most foreground commands. In nano, Ctrl+O saves and Ctrl+X exits.
## Linux fundamentals
### Show current user
Both | Historical | READ
```bash
whoami
```
Expect socadmin on server; check before privileged work.

### Show machine name
Both | Historical | READ
```bash
hostname
```
Expect soc-server on Ubuntu.

### Print working directory
Both | Reference | READ
```bash
pwd
```
Use before editing or deleting files.

### Change directory
Both | Reference | READ
```bash
cd ~/.ssh
```
~ means your current user's home; cd alone returns home.

### List files including hidden entries
Both | Historical | READ
```bash
ls -la ~/.ssh
```
 -l long format, -a all entries; never publish private keys.

### List file sizes
Both | Historical | READ
```bash
ls -lh ~/soc-evidence
```
Use on Ubuntu for evidence; -h human-readable.

### Create directory
Both | Historical | CHANGE
```bash
mkdir -p ~/soc-evidence
```
 -p creates missing parents and tolerates existing directory.

### Display text file
Both | Historical | READ
```bash
cat ~/soc-evidence/post-reboot-health.txt
```
Use on Ubuntu; cat does not edit the file.

### Edit text
Both | Reference | CHANGE
```bash
nano filename.txt
```
Ctrl+O saves, Enter confirms, Ctrl+X exits; substitute actual filename.

### Copy file
Both | Historical | CHANGE
```bash
cp source destination
```
Replace placeholders; destination may be overwritten. Use cp -i when unsure.

### Remove temporary public key
Both | Historical | CAUTION
```bash
rm -f ~/new_soc_key.pub
```
Ubuntu only in this example; -f suppresses missing-file errors. Verify path first.

### Remove empty directory
Mac | Historical | CHANGE
```bash
rmdir ~/soc-key-transfer
```
Fails if directory still contains files.

### Open folder in Finder
Mac | Historical | READ
```bash
open ~/soc-phase-2.1-evidence
```
macOS only; useful for GitHub upload.

## System readiness
### Identify OS
Ubuntu | Planned | READ
```bash
cat /etc/os-release
```
Expect Ubuntu 24.04 LTS; Phase 3.1 check.

### Identify processor architecture
Ubuntu | Planned | READ
```bash
uname -m
```
Expect aarch64; ARM64 CPU architecture.

### Identify package architecture
Ubuntu | Planned | READ
```bash
dpkg --print-architecture
```
Expect arm64.

### Count available CPUs
Ubuntu | Planned | READ
```bash
nproc
```
Expect 4; may reflect CPU limits.

### Show RAM and swap
Ubuntu | Planned | READ
```bash
free -h
```
Read available memory, not just free; verify actual total.

### Show root filesystem space
Ubuntu | Planned | READ
```bash
df -h /
```
Check Avail column before SIEM installation.

### Show uptime and load
Ubuntu | Historical | READ
```bash
uptime
```
Short uptime after reboot is expected.

### List failed systemd units
Ubuntu | Historical | READ
```bash
systemctl --failed
```
Expect zero loaded units listed.

### Show assigned IP addresses
Ubuntu | Historical | READ
```bash
hostname -I
```
May show IPv4 and IPv6; redact for public evidence.

### Show interfaces and addresses
Ubuntu | Reference | READ
```bash
ip addr show
```
Look for active network interface.

### Show routing table
Ubuntu | Reference | READ
```bash
ip route
```
Default route indicates gateway.

### Find host-side VM network address
Mac | Historical | READ
```bash
ifconfig | grep 'inet <VM_SUBNET_PREFIX>'
```
Historical private subnet example; adapt if network changes.

## Permissions and users
### Restrict directory access
Ubuntu | Historical | CHANGE
```bash
chmod 700 ~/soc-evidence
```
7 = read/write/execute for owner; 0 for others.

### Restrict evidence files
Ubuntu | Historical | CHANGE
```bash
chmod 600 ~/soc-evidence/post-reboot-*.txt
```
6 = read/write for owner only; wildcard matches multiple files.

### Show user and group IDs
Ubuntu | Reference | READ
```bash
id
```
Check group membership, including sudo if applicable.

### List sudo group entry
Ubuntu | Reference | READ
```bash
getent group sudo
```
Review administrative membership; not a complete audit of sudo privileges.

### List permitted sudo commands
Ubuntu | Reference | READ
```bash
sudo -l
```
May prompt for account password; do not share it.

### Change file owner and group
Ubuntu | Reference | CAUTION
```bash
sudo chown socadmin:socadmin filename
```
Only use on intended lab file after checking ownership.

## SSH access
### Connect using SSH alias
Mac | Historical | READ
```bash
ssh soc-lab
```
Expect socadmin@soc-server prompt; run from Mac, not Ubuntu.

### Connect by address
Mac | Historical | READ
```bash
ssh socadmin@<VM_IP>
```
Historical private address; verify current IP first.

### Display server host fingerprint
Ubuntu | Historical | READ
```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
Compare to trusted console before accepting a new host key.

### Show resolved client settings
Mac | Reference | READ
```bash
ssh -G soc-lab
```
Check hostname, user and identityfile; does not connect.

### Debug SSH connection
Mac | Reference | READ
```bash
ssh -v soc-lab
```
Verbose output shows authentication attempts; redact before sharing.

### Leave current shell
Both | Reference | READ
```bash
exit
```
From SSH returns to Mac prompt.

### Check SSH service
Ubuntu | Historical | READ
```bash
systemctl is-active ssh
```
Expect active; socket activation can vary.

### Inspect SSH socket
Ubuntu | Reference | READ
```bash
systemctl status ssh.socket
```
Check listening state if socket activation is used.

### Validate SSH configuration
Ubuntu | Reference | READ
```bash
sudo sshd -t
```
No output usually means valid syntax; run before reload.

### Inspect effective SSH settings
Ubuntu | Historical | READ
```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
```
Expect no, no, yes, no respectively; Match rules may require context.

### Reload SSH configuration
Ubuntu | Reference | CAUTION
```bash
sudo systemctl reload ssh
```
Keep existing session and console open; test a second login first.

## SSH key recovery
### Generate replacement key
Mac | Historical | CAUTION
```bash
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/soc_lab_ed25519_v2 -C 'soc-lab-admin'
```
 -t algorithm, -a KDF rounds, -f path, -C comment. Never overwrite existing key; use passphrase.

### Load key and save passphrase in Keychain
Mac | Historical | CHANGE
```bash
ssh-add --apple-use-keychain ~/.ssh/soc_lab_ed25519_v2
```
Apple OpenSSH option; not for Ubuntu.

### List loaded key fingerprints
Mac | Historical | READ
```bash
ssh-add -l
```
Agent has no identities means no keys loaded.

### Remove key from agent
Mac | Historical | CHANGE
```bash
ssh-add -d ~/.ssh/soc_lab_ed25519_v2
```
Does not delete disk key or revoke server access.

### Reload stored keys
Mac | Historical | CHANGE
```bash
ssh-add --apple-load-keychain
```
Verify fingerprint using ssh-add -l.

### Display public key
Mac | Historical | READ
```bash
cat ~/.ssh/soc_lab_ed25519_v2.pub
```
Only .pub file; never display private key for sharing.

### Copy public key to clipboard
Mac | Historical | CHANGE
```bash
pbcopy < ~/.ssh/soc_lab_ed25519_v2.pub
```
Mac clipboard may not paste into UTM console.

### Check new public key fingerprint
Mac | Historical | READ
```bash
ssh-keygen -lf ~/.ssh/soc_lab_ed25519_v2.pub
```
Compare with server copy before authorizing.

### List authorized key fingerprints
Ubuntu | Historical | READ
```bash
ssh-keygen -lf ~/.ssh/authorized_keys
```
After rotation expect only intended replacement key in this lab.

### Inspect backup key fingerprint
Ubuntu | Historical | READ
```bash
ssh-keygen -lf ~/.ssh/authorized_keys.bak
```
Backup is not active authorization by default.

### Create temporary transfer folder
Mac | Historical | CHANGE
```bash
mkdir -p ~/soc-key-transfer
```
Keep only public key in this folder.

### Stage public key
Mac | Historical | CHANGE
```bash
cp ~/.ssh/soc_lab_ed25519_v2.pub ~/soc-key-transfer/
```
Never copy private key into web-served folder.

### Serve temporary public key
Mac | Reference | CAUTION
```bash
python3 -m http.server 8000 --bind <MAC_VM_IP> --directory ~/soc-key-transfer
```
Historical transfer method reconstructed; bind only VM interface, stop with Ctrl+C. HTTP is not encrypted.

### Download public key
Ubuntu | Historical | CHANGE
```bash
curl -f http://<MAC_VM_IP>:8000/soc_lab_ed25519_v2.pub -o ~/new_soc_key.pub
```
 -f fails on HTTP errors, -o writes file. Compare fingerprint out of band.

### Verify downloaded key
Ubuntu | Historical | READ
```bash
ssh-keygen -lf ~/new_soc_key.pub
```
Must match Mac public key fingerprint exactly.

### Back up authorized keys
Ubuntu | Historical | CHANGE
```bash
cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.pre-rotation
```
Keep console open; protect backup permissions.

### Append replacement key
Ubuntu | Reference | CAUTION
```bash
cat ~/new_soc_key.pub >> ~/.ssh/authorized_keys
```
Ensure existing file ends with newline; verify both keys, then test new login.

### Replace authorization list
Ubuntu | Historical | CAUTION
```bash
cat ~/new_soc_key.pub > ~/.ssh/authorized_keys
```
Historical single-user rotation only; removes all other entries. Do not repeat routinely.

### Protect authorization file
Ubuntu | Historical | CHANGE
```bash
chmod 600 ~/.ssh/authorized_keys
```
Owner read/write only.

### Protect local SSH configuration
Mac | Historical | CHANGE
```bash
chmod 600 ~/.ssh/config
```
File must exist on Mac; not the Ubuntu server.

### Remove staged public key
Mac | Historical | CAUTION
```bash
rm ~/soc-key-transfer/soc_lab_ed25519_v2.pub
```
Stop temporary HTTP server first; verify exact path.

## Firewall and network
### Inspect firewall
Ubuntu | Historical | READ
```bash
sudo ufw status verbose
```
Expect active, deny incoming, allow outgoing; SSH allowed.

### Set inbound default policy
Ubuntu | Historical | CAUTION
```bash
sudo ufw default deny incoming
```
Ensure SSH allow rule before enabling firewall.

### Set outbound default policy
Ubuntu | Historical | CHANGE
```bash
sudo ufw default allow outgoing
```
Allows normal outbound traffic.

### Allow SSH profile
Ubuntu | Historical | CHANGE
```bash
sudo ufw allow OpenSSH
```
Verify actual SSH port and profile; current lab allows port 22.

### Show configured rules
Ubuntu | Historical | READ
```bash
sudo ufw show added
```
Review before enabling.

### Activate firewall
Ubuntu | Historical | CAUTION
```bash
sudo ufw enable
```
Can interrupt SSH; keep UTM console available.

### Enable low-volume firewall logging
Ubuntu | Reference | CHANGE
```bash
sudo ufw logging low
```
Review log volume and disk usage.

### List listening sockets
Ubuntu | Reference | READ
```bash
sudo ss -tulnp
```
TCP/UDP, listening, numeric, process; inspect unexpected listeners.

### List running services
Ubuntu | Reference | READ
```bash
systemctl list-units --type=service --state=running
```
Compare with known baseline.

### Test lab SSH port
Mac | Reference | READ
```bash
nc -vz <VM_IP> 22
```
Only test your own VM; success means TCP reachable, not authenticated.

## Maintenance
### Refresh package indexes
Ubuntu | Historical | CHANGE
```bash
sudo apt update
```
Does not install upgrades; review errors.

### List available upgrades
Ubuntu | Historical | READ
```bash
apt list --upgradable
```
Empty list means none currently listed.

### Install available upgrades
Ubuntu | Historical | CAUTION
```bash
sudo apt upgrade
```
Review proposed changes; may restart services.

### Check reboot flag
Ubuntu | Historical | READ
```bash
if [ -f /var/run/reboot-required ]; then echo 'Restart required'; else echo 'No restart required'; fi
```
 -f tests regular file existence.

### Restart Ubuntu
Ubuntu | Reference | CAUTION
```bash
sudo reboot
```
Save work first; SSH disconnects. Reconnect after boot.

### Check automatic update service
Ubuntu | Reference | READ
```bash
systemctl status unattended-upgrades
```
Service state alone does not prove update policy.

### Inspect periodic update settings
Ubuntu | Reference | READ
```bash
apt-config dump | grep -i 'APT::Periodic'
```
Review configured intervals.

## Evidence collection
### Save uptime
Ubuntu | Historical | CHANGE
```bash
uptime > ~/soc-evidence/post-reboot-health.txt
```
 > creates or truncates file; use only intended output path.

### Append failed-unit check
Ubuntu | Historical | CHANGE
```bash
systemctl --failed >> ~/soc-evidence/post-reboot-health.txt
```
 >> appends instead of overwriting.

### Save firewall evidence
Ubuntu | Historical | CHANGE
```bash
sudo ufw status verbose > ~/soc-evidence/post-reboot-firewall.txt
```
Shell writes output as current user; protect file afterward.

### Save SSH evidence
Ubuntu | Historical | CHANGE
```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) ' > ~/soc-evidence/post-reboot-ssh.txt
```
Filter to relevant settings; review before publishing.

### Create local evidence folder
Mac | Historical | CHANGE
```bash
mkdir -p ~/soc-phase-2.1-evidence
```
Destination for SCP downloads.

### Download evidence securely
Mac | Historical | CHANGE
```bash
scp 'soc-lab:~/soc-evidence/post-reboot-*.txt' ~/soc-phase-2.1-evidence/
```
Quoted remote wildcard prevents local expansion; verify files afterward.

### Verify transferred files
Mac | Historical | READ
```bash
ls -lh ~/soc-phase-2.1-evidence
```
Compare names and sizes with server originals.

## Security monitoring
### Check journal storage
Ubuntu | Reference | READ
```bash
sudo journalctl --disk-usage
```
Monitor retention and disk consumption.

### List retained boots
Ubuntu | Reference | READ
```bash
sudo journalctl --list-boots
```
Multiple boots indicate retained historical journal data.

### Review SSH events
Ubuntu | Reference | READ
```bash
sudo journalctl -u ssh --since today --no-pager
```
 -u unit, --since time filter; redact identities and addresses.

### Review kernel firewall blocks
Ubuntu | Reference | READ
```bash
sudo journalctl -k --no-pager | grep 'UFW BLOCK'
```
No matches may simply mean no retained block events.

### Generate benign test event
Ubuntu | Historical | CHANGE
```bash
logger -p authpriv.notice -t SOC-LAB-TEST 'Controlled security monitoring test event'
```
 -p facility.priority, -t tag; not a real attack.

### Find test event
Ubuntu | Historical | READ
```bash
sudo journalctl -t SOC-LAB-TEST --no-pager -n 5
```
 -n limits results; verify exact message.

### Review privileged activity
Ubuntu | Historical | READ
```bash
sudo journalctl _COMM=sudo --no-pager -n 25
```
Filters process name; not comprehensive audit trail.

### Follow new events live
Ubuntu | Planned | READ
```bash
sudo journalctl -f
```
Ctrl+C stops viewer; does not stop logging.

### Review warnings and higher severity
Ubuntu | Planned | READ
```bash
sudo journalctl -p warning -b --no-pager
```
 -b current boot; priority filter includes more severe events.

## SIEM preparation
### Check clock and synchronization
Ubuntu | Planned | READ
```bash
timedatectl status
```
Accurate timestamps matter for event correlation.

### Inspect disks and filesystems
Ubuntu | Planned | READ
```bash
lsblk -f
```
Use before planning storage; no formatting.

### Estimate log storage
Ubuntu | Planned | READ
```bash
sudo du -sh /var/log
```
 -s summary, -h human readable.

### Inspect candidate manager service
Ubuntu | Planned | READ
```bash
sudo systemctl status wazuh-manager
```
Only after Wazuh selected and installed; unit may not exist yet.

### Inspect candidate indexer
Ubuntu | Planned | READ
```bash
sudo systemctl status wazuh-indexer
```
Conditional on selected Wazuh deployment.

### Inspect candidate dashboard
Ubuntu | Planned | READ
```bash
sudo systemctl status wazuh-dashboard
```
Conditional on selected Wazuh deployment.

### Inspect recent Wazuh alerts
Ubuntu | Planned | READ
```bash
sudo tail -n 20 /var/ossec/logs/alerts/alerts.json
```
Conditional on installation and JSON alert logging; may contain sensitive data.

## Incident response
### Review recent login history
Ubuntu | Planned | READ
```bash
last -n 10
```
Depends on retained login records; not definitive proof.

### Review failed login records
Ubuntu | Planned | READ
```bash
sudo lastb -n 10
```
May be unavailable or empty depending on logging setup.

### Inspect processes
Ubuntu | Planned | READ
```bash
ps aux
```
Review user, CPU, memory and command; redact secrets in arguments.

### Review recent timeline
Ubuntu | Planned | READ
```bash
sudo journalctl --since '1 hour ago' --no-pager
```
Record timezone and collection time; narrow scope as needed.

### Hash evidence file
Ubuntu | Planned | READ
```bash
sha256sum ~/soc-evidence/post-reboot-health.txt
```
Record hash before transfer; changes alter hash.

### Verify transferred hash
Mac | Planned | READ
```bash
shasum -a 256 ~/soc-phase-2.1-evidence/post-reboot-health.txt
```
Compare with Ubuntu SHA-256 result.

## Git and GitHub
### Inspect working tree
Mac | Reference | READ
```bash
git status
```
Run inside local repository, if cloned.

### Clone portfolio repository
Mac | Reference | CHANGE
```bash
git clone https://github.com/katelynnwaggoner74/soc-home-lab.git
```
Run in chosen parent folder; private repo may require authentication.

### Review unstaged changes
Mac | Reference | READ
```bash
git diff
```
Review for credentials and identifiers before staging.

### Stage reference file
Mac | Reference | CHANGE
```bash
git add documentation/command-reference.md
```
Use only intended file; assumes repo root.

### Review staged changes
Mac | Reference | READ
```bash
git diff --cached
```
Last review before committing.

### Commit staged changes
Mac | Reference | CHANGE
```bash
git commit -m 'Add SOC command reference'
```
Local commit only; does not publish.

### Publish local commits
Mac | Reference | CAUTION
```bash
git push origin main
```
Verify remote and branch first; do not force push.

### Update local branch
Mac | Reference | CHANGE
```bash
git pull --ff-only
```
Fails if histories diverge; inspect rather than force.

### Review recent commits
Mac | Reference | READ
```bash
git log --oneline -5
```
Short IDs and commit messages.

## Troubleshooting
Could not resolve hostname soc-lab: check that you are on Mac, then ssh -G soc-lab. Permission denied (publickey): check ssh-add -l, client identity and server authorized_keys via console. Agent has no identities: load intended key. No such file: check pwd and ls; do not create random config files. UTM clipboard failure: use SCP after access is restored; use console for recovery. Host key changed: verify trusted fingerprint before changing known_hosts. Never disable host checking to bypass warning.
## Deployment gates
Before SIEM installation: verify ARM64, RAM, free storage, time synchronization and system health. Shut down VM cleanly and create a UTM backup or clone; verify recovery path. Wazuh is only a candidate. Check current official requirements and version-specific instructions at https://documentation.wazuh.com/current/quickstart.html. Do not run an installer or open dashboard ports until selected and approved. Keep logs private and test only your own lab.
## Memory aids and practice
~ = home; . = current directory; .. = parent; | = pipe output into next command; > = overwrite; >> = append; sudo = elevated privilege; chmod 600 = owner read/write; 700 adds directory traversal. Practice: connect, identify host, check memory and firewall, locate a test event, then explain each result without looking. Review commands in small groups.
## GitHub workflow and upkeep
Your prior commits were made through GitHub web UI: Add file, Upload files, Preview, Commit changes. CLI Git entries are optional reference, not evidence of prior CLI use. Suggested path: documentation/command-reference.md. Review public content, redact internal IPs if desired, never publish keys or credentials. After each phase add new commands, status, expected output and troubleshooting notes. Historical coverage is best effort, not a complete terminal history.


---

## Phase 3.2 – SIEM Platform Selection and Deployment Preparation

### System Health and Resource Verification

**Environment:** Ubuntu SOC Server

| Command | Purpose |
|---|---|
| `hostname` | Displays the system hostname |
| `uptime` | Displays system uptime and load averages |
| `systemctl --failed` | Identifies failed systemd units |
| `free -h` | Displays memory and swap utilization in human-readable format |
| `nproc` | Displays the number of available processing units |
| `df -h /` | Displays root filesystem capacity and utilization |

### Firewall Verification

**Environment:** Ubuntu SOC Server

```bash
sudo ufw status verbose
```

Displays the current firewall status, logging configuration, default traffic policies, and configured firewall rules.

**Expected results:**

- Firewall status: Active
- Logging: Enabled
- Default incoming policy: Deny
- Default outgoing policy: Allow
- SSH access: Allowed on TCP port 22

### SSH Service and Socket Activation

**Environment:** Ubuntu SOC Server

| Command | Purpose |
|---|---|
| `systemctl is-active ssh` | Checks whether the SSH service is currently active |
| `systemctl is-active ssh.socket` | Checks whether the SSH socket is active |
| `systemctl is-enabled ssh.socket` | Checks whether the SSH socket is enabled at startup |
| `sudo ss -lntp` | Displays listening TCP ports and associated processes |
| `systemctl status ssh --no-pager` | Displays detailed SSH service information without opening a pager |

To identify processes listening on SSH port 22:

```bash
sudo ss -lntp | grep ':22'
```

#### Troubleshooting: SSH Service Reports Inactive

An inactive SSH service does not necessarily indicate a failure when socket-based activation is configured.

Verify that:

- The SSH socket is active.
- The SSH socket is enabled.
- Systemd is listening on TCP port 22.
- A remote SSH connection can be established.

After establishing a remote connection, verify the SSH service status again.

```bash
systemctl is-active ssh
```

**Expected result:**

```text
active
```

### Effective SSH Security Configuration

**Environment:** Ubuntu SOC Server

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
```

Displays selected effective SSH authentication settings.

**Expected results:**

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

#### Troubleshooting: Missing SSH Privilege Separation Directory

The following message may appear when inspecting the SSH configuration before the SSH service has started:

```text
Missing privilege separation directory: /run/sshd
```

When socket-based activation is configured, verify the SSH socket and establish a remote SSH connection before repeating the configuration inspection.

Avoid making unnecessary service configuration changes before identifying the cause of the issue.

### Sudo Authentication

**Environment:** Ubuntu SOC Server

```bash
sudo -v
```

Validates or refreshes cached sudo credentials within the current authentication context.

This is useful before executing privileged commands that redirect output into evidence files.

### Secure Evidence Directory Creation

**Environment:** Ubuntu SOC Server

```bash
mkdir -p ~/soc-evidence/phase-3.2
chmod 700 ~/soc-evidence/phase-3.2
```

**Environment:** Mac Terminal

```bash
mkdir -p ~/soc-phase-3.2-evidence
chmod 700 ~/soc-phase-3.2-evidence
```

| Command | Purpose |
|---|---|
| `mkdir -p` | Creates a directory and any required parent directories |
| `chmod 700` | Restricts directory access to its owner |
| `chmod 600` | Restricts file read and write permissions to its owner |

### Privileged Evidence Collection

**Environment:** Ubuntu SOC Server

```bash
sudo -v
```

```bash
sudo ufw status verbose > ~/soc-evidence/phase-3.2/backup-firewall.txt
```

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) ' > ~/soc-evidence/phase-3.2/backup-ssh-hardening.txt
```

```bash
chmod 600 ~/soc-evidence/phase-3.2/*.txt
```

The `>` operator redirects standard output into a file, replacing its existing contents.

#### Troubleshooting: Sudo Prompts Captured in Evidence Files

During evidence collection, an initial remote command execution captured sudo authentication prompts instead of the intended verification results.

The issue was resolved by:

1. Establishing an interactive SSH session.
2. Authenticating with `sudo -v`.
3. Executing privileged commands directly on the Ubuntu server.
4. Saving and inspecting the resulting evidence files.
5. Transferring the verified files to the host using SCP.

Always inspect evidence file contents before publishing them.

### Secure File Transfer Using SCP

**Environment:** Mac Terminal

```bash
scp soc-lab:~/soc-evidence/phase-3.2/backup-firewall.txt ~/soc-phase-3.2-evidence/
```

```bash
scp soc-lab:~/soc-evidence/phase-3.2/backup-ssh-hardening.txt ~/soc-phase-3.2-evidence/
```

SCP securely transfers files between the Ubuntu SOC server and the host computer using SSH.

The `soc-lab` value represents the configured SSH host alias.

### Remote Evidence Collection

**Environment:** Mac Terminal

```bash
ssh soc-lab 'uptime; systemctl --failed' > ~/soc-phase-3.2-evidence/primary-system-health.txt
```

```bash
ssh soc-lab 'nproc; free -h; df -h /' > ~/soc-phase-3.2-evidence/primary-system-resources.txt
```

These commands execute non-privileged verification commands remotely and save their output directly to the host computer.

### Evidence File Verification

**Environment:** Mac Terminal

```bash
chmod 600 ~/soc-phase-3.2-evidence/*.txt
```

```bash
ls -lh ~/soc-phase-3.2-evidence
```

```bash
cat ~/soc-phase-3.2-evidence/primary-system-health.txt
```

| Command | Purpose |
|---|---|
| `ls -lh` | Displays file permissions, ownership, sizes, and modification dates |
| `cat` | Displays file contents for verification |
| `open` | Opens a file or directory using macOS |

To open the evidence directory in Finder:

```bash
open ~/soc-phase-3.2-evidence
```

### Controlled System Shutdown

**Environment:** Ubuntu SOC Server

```bash
sudo shutdown -h now
```

Performs a controlled operating system shutdown.

The backup and primary virtual machines should not operate simultaneously when they share potentially conflicting network identities.

### Key Takeaways

- Verify service dependencies before interpreting an inactive service as a failure.
- Understand the difference between socket activation and continuously running services.
- Validate sudo authentication before collecting privileged evidence.
- Inspect evidence contents rather than relying solely on successful file creation.
- Restrict local evidence file permissions.
- Maintain a validated recovery option before implementing major infrastructure changes.
- Review all evidence for sensitive information before publishing it.

### Related Documentation

[Phase 3.2 – SIEM Platform Selection and Deployment Preparation](03.2-siem-platform-selection-and-deployment-preparation.md)

[Phase 3.2 Supporting Evidence](../evidence/phase-3.2/)
