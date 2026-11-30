# Milestone 05 — Screenshots & Evidence Notes

All evidence images for Milestone 05 are stored in sanitized, metadata-stripped PNG format under [`../evidence/`](../evidence/). Original unredacted screenshots are **not** stored in this repository.

---

## Included Evidence Files

| # | Evidence File | Contents Preserved | Redactions & Cropping Applied |
| :---: | :--- | :--- | :--- |
| 1 | [01-nmap-port-service-os-scan.png](../evidence/01-nmap-port-service-os-scan.png) | Nmap `7.99` scan summary (`12` open TCP ports, `65,523` filtered ports, `Dovecot pop3d` on `110/tcp`, `tcpwrapped` services, inconclusive OS detection warning) | Cropped to VirtualBox window (Windows desktop & icons removed); target IP and hosting PTR masked (`[TARGET-IP]`, `[REDACTED-TARGET-HOST-AND-IP]`). |
| 2 | [02-dirb-cgi-bin-enumeration.png](../evidence/02-dirb-cgi-bin-enumeration.png) | DIRB `v2.22` run (`4,612` words, `FOUND: 5`, one `CODE:403\|SIZE:55` and four `CODE:444\|SIZE:0` responses) | Cropped to VirtualBox window; target IP and all 5 discovered paths masked (`[TARGET-IP]`, `[REDACTED-TARGET-PATH-1..5]`). |
| 3 | [03-metasploit-shellshock-modules.png](../evidence/03-metasploit-shellshock-modules.png) | Metasploit Framework `search shellshock` module list (`CVE-2014-6271` / `CVE-2014-6278` related modules) | Cropped to VirtualBox window (Windows desktop & icons removed). Contains no target IP, path, payload config, or listener details. |
| 4 | [04-metasploit-no-session-outcome.png](../evidence/04-metasploit-no-session-outcome.png) | Negative validation outcome (`Command Stager progress - 100.00% done` and `Exploit completed, but no session was created.`) | Cropped to VirtualBox window; all `set` commands, `RHOSTS`, `RPATH`, `TARGETURI`, `exploit` commands, and `Started reverse TCP handler` lines masked (`[REDACTED-EXPLOIT-COMMANDS-AND-OPTIONS]`, `[REDACTED-HANDLER]`). |

---

## Excluded Screenshots

Two additional session screenshots were intentionally **excluded** from the repository per security and privacy requirements:

1. **Metasploit module options capture:** Excluded because it displayed raw payload selection, internal host address, port, and listener configuration parameters.
2. **Earlier Metasploit execution subset:** Excluded as redundant with `04-metasploit-no-session-outcome.png` and containing raw exploit commands, target IP, URI path, and handler settings.

---

## Evidence Limitations

- **Sanitized Public/Portfolio Visibility:** Because target IP, hosting PTR, discovered paths, and raw Metasploit commands/listener parameters are masked, those redacted values cannot be inspected from the PNGs alone.
- **Image Metadata Stripped:** All PNGs were exported as flattened `Format24bppRgb` images with zero EXIF/tEXt/iTXt/zTXt/tIME metadata chunks (`meta_chunks = []`).
- **No Confirmed Vulnerability:** None of the screenshots indicate a confirmed vulnerability, shell, or Meterpreter session.
