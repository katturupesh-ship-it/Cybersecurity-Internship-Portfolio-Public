# Milestone 03 — Virtual Lab Setup (Kali Linux on VirtualBox)

**Completion Status:** `PENDING EVIDENCE`

> [!NOTE]
> **Sanitized Public Evidence:** Screenshots and Markdown outputs in this milestone have been sanitized for public GitHub visibility. Local/NAT IPv4 and IPv6 addresses, gateway addresses, local DNS resolver addresses, VM MAC identifiers, and host desktop wallpaper edges have been cropped or masked with consistent placeholders (`[REDACTED-LOCAL-IP]`, `[REDACTED-GATEWAY]`, `[REDACTED-LOCAL-DNS]`, `[REDACTED-VM-MAC]`, `[REDACTED-LOCAL-IPV6]`).

---

## Objective

Document the existing Kali Linux virtual machine environment hosted on Windows via Oracle VirtualBox, record verified host, hypervisor, guest OS, and NAT network details through read-only checks, and track remaining evidence and future isolated lab planning.

## Scope

- **Included:**
  - Overview of Kali Linux and the purpose of a virtualized cybersecurity lab.
  - Read-only verification of the Windows host, Oracle VirtualBox hypervisor, Kali Linux guest OS, and NAT networking configuration.
  - Organization of sanitized terminal verification screenshots and tracking of remaining pending evidence.
- **Excluded:**
  - Modifying the existing Kali Linux VM or altering its network settings.
  - Creating an isolated multi-VM attack/target network (planned for future work).
  - Active scanning, package installation, or penetration testing exercises.

## Environment

| Component | Verified Configuration (Sanitized) | Verification State |
| :--- | :--- | :--- |
| **Host Operating System** | Microsoft Windows 11 Home (`10.0.26300 N/A Build 26300`, `x64-based PC`) | Verified via `systeminfo` |
| **Hypervisor** | Oracle VirtualBox `7.2.20r175154` | Verified via `VBoxManage --version` |
| **Guest VM Name / Type** | `kali` (`Debian (64-bit)`) | Verified via `VBoxManage` |
| **Guest Operating System** | Kali GNU/Linux Rolling `2026.3` (`kali-rolling`) | Verified via `/etc/os-release` |
| **Linux Kernel** | `7.1.5+kali-amd64` (`7.1.5-1kali1`, `x86_64`) | Verified via `uname -a` |
| **Allocated Compute & Storage** | `1` vCPU, `2048 MB` RAM, `VDI` (`20480 MBytes` capacity; `/dev/sda1` `19G`) | Verified via `VBoxManage` & `df -h` |
| **Network Mode** | NAT (`nic1="nat"`) | Verified via `VBoxManage` |
| **Network Interface** | `eth0` (`UP`, MTU `1500`, `[REDACTED-VM-MAC]`) | Verified via `ip addr show eth0` |
| **Guest NAT IPv4 Address** | `[REDACTED-LOCAL-IP]` (VirtualBox NAT DHCP subnet `[REDACTED-NAT-SUBNET]`) | Verified via `ip addr show eth0` |
| **Default Gateway** | `[REDACTED-GATEWAY]` (metric `100`) | Verified via `ip route` |

> [!NOTE]
> These verified outputs describe the existing VM environment collected via read-only inspection, with local IP/MAC identifiers redacted for public sharing. Original installation media/checksum provenance, baseline VM snapshots, and VirtualBox Manager UI screenshots (`01` and `02`) remain pending.

## Tools Used

- **Oracle VirtualBox (`7.2.20r175154`)** — Type-2 desktop hypervisor on Windows 11 Home host (`VBoxManage.exe` used read-only).
- **Kali Linux (`2026.3`)** — Debian-based security distribution running as the guest VM.
- **Standard Linux Read-Only Utilities** — `/etc/os-release`, `uname`, `whoami`, `id`, `df`, `free`, `lsmod`, `ip`, and `/etc/resolv.conf`.
- **Git / GitHub** — Version-controlled documentation management.

---

## 1. Introduction to Kali Linux

