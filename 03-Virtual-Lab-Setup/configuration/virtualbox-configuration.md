# VirtualBox Configuration

**Status:** `PENDING EVIDENCE`

> [!NOTE]
> All values below were collected via read-only `systeminfo` and `VBoxManage.exe` inspection on the Windows host. No modifications have been made to the existing VirtualBox VM configuration.

## Verified Host & Hypervisor Environment

| Parameter | Verified Value | Source |
| :--- | :--- | :--- |
| **Host OS Name** | `Microsoft Windows 11 Home` | `systeminfo` |
| **Host OS Version** | `10.0.26300 N/A Build 26300` | `systeminfo` |
| **Host System Type** | `x64-based PC` | `systeminfo` |
| **Oracle VirtualBox Version** | `7.2.20r175154` | `VBoxManage.exe --version` |

## Kali VM Resource & Configuration Parameters

| Setting | Verified / Placeholder Value | Verification Status |
| :--- | :--- | :--- |
| **VM Name** | `kali` | Verified (`VBoxManage list vms` / `showvminfo`) |
| **Guest OS Type (VirtualBox)** | `Debian (64-bit)` (`ostype="Debian (64-bit)"`) | Verified (`showvminfo`) |
| **Assigned vCPUs** | `1` (`cpus=1`) | Verified (`showvminfo`) |
| **Assigned RAM** | `2048 MB` (`memory=2048`) | Verified (`showvminfo`) |
| **Virtual Disk Format & Capacity** | `VDI`, `20480 MBytes` (`State: created`) | Verified (`VBoxManage list hdds`) |
| **VirtualBox Guest Additions** | Active in guest (`vboxguest` and `vboxsf` kernel modules loaded) | Verified (`lsmod \| grep -i vbox`) |
| **Baseline Snapshot Created** | None listed (`SnapshotName` not present in `showvminfo`) | Verified (none configured yet) |
| **Network Adapter 1** | Enabled — `nat` (`nic1="nat"`) | Verified (`showvminfo`) |
| **VirtualBox UI Screenshots (`01`, `02`)** | `PENDING` | Pending capture |

## Sanitized Host Verification Output

```text
OS Name:                       Microsoft Windows 11 Home
OS Version:                    10.0.26300 N/A Build 26300
System Type:                   x64-based PC

VirtualBox Version: 7.2.20r175154

name="kali"
ostype="Debian (64-bit)"
memory=2048
cpus=1
VMState="poweroff"
VMStateChangeTime="2026-11-28T13:59:34.000000000"
nic1="nat"

State:          created
Storage format: VDI
Capacity:       20480 MBytes
```

*(Note: VirtualBox `list vms` also showed an unrelated `<inaccessible>` VM entry, which was left untouched and excluded from this lab documentation.)*

## Remaining Verification Steps

1. Capture read-only VirtualBox Manager VM summary screenshot (`01-virtualbox-manager-vm-summary`).
2. Capture read-only `kali` **Settings → Network → Adapter 1 (NAT)** screenshot (`02-virtualbox-network-nat-settings`).
3. Create a clean baseline snapshot when ready (after reviewing available disk space).
