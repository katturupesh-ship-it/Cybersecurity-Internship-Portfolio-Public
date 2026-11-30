# Milestone 05 — Penetration Testing Simulation

**Completion Status:** `COMPLETED` *(Documentation and sanitized evidence completed for the 30 November 2026 authorized simulation exercise; no vulnerability was confirmed and no remote session was obtained.)*

---

## Objective

Document the controlled penetration testing simulation activities conducted on **30 November 2026**, covering full-port TCP service/OS probing with Nmap, HTTP CGI directory enumeration with DIRB, Shellshock (`CVE-2014-6271` / `CVE-2014-6278`) module research in Metasploit Framework, and the observed negative exploitation outcomes—while enforcing strict redaction of target identifiers, discovered paths, internal network addresses, and raw exploit/payload/listener configurations.

## Scope

- **Assessment Date:** `30 November 2026`
- **Included:**
  - Full TCP port range scan (`1–65535`) with service/version and OS detection probes (`Nmap 7.99`).
  - Dictionary-based CGI path enumeration (`DIRB v2.22`).
  - Research and non-successful execution testing of Shellshock-related modules in Metasploit Framework (`CVE-2014-6271` and `CVE-2014-6278`).
- **Excluded & Privacy Boundaries:**
  - Target IP address, domain name, hosting hostname, and discovered URI paths are masked with placeholders (`[REDACTED-TARGET-IP]`, `[REDACTED-TARGET-HOST]`, `[REDACTED-TARGET-PATH]`).
  - Raw exploit commands, payload options, and local listener/handler settings are excluded from all documentation and screenshots.
  - No further scanning, exploitation, or vulnerability validation was performed beyond the documented 30 November 2026 session.

## Environment

| Component | Sanitized Context |
| :--- | :--- |
| **Testing Platform** | Kali Linux VM running inside Oracle VirtualBox on Windows |
| **Target Endpoint** | `[REDACTED-TARGET-IP]` (`[REDACTED-TARGET-HOST]`) |
| **Session Date** | `30 November 2026` |

## Tools Used

- **Nmap `7.99`** — Full-range TCP port, service-version, and OS detection probing.
- **DIRB `v2.22`** — Wordlist-based HTTP path enumeration (`4,612` generated words).
- **Metasploit Framework** — Shellshock module search (`CVE-2014-6271` / `CVE-2014-6278`) and negative validation simulation.

---

## Work Performed

1. **Port, Service & OS Probing (`Nmap 7.99`):** Scanned all `65,535` TCP ports against `[REDACTED-TARGET-IP]`, observing `12` open TCP ports (`21`, `53`, `80`, `110`, `143`, `443`, `587`, `993`, `995`, `2078`, `2096`, `3306`) and `65,523` filtered TCP ports (`no-response`).
2. **Service & OS Analysis:** Observed `Dovecot pop3d` on `110/tcp`, while most other open ports reported `tcpwrapped` or `ssl/tcpwrapped`. OS detection was inconclusive (`No exact OS matches for host`).
3. **Web Path Enumeration (`DIRB v2.22`):** Tested `4,612` dictionary entries against the target CGI path, recording `5` responses (`1` HTTP `403` and `4` non-standard HTTP `444` responses).
4. **Vulnerability Research & Simulation (`Metasploit`):** Researched Shellshock (`CVE-2014-6271` / `CVE-2014-6278`) modules and tested execution attempts. All attempts finished without creating a session (`Exploit completed, but no session was created.`).

For the full technical report, see [penetration_testing_simulation_report.md](./reports/penetration_testing_simulation_report.md).

---

## Evidence

Sanitized, metadata-stripped PNG screenshots are stored under [evidence/](./evidence/) and cataloged with limitations in [screenshots/README.md](./screenshots/README.md):

- [01-nmap-port-service-os-scan.png](./evidence/01-nmap-port-service-os-scan.png) — Nmap `7.99` scan summary (`12` open, `65,523` filtered, `Dovecot pop3d`, `tcpwrapped`, inconclusive OS detection)
- [02-dirb-cgi-bin-enumeration.png](./evidence/02-dirb-cgi-bin-enumeration.png) — DIRB `v2.22` run (`4,612` words, `5` responses: `1x 403`, `4x 444`; target IP and paths redacted)
- [03-metasploit-shellshock-modules.png](./evidence/03-metasploit-shellshock-modules.png) — Metasploit Shellshock module research listing
- [04-metasploit-no-session-outcome.png](./evidence/04-metasploit-no-session-outcome.png) — Sanitized Metasploit execution outcome (`Exploit completed, but no session was created.`)

---

## Results

- **Open / Filtered Ports:** `12` open TCP ports and `65,523` filtered TCP ports (`no-response`).
- **Service Identification:** `Dovecot pop3d` observed on `110/tcp`; most remaining open ports reported `tcpwrapped` / `ssl/tcpwrapped`.
- **OS Fingerprinting:** Inconclusive (`No exact OS matches for host`, unreliable conditions with no closed port found).
- **Directory Enumeration:** `4,612` words generated; `5` responses (`1` HTTP `403`, `4` non-standard `444`).
- **Exploitation Simulation:** **No Meterpreter session or remote access was obtained**, and **no vulnerability was confirmed**.

## Limitations

- Filtering (`65,523` filtered ports) and `tcpwrapped` responses prevented reliable service banner and OS fingerprinting.
- Non-standard HTTP `444` and `403` DIRB responses indicate denied or dropped requests rather than confirmed accessible CGI scripts or vulnerabilities.
- VirtualBox NAT networking and test conditions influenced Nmap OS guesses (e.g., VirtualBox/Slirp bridge false-positive fingerprints).
- Raw exploit commands, payload parameters, and local handler settings are intentionally excluded from public/portfolio evidence.

## Learning Outcomes

- Interpreting Nmap `tcpwrapped` results and understanding why missing closed ports causes inconclusive OS detection (`OSScan results may be unreliable`).
- Distinguishing DIRB hit counts (`403` Forbidden and non-standard `444` connection drops) from confirmed application endpoints or exploitable flaws.
- Documenting negative exploitation outcomes accurately (`no session was created`) without overstating risk or assuming vulnerability presence.
- Maintaining strict operational security and evidence sanitization when preparing penetration testing simulation reports.