Kali Linux is an open-source, Debian-based Linux distribution maintained by Offensive Security, purpose-built for information security tasks including penetration testing, security research, computer forensics, and reverse engineering. It provides a standardized environment with curated security utilities, package repositories, and kernel support suitable for authorized security assessments.

## 2. Purpose of the Cybersecurity Virtual Lab

A dedicated virtual lab separates security testing tools from the primary Windows host operating system. Key benefits include:

- **Containment & Safety:** Reduces the risk of unintended changes or tool conflicts on the host workstation.
- **Reproducibility:** Virtual snapshots allow clean rollbacks before and after exercises.
- **Controlled Networking:** Virtual adapters enable flexible topologies (e.g., NAT for updates, Host-Only/Internal networks for isolated testing).
- **Portability & Documentation:** Standardized VM configurations simplify documenting repeatable security workflows.

## 3. VirtualBox Environment

The lab runs on **Oracle VirtualBox `7.2.20r175154`** installed on a **Microsoft Windows 11 Home (`10.0.26300 N/A Build 26300`, `x64-based PC`)** host. Read-only hypervisor inspection confirmed the VM `kali` (`Debian (64-bit)`) configured with `1` vCPU, `2048 MB` RAM, a `20480 MBytes` `VDI` virtual disk, and Adapter 1 attached to `nat`, with no snapshots currently listed.

Full hypervisor and VM resource details are documented in [virtualbox-configuration.md](./configuration/virtualbox-configuration.md).

## 4. Kali Linux Installation Overview

The Kali Linux guest VM was already installed prior to setting up this portfolio. Read-only inspection inside the running VM verified `Kali GNU/Linux Rolling` (`VERSION="2026.3"`, `kali-rolling`) running kernel `7.1.5+kali-amd64 #1 SMP PREEMPT_DYNAMIC Kali 7.1.5-1kali1 (2026-07-29) x86_64` with the Xfce desktop environment and VirtualBox Guest Additions kernel modules (`vboxguest` and `vboxsf`) loaded.

Original installation provenance (installer ISO vs. pre-built VM image and SHA-256 checksum verification) was not captured during initial setup and remains marked as `[PENDING VERIFICATION]` in [kali-installation.md](./installation/kali-installation.md).

## 5. Existing VM Configuration

The existing Kali Linux virtual machine configuration has been verified read-only without modification:

- **Host OS:** Microsoft Windows 11 Home (`10.0.26300 N/A Build 26300`, `x64-based PC`)
- **Hypervisor:** Oracle VirtualBox `7.2.20r175154`
- **VM Name & Guest Type:** `kali` (`Debian (64-bit)`)
- **Compute & Memory:** `1` vCPU, `2048 MB` RAM (`1.9Gi` total memory + `1.1Gi` swap visible in `free -h`)
- **Storage:** `VDI` disk (`20480 MBytes` capacity); `/dev/sda1` (`19G` total, `16G` used, `2.0G` available, `89%` used)
- **User Account:** Non-root default lab user `kali` (`uid=1000`, `gid=1000`) with `sudo`, `wireshark`, `vboxsf`, and standard groups
- **Network Adapter 1:** `NAT`, interface `eth0`, IPv4 `[REDACTED-LOCAL-IP]`, default gateway `[REDACTED-GATEWAY]`
- **VirtualBox Guest Additions:** Kernel modules `vboxguest` and `vboxsf` active
- **Snapshots:** None listed

## 6. NAT Networking Explanation

Under VirtualBox **NAT (Network Address Translation)** mode:

- VirtualBox creates a private virtual network for the guest VM using an isolated NAT subnet (`[REDACTED-NAT-SUBNET]`).
- The guest interface (`eth0`) receives a dynamic DHCP lease (`[REDACTED-LOCAL-IP]`) from VirtualBox's built-in DHCP engine, and VirtualBox's virtual router acts as the default gateway (`[REDACTED-GATEWAY]`).
- **Outbound Access:** The Kali guest can initiate outbound connections (e.g., `apt` updates, package downloads, DNS resolution) through the Windows host's network stack.
- **Inbound Isolation:** External hosts on the local LAN cannot directly initiate unsolicited connections to the guest without explicit port-forwarding rules.
- **Lab Implication:** NAT is suitable for initial OS setup and software updates, whereas multi-VM attack/target exercises require an isolated internal or host-only network segment.

