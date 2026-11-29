# Milestone 03 — Screenshots Index

**Status:** `PENDING EVIDENCE`

Three genuine Kali Linux terminal verification screenshots have been sanitized, cropped to exclude host desktop wallpaper, stripped of metadata (`meta_chunks = []`), and exported as PNGs under this directory. The two Oracle VirtualBox Manager UI screenshots remain `PENDING`.

## Screenshots Inventory

| # | Filename | Description | Status |
| :---: | :--- | :--- | :--- |
| 1 | `01-virtualbox-manager-vm-summary` | VirtualBox Manager showing the `kali` VM summary and settings | `PENDING` |
| 2 | `02-virtualbox-network-nat-settings` | VirtualBox VM **Settings -> Network** showing Adapter 1 set to NAT | `PENDING` |
| 3 | [03-kali-system-verification-part1.png](./03-kali-system-verification-part1.png) | Sanitized VM terminal output of `cat /etc/os-release`, `uname -a`, `whoami && id`, and `df -h` (wallpaper cropped) | `VERIFIED (SANITIZED)` |
| 4 | [04-kali-system-verification-part2.png](./04-kali-system-verification-part2.png) | Sanitized VM terminal output of `df -h`, `free -h`, and `lsmod \| grep -i vbox` (wallpaper cropped) | `VERIFIED (SANITIZED)` |
| 5 | [05-kali-network-verification.png](./05-kali-network-verification.png) | Sanitized VM terminal output of `ip addr show eth0`, `ip route`, and `cat /etc/resolv.conf` (IPs, MAC, gateway, DNS redacted) | `VERIFIED (SANITIZED)` |

## Screenshot Guidelines

- Crop out host desktop wallpaper, personal Windows username paths, or unrelated windows before committing.
- Redact local/NAT IPv4 and IPv6 addresses, gateway/DNS addresses, and VM MAC addresses with solid opaque blocks.
- Export flattened PNGs with metadata stripped (`meta_chunks = []`).
