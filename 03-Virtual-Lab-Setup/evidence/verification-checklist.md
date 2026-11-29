# Milestone 03 — Verification Checklist

**Status:** `PENDING EVIDENCE`

This checklist tracks independent, read-only verification of the existing Kali Linux virtual lab without modifying its current configuration. Local network identifiers are represented using sanitized placeholders for public sharing.

## 1. Host & Hypervisor Verification

- [x] Record Windows OS edition and version (`Microsoft Windows 11 Home`, `10.0.26300 N/A Build 26300`, `x64-based PC`)
- [x] Record Oracle VirtualBox version (`7.2.20r175154`)
- [x] Verify Kali VM CPU, RAM, and storage allocation via `VBoxManage` (`1` vCPU, `2048 MB` RAM, `20480 MBytes` VDI)
- [x] Verify VirtualBox Guest Additions kernel modules inside guest (`vboxguest` and `vboxsf` loaded via `lsmod`)
- [ ] Create and confirm a baseline VM snapshot (none currently listed; note `/dev/sda1` has `2.0G` free)

## 2. Kali Linux System Verification (Read-Only)

- [x] Capture `cat /etc/os-release` (`Kali GNU/Linux Rolling`, `2026.3`)
- [x] Capture `uname -a` (`Linux kali 7.1.5+kali-amd64 ... x86_64`)
- [x] Capture `df -h` (`/dev/sda1` `19G` total, `16G` used, `2.0G` avail, `89%`)
- [x] Capture `free -h` (`1.9Gi` RAM, `1.1Gi` swap)
- [x] Confirm non-root user and `sudo` access (`whoami && id` -> `kali`, `uid=1000`, `sudo` group)

## 3. Network Configuration Verification (Read-Only)

- [x] Confirm `eth0` dynamic NAT IPv4 address (`[REDACTED-LOCAL-IP]` via `ip addr show eth0`)
- [x] Confirm default route via NAT gateway (`[REDACTED-GATEWAY]` via `ip route`)
- [x] Inspect DNS configuration (`cat /etc/resolv.conf` -> `[REDACTED-LOCAL-DNS]`)
- [x] Verify VirtualBox Adapter 1 is set to `NAT` (`nic1="nat"` via `VBoxManage`)

## 4. Evidence & Documentation Review

- [x] Sanitize, crop, and export genuine Kali verification screenshots (`03`, `04`, `05`) as metadata-free PNGs under `03-Virtual-Lab-Setup/screenshots/`
- [ ] Add VirtualBox Manager & VM Network Settings screenshots (`01` and `02`) to `03-Virtual-Lab-Setup/screenshots/`
- [x] Update documentation with sanitized, verified command outputs (`configuration/`, `installation/`, `networking/`)
- [x] Confirm no secrets, tokens, private IPs, MAC addresses, or wallpaper edges remain in `03-Virtual-Lab-Setup/`
- [ ] Complete remaining VirtualBox UI evidence / snapshot and update Milestone 03 status from `PENDING EVIDENCE` to `COMPLETED`