Additional details and sanitized command outputs are documented in [network-configuration.md](./networking/network-configuration.md).

## 7. Basic System Verification

Read-only verification inside the running Kali terminal confirmed:

- **OS Release:** `Kali GNU/Linux Rolling` (`2026.3`, `ID_LIKE=debian`)
- **Kernel:** `Linux kali 7.1.5+kali-amd64 #1 SMP PREEMPT_DYNAMIC Kali 7.1.5-1kali1 (2026-07-29) x86_64 GNU/Linux`
- **User Context:** `kali` (`uid=1000(kali)`, member of `sudo`, `wireshark`, `vboxsf`, etc.)
- **Disk (`/dev/sda1`):** `19G` size, `16G` used, `2.0G` available (`89%` usage)
- **Memory:** `1.9Gi` total (`794Mi` used, `552Mi` free, `1.1Gi` available); `1.1Gi` swap (`0B` used)
- **VirtualBox Modules:** `vboxsf` and `vboxguest` loaded

Detailed outputs are recorded in [kali-installation.md](./installation/kali-installation.md) and evidenced by `03-kali-system-verification-part1.png` and `04-kali-system-verification-part2.png`.

## 8. Network Configuration Verification

Passive, read-only network inspection inside Kali confirmed:

- **`eth0` Status:** `UP` (`mtu 1500`, `qdisc fq_codel`, MAC `[REDACTED-VM-MAC]`)
- **IPv4 Address:** `[REDACTED-LOCAL-IP]` (`scope global dynamic`, `noprefixroute`)
- **Routing (`ip route`):** `default via [REDACTED-GATEWAY] dev eth0 proto dhcp src [REDACTED-LOCAL-IP] metric 100` and `[REDACTED-NAT-SUBNET] dev eth0 proto kernel scope link src [REDACTED-LOCAL-IP] metric 100`
- **DNS (`/etc/resolv.conf`):** Generated by NetworkManager (`nameserver [REDACTED-LOCAL-DNS]` IPv4 and IPv6)

Full sanitized output is recorded in [network-configuration.md](./networking/network-configuration.md) and evidenced by `05-kali-network-verification.png`.

## 9. Screenshots and Evidence

Three sanitized, metadata-free PNG screenshots have been organized under `screenshots/`:

- [03-kali-system-verification-part1.png](./screenshots/03-kali-system-verification-part1.png) (cropped to VirtualBox window; host wallpaper removed)
- [04-kali-system-verification-part2.png](./screenshots/04-kali-system-verification-part2.png) (cropped to VirtualBox window; host wallpaper removed)
- [05-kali-network-verification.png](./screenshots/05-kali-network-verification.png) (MAC, local/NAT IPv4, IPv6, gateway, and DNS redacted)

VirtualBox Manager UI screenshots (`01` and `02`) remain `PENDING`. See [screenshots/README.md](./screenshots/README.md) and [verification-checklist.md](./evidence/verification-checklist.md).

## 10. Future Isolated Lab Setup

> [!WARNING]
> **Not Yet Created:** An isolated multi-VM penetration testing lab has **not** been configured yet. The current environment consists solely of the existing Kali Linux VM on NAT networking.

For future milestones (such as Milestone 05 — Penetration Testing Simulation), the planned architecture will introduce:

- A dedicated VirtualBox **Internal Network** or **Host-Only Network** (separate from the host LAN and internet).
- Intentionally vulnerable practice target VMs (e.g., Metasploitable or OWASP-focused lab VMs) placed on the isolated subnet.
- Clean baseline VM snapshots prior to any active testing (noting that `/` on `kali` is currently at `89%` capacity with `2.0G` free, so disk capacity should be reviewed before adding heavy tools or snapshots).

## 11. Limitations and Pending Work

