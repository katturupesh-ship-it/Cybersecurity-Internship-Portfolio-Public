# Kali Linux Installation & System Verification

**Status:** `PENDING EVIDENCE`

> [!NOTE]
> The Kali Linux VM already existed in Oracle VirtualBox prior to portfolio setup. Live guest OS, kernel, user, disk, memory, and VirtualBox Guest module details were verified via read-only terminal commands; original installation media provenance remains unverified. Screenshots were cropped to the VirtualBox window to exclude host desktop wallpaper.

## Verified Guest Baseline

| Parameter | Value | Verification Status |
| :--- | :--- | :--- |
| **Distribution (`PRETTY_NAME`)** | `Kali GNU/Linux Rolling` | Verified (`/etc/os-release`) |
| **Release Version (`VERSION`)** | `2026.3` (`VERSION_CODENAME=kali-rolling`) | Verified (`/etc/os-release`) |
| **OS Family** | `ID=kali`, `ID_LIKE=debian` | Verified (`/etc/os-release`) |
| **Kernel** | `Linux kali 7.1.5+kali-amd64 #1 SMP PREEMPT_DYNAMIC Kali 7.1.5-1kali1 (2026-07-29)` | Verified (`uname -a`) |
| **Architecture** | `x86_64 GNU/Linux` | Verified (`uname -a`) |
| **Primary User & Privileges** | `kali` (`uid=1000`, `gid=1000`; member of `sudo`, `wireshark`, `vboxsf`, etc.) | Verified (`whoami && id`) |
| **Root Filesystem (`/dev/sda1`)** | `19G` total, `16G` used, `2.0G` available (`89%` used) | Verified (`df -h`) |
| **Memory & Swap** | `1.9Gi` RAM (`794Mi` used, `1.1Gi` available), `1.1Gi` swap (`0B` used) | Verified (`free -h`) |
| **VirtualBox Guest Modules** | `vboxsf` (`49152`), `vboxguest` (`57344`) loaded | Verified (`lsmod \| grep -i vbox`) |
| **Installation Source (ISO vs. Pre-built VM)** | `[PENDING VERIFICATION]` | Not independently verifiable from live OS |
| **ISO / Archive SHA-256 Checksum Verified** | `[PENDING VERIFICATION]` | Not recorded prior to portfolio setup |
| **Metapackage Selection** | `[PENDING VERIFICATION]` | Pending |

## Verified Read-Only System Output

Transcribed from sanitized screenshots [03-kali-system-verification-part1.png](../screenshots/03-kali-system-verification-part1.png) and [04-kali-system-verification-part2.png](../screenshots/04-kali-system-verification-part2.png):

```text
$ cat /etc/os-release
PRETTY_NAME="Kali GNU/Linux Rolling"
NAME="Kali GNU/Linux"
VERSION_ID="2026.3"
VERSION="2026.3"
VERSION_CODENAME=kali-rolling
ID=kali
ID_LIKE=debian
HOME_URL="https://www.kali.org/"
SUPPORT_URL="https://forums.kali.org/"
BUG_REPORT_URL="https://bugs.kali.org/"
ANSI_COLOR="1;31"

$ uname -a
Linux kali 7.1.5+kali-amd64 #1 SMP PREEMPT_DYNAMIC Kali 7.1.5-1kali1 (2026-07-29) x86_64 GNU/Linux

$ whoami && id
kali
uid=1000(kali) gid=1000(kali) groups=1000(kali),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),100(users),101(scanner),108(wireshark),116(kaboxer),965(vboxsf),977(bluetooth),989(netdev),999(lpadmin)

$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            950M     0  950M   0% /dev
tmpfs           197M 1004K  196M   1% /run
/dev/sda1        19G   16G  2.0G  89% /
tmpfs           985M  4.0K  985M   1% /dev/shm
none            1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
tmpfs           985M  8.0K  985M   1% /tmp
none            1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs           197M  108K  197M   1% /run/user/1000

$ free -h
               total        used        free      shared  buff/cache   available
Mem:           1.9Gi       794Mi       552Mi        11Mi       773Mi       1.1Gi
Swap:          1.1Gi          0B       1.1Gi

$ lsmod | grep -i vbox
vboxsf                 49152  0
vboxguest              57344  7 vboxsf
```
