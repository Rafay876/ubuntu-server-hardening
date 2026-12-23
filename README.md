# Ubuntu Server Hardening Lab

Hardening an Ubuntu 26.04 LTS server in a VirtualBox VM, measured with Lynis 3.1.6 before and after.

## Result: 59 → 72

| Lynis | Before | After |
|---|---|---|
| Hardening index | 59 | 72 |
| Tests performed | 252 | 267 |
| Firewall | Not detected | Detected |
| Intrusion software | Not detected | Detected |
| Malware scanner | Not detected | Detected |

| Before | After |
|---|---|
| ![Lynis before](images/08.png) | ![Lynis after](images/56.png) |

## Steps

1. [System identification and updates](#1-system-identification-and-updates)
2. [Baseline security audit (Lynis)](#2-baseline-security-audit-lynis)
3. [Create a dedicated admin user](#3-create-a-dedicated-admin-user)
4. [Secure root access](#4-secure-root-access)
5. [SSH hardening](#5-ssh-hardening)
6. [UFW firewall](#6-ufw-firewall)
7. [AppArmor](#7-apparmor)
8. [Review running services](#8-review-running-services)
9. [Automatic security updates](#9-automatic-security-updates)
10. [Audit logging](#10-audit-logging)
11. [Supplemental hardening](#11-supplemental-hardening)
12. [Final verification](#12-final-verification)

## 1. System identification and updates

Know what you are hardening, and patch it before changing anything else.

```bash
cat /etc/os-release
```

Shows the distribution and release: Ubuntu 26.04.1 LTS.

![System identification and updates, screenshot 1](images/01.png)

```bash
sudo apt update
sudo apt upgrade
```

`update` refreshes the package lists; `upgrade` installs newer versions. 65 packages were upgraded, and a second run shows nothing pending.

![System identification and updates, screenshot 2](images/02.png)

![System identification and updates, screenshot 3](images/03.png)

![System identification and updates, screenshot 4](images/04.png)

![System identification and updates, screenshot 5](images/05.png)

## 2. Baseline security audit (Lynis)

Lynis inspects the system and produces a hardening index. Running it first gives a number to compare against.

```bash
sudo apt install -y lynis
sudo lynis audit system | tee ~/lynis-before.txt
```

Installs Lynis, runs a full audit and saves a copy of the output. Baseline: 59, with no firewall, intrusion software or malware scanner detected.

![Baseline security audit (Lynis), screenshot 6](images/06.png)

![Baseline security audit (Lynis), screenshot 7](images/07.png)

![Baseline security audit (Lynis), screenshot 8](images/08.png)

## 3. Create a dedicated admin user

A named admin account keeps daily administration off root and makes actions traceable.

```bash
sudo adduser secadmin
sudo usermod -aG sudo secadmin
```

Creates `secadmin` and adds it to the `sudo` group (`-a` appends, so other groups are kept).

![Create a dedicated admin user, screenshot 9](images/09.png)

```bash
su - secadmin
whoami
sudo whoami
```

Switches to the new user and confirms sudo works: the last command prints `root`.

![Create a dedicated admin user, screenshot 10](images/10.png)

## 4. Secure root access

Disable root password login once sudo is confirmed to work.

```bash
sudo passwd -l root
sudo passwd -S root
```

`-l` locks the root password. `-S` shows status; `L` means locked.

![Secure root access, screenshot 11](images/11.png)

![Secure root access, screenshot 12](images/12.png)

## 5. SSH hardening

Allow key-based logins only, for one named user.

```bash
sudo apt install -y openssh-server
ip a
```

Ensures the SSH server is installed and shows the VM address.

![SSH hardening, screenshot 13](images/13.png)

![SSH hardening, screenshot 14](images/14.png)

VirtualBox NAT port forwarding: host `127.0.0.1:2222` to guest port `22`.

![SSH hardening, screenshot 15](images/15.png)

```powershell
ssh-keygen -t ed25519
```

On the Windows host: generates an Ed25519 key pair with a passphrase.

![SSH hardening, screenshot 16](images/16.png)

```powershell
type "<path-to-key>.pub" | ssh -p 2222 secadmin@127.0.0.1 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Copies the public key to the server with the permissions SSH requires (PowerShell has no `ssh-copy-id`).

![SSH hardening, screenshot 17](images/17.png)

```powershell
ssh -i "<path-to-key>" -p 2222 secadmin@127.0.0.1
```

Confirms key login works before password login is turned off.

![SSH hardening, screenshot 18](images/18.png)

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf <<'EOF'
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
X11Forwarding no
AllowUsers secadmin
EOF
cat /etc/ssh/sshd_config.d/00-hardening.conf
```

Drop-in config: no root login, keys only, three attempts per connection, no X11 forwarding, only `secadmin` may log in.

![SSH hardening, screenshot 19](images/19.png)

![SSH hardening, screenshot 20](images/20.png)

```bash
sudo sshd -t && sudo systemctl restart ssh
```

`sshd -t` checks the syntax; SSH restarts only if it passes.

![SSH hardening, screenshot 21](images/21.png)

```powershell
ssh -o PubkeyAuthentication=no -p 2222 secadmin@127.0.0.1
```

Negative test: without a key the server answers `Permission denied (publickey)`.

![SSH hardening, screenshot 22](images/22.png)

```powershell
ssh -i "<path-to-key>" -p 2222 secadmin@127.0.0.1
```

Positive test: key login still works.

![SSH hardening, screenshot 23](images/23.png)

## 6. UFW firewall

Block all unsolicited inbound traffic except SSH.

```bash
sudo apt install -y ufw
```

Ensures UFW is installed.

![UFW firewall, screenshot 24](images/24.png)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status verbose
```

Sets default policies, allows SSH before enabling so the session is not locked out, then verifies.

![UFW firewall, screenshot 25](images/25.png)

## 7. AppArmor

Mandatory access control limits what a confined program can touch, even if it is compromised.

```bash
sudo apt install -y apparmor apparmor-utils
sudo systemctl enable --now apparmor
sudo aa-status
```

Installs the tools, enables the service and lists loaded profiles: 186 loaded, 110 in enforce mode.

![AppArmor, screenshot 26](images/26.png)

![AppArmor, screenshot 27](images/27.png)

## 8. Review running services

Every enabled service and open port is attack surface.

```bash
systemctl list-unit-files --type=service --state=enabled
sudo ss -tulpn
systemctl is-enabled apport.service
```

Lists enabled services and listening sockets. At this stage only SSH listened on external interfaces (the other sockets were loopback or the DHCP client). This step was a review: no service was disabled.

![Review running services, screenshot 28](images/28.png)

![Review running services, screenshot 29](images/29.png)

![Review running services, screenshot 30](images/30.png)

![Review running services, screenshot 31](images/31.png)

## 9. Automatic security updates

Security patches get installed without waiting for someone to remember.

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

Installs the tool and turns on automatic updates (answer Yes).

![Automatic security updates, screenshot 32](images/32.png)

![Automatic security updates, screenshot 33](images/33.png)

![Automatic security updates, screenshot 34](images/34.png)

```bash
sudo unattended-upgrade --dry-run --debug
```

Simulates a run to confirm the configuration works.

![Automatic security updates, screenshot 35](images/35.png)

![Automatic security updates, screenshot 36](images/36.png)

## 10. Audit logging

auditd records changes to accounts, sudo rights and SSH configuration.

```bash
sudo apt install -y auditd
```

Installs the audit daemon.

![Audit logging, screenshot 37](images/37.png)

```bash
sudo tee /etc/audit/rules.d/hardening.rules <<'EOF'
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k privilege
-w /etc/sudoers.d/ -p wa -k privilege
-w /etc/ssh/sshd_config -p wa -k sshd
-w /etc/ssh/sshd_config.d/ -p wa -k sshd
EOF
```

`-w` watches a path, `-p wa` records writes and attribute changes, `-k` tags events for searching.

![Audit logging, screenshot 38](images/38.png)

```bash
sudo augenrules --load
sudo systemctl enable --now auditd
```

Loads the rules and starts auditd at every boot.

![Audit logging, screenshot 39](images/39.png)

![Audit logging, screenshot 40](images/40.png)

```bash
sudo useradd testaudit && sudo userdel testaudit
sudo ausearch -k identity -i | tail
```

Creates and deletes a test user, then finds the event in the log, attributed to `secadmin`.

![Audit logging, screenshot 41](images/41.png)

## 11. Supplemental hardening

Extra controls beyond the baseline checklist.

```bash
sudo apt install -y aide aide-common clamav fail2ban libpam-tmpdir libpam-passwdqc apt-listchanges debsums
```

File integrity (AIDE), malware scanner (ClamAV), brute-force banning (fail2ban), per-user temp directories, password quality, change notices and package file verification.

![Supplemental hardening, screenshot 42](images/42.png)

```bash
sudo freshclam
```

Checks the ClamAV signature database is current. No malware scan was run.

![Supplemental hardening, screenshot 43](images/43.png)

```bash
sudo aideinit && sudo cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db
sudo ls -la /var/lib/aide
```

Builds the file integrity baseline and puts it in place.

![Supplemental hardening, screenshot 44](images/44.png)

![Supplemental hardening, screenshot 45](images/45.png)

```bash
sudo cp /etc/aide/aide.conf /etc/aide/aide.conf.bak
printf '\n!/run/\n!/dev/\n' | sudo tee -a /etc/aide/aide.conf
sudo aide --config /etc/aide/aide.conf --check; echo "aide_exit=$?"
```

Excludes `/run` and `/dev`, then compares the system with the baseline. The check reported differences (1 added, 531 removed, 6 changed, exit code 7). The exclusions were added after the baseline was built, which likely explains many of the removed entries, but the entries were not reviewed.

![Supplemental hardening, screenshot 46](images/46.png)

![Supplemental hardening, screenshot 47](images/47.png)

![Supplemental hardening, screenshot 48](images/48.png)

```bash
sudo tee /etc/modprobe.d/disable-usb-storage.conf <<'EOF'
install usb-storage /bin/true
EOF
sudo grep -q '^UMASK' /etc/login.defs && sudo sed -i 's/^UMASK.*/UMASK\t\t027/' /etc/login.defs || echo -e 'UMASK\t\t027' | sudo tee -a /etc/login.defs
grep '^UMASK' /etc/login.defs
sudo reboot
```

Stops the USB storage driver from loading and sets the default umask to `027` (new files are not readable by others), then reboots.

![Supplemental hardening, screenshot 49](images/49.png)

## 12. Final verification

Confirm the settings are in effect after the reboot.

```bash
sudo sshd -T | grep -Ei 'permitroot|passwordauth|maxauth|allowusers'
```

Prints the effective SSH settings.

![Final verification, screenshot 50](images/50.png)

```bash
sudo ufw status verbose
sudo aa-status
```

Firewall active; AppArmor profiles enforced.

![Final verification, screenshot 51](images/51.png)

![Final verification, screenshot 52](images/52.png)

```bash
sudo auditctl -l
sudo systemctl is-active auditd ufw fail2ban
```

Audit rules are loaded and all three services are active.

![Final verification, screenshot 53](images/53.png)

![Final verification, screenshot 54](images/54.png)

```bash
sudo lynis audit system | tee ~/lynis-after.txt
```

Final audit: hardening index 72.

![Final verification, screenshot 55](images/55.png)

![Final verification, screenshot 56](images/56.png)

## Open items

- Review the AIDE differences, rebuild the baseline with the exclusions in place, and re-run the check.
- Verify the USB storage block with `modprobe -n -v usb-storage`.
- Re-run `sudo ss -tulpn`: Postfix was pulled in as a dependency after the service review.
- Work through the remaining Lynis suggestions.

Full report: [Ubuntu_Server_Hardening_Report.docx](Ubuntu_Server_Hardening_Report.docx)