- **Unverified Installation Provenance:** Original installation image type (installer ISO vs. pre-built VirtualBox image), SHA-256 checksum verification, and metapackage selection were not recorded prior to portfolio creation.
- **Public Sanitization Masks:** Local/NAT IPv4, IPv6, gateway, DNS, and MAC values are masked in public artifacts and therefore cannot be inspected directly from the public PNGs alone.
- **Pending VirtualBox UI Screenshots:** Screenshots `01-virtualbox-manager-vm-summary` and `02-virtualbox-network-nat-settings` are still `PENDING`.
- **No Baseline Snapshot Confirmed:** `VBoxManage showvminfo` showed no snapshots currently configured on `kali`.
- **Limited Free Disk Space:** Root partition `/dev/sda1` is at `89%` utilization (`2.0G` available out of `19G`).
- **Single-VM NAT Topology:** NAT networking provides outbound connectivity for maintenance but does not provide an isolated multi-host attack/target lab network.
- **No VM Modifications Performed:** Per scope constraints, the existing Kali VM and its network settings were left completely untouched.

## 12. Completion Checklist

- [x] Verify Windows host OS (`Windows 11 Home`, Build `26300`, `x64`) and Oracle VirtualBox (`7.2.20r175154`)
- [x] Verify existing VM compute/storage/NAT settings via read-only `VBoxManage` inspection (`1` vCPU, `2048 MB` RAM, `20480 MBytes` VDI, `nic1="nat"`)
- [x] Capture and verify read-only Kali system outputs (`/etc/os-release`, `uname -a`, `whoami && id`, `df -h`, `free -h`, `lsmod | grep -i vbox`)
- [x] Capture and verify read-only Kali network outputs (`ip addr show eth0`, `ip route`, `cat /etc/resolv.conf`)
- [x] Sanitize and export genuine Kali verification screenshots (`03`, `04`, `05`) as metadata-free PNGs under `screenshots/`
- [ ] Capture VirtualBox Manager & VM Network Settings screenshots (`01` and `02`)
- [ ] Create and verify a clean baseline VM snapshot (and review `2.0G` remaining disk space)
- [ ] Review all remaining evidence and update status to `COMPLETED`

---

## Work Performed

- Collected read-only Windows host and Oracle VirtualBox configuration details without modifying the VM.
- Executed and verified read-only Kali Linux system and network inspection commands inside the running `kali` VM.
- Cropped host desktop wallpaper, masked local/NAT IPs, DNS resolvers, gateway, and VM MAC identifiers, and exported sanitized PNGs under `03-Virtual-Lab-Setup/screenshots/`.

## Evidence

- [Verification Checklist](./evidence/verification-checklist.md) — `PENDING EVIDENCE`
- [Screenshots Index](./screenshots/README.md) — 3 sanitized PNGs added; `01` & `02` `PENDING`
- [Kali Installation & System Verification](./installation/kali-installation.md)
- [VirtualBox Configuration](./configuration/virtualbox-configuration.md)
- [Network Configuration](./networking/network-configuration.md)

## Results

- Host (`Windows 11 Home 10.0.26300`), hypervisor (`VirtualBox 7.2.20r175154`), guest OS (`Kali GNU/Linux Rolling 2026.3`, kernel `7.1.5+kali-amd64`), Guest Additions (`vboxguest`, `vboxsf`), and NAT networking (`eth0`, `UP`, DHCP-assigned NAT route) were verified via read-only commands and sanitized screenshots.
- Milestone status remains `PENDING EVIDENCE` pending VirtualBox UI screenshots (`01`, `02`) and baseline snapshot verification.

## Limitations

- See Section 11 (Limitations and Pending Work) above.

## Learning Outcomes

- Understanding how VirtualBox NAT networking isolates guest interfaces behind a virtual gateway while forwarding DNS and outbound traffic through the host.
- Performing non-intrusive, read-only host and guest verification to build auditable lab documentation without altering system state.
- Applying public-release sanitization (removing wallpaper edges, redacting IPs/MACs/DNS, and stripping metadata) while preserving technical clarity.
