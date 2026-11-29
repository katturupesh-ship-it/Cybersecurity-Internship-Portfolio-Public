# Milestone 04 — Networking & Reconnaissance

**Completion Status:** `PENDING EVIDENCE`

> [!NOTE]
> **Sanitization & Evidence Scope:** Both this Markdown summary and the sanitized report ([college_website_network_diagnostics_report_sanitized.pdf](./reports/college_website_network_diagnostics_report_sanitized.pdf)) use consistent placeholders (`[REDACTED-TARGET-DOMAIN]`, `[REDACTED-TARGET-IP]`, `[REDACTED-ISP]`, `[REDACTED-NS-1..4]`, `[REDACTED-MX-HOST]`, `[REDACTED-CERT-SUBJECT]`, `[REDACTED-CERT-ISSUER]`, `[REDACTED-CERT-EXPIRY]`) for public portfolio sharing. Original unredacted artifacts remain privately archived offline. Findings documented in the report that lack standalone raw screenshot verification in this repository are explicitly marked `PENDING` below.

---

## Objective

Document baseline client-side network diagnostics and passive/service-reachability observations for an authorized educational web endpoint (`[REDACTED-TARGET-DOMAIN]`), consolidate the existing diagnostic PDF report under `reports/`, distinguish directly screenshot-verified outputs from unverified historical claims, and record clear methodological boundaries and limitations.

## Scope

- **Included:**
  - DNS `A`, `NS`, `MX`, and `TXT` record lookups across local and public resolvers.
  - ICMP reachability (`ping`) and path trace (`tracert`) observations.
  - TCP port 443 connectivity verification (`Test-NetConnection`).
  - HTTP-to-HTTPS redirect observation, HTTPS response headers, TLS certificate inspection, and a single `curl` timing sample.
- **Excluded (Not Performed):**
  - Nmap port scanning (including SYN scans), service-version enumeration, OS fingerprinting, vulnerability scanning, subdomain enumeration (`sublist3r`), WHOIS registration profiling, or any intrusive/exploitation activity.
  - No new scans were executed for this milestone; only historical records and previously captured evidence are documented.

## Environment

| Component | Recorded Context |
| :--- | :--- |
| **Client Operating System / Shell** | Windows PowerShell 5.1 / Windows Command Prompt (standard non-admin session) |
| **Target Domain** | `[REDACTED-TARGET-DOMAIN]` |
| **Target Public DNS Endpoint (IPv4)** | `[REDACTED-TARGET-IP]` |
| **Source Report** | [college_website_network_diagnostics_report_sanitized.pdf](./reports/college_website_network_diagnostics_report_sanitized.pdf) |

## Tools Used

- `nslookup` — DNS `A`, `NS`, `MX`, and `TXT` record queries
- `ping` — Basic ICMP Echo reachability checks *(historical PDF summary; raw screenshot pending)*
- `tracert` — Windows ICMP-based hop-by-hop route tracing
- `Test-NetConnection` — PowerShell TCP port 443 reachability check
- `curl.exe` — HTTP/HTTPS response inspection, redirect observation, and timing snapshot
- PowerShell `.NET` (`TcpClient`, `SslStream`, `X509Certificate2`) — Remote X.509 certificate metadata retrieval

---

## Methodology

1. **DNS Verification:** Queried `A` records via the local DNS resolver, Google Public DNS (`8.8.8.8`), and Cloudflare DNS (`1.1.1.1`) to check resolution consistency, alongside `NS`, `MX`, and `TXT` queries.
2. **ICMP & Path Diagnostics:** Recorded historical `ping` checks to `8.8.8.8`, `1.1.1.1`, and `[REDACTED-TARGET-IP]`, plus `tracert` runs toward `8.8.8.8` and `[REDACTED-TARGET-IP]`.
3. **Transport & Application Reachability:** Tested TCP port 443 connectivity with `Test-NetConnection` and performed benign `curl.exe` HTTP/HTTPS requests using both hostname and numeric IP.
4. **TLS Observation:** Observed Windows Schannel SNI/hostname enforcement via `curl.exe` and inspected remote X.509 certificate fields using PowerShell `.NET` `SslStream`.
5. **Non-Intrusive Boundaries:** Excluded active port scanning, directory enumeration, or vulnerability probing, and explicitly separated observed facts from interpretations.

---

## Work Performed & Findings

| # | Diagnostic Area | Summary of Findings | Verification State |
| :---: | :--- | :--- | :--- |
| 1 | **DNS Resolution** | `[REDACTED-TARGET-DOMAIN]` resolved consistently to `[REDACTED-TARGET-IP]` across the local resolver, Google DNS (`8.8.8.8`), and Cloudflare DNS (`1.1.1.1`). | `VERIFIED` (screenshot + PDF) |
| 2 | **ICMP Connectivity** | Historical report records `8.8.8.8` and `1.1.1.1` replying to 4 ping requests with 0% loss, while `ping` to `[REDACTED-TARGET-IP]` timed out. | `PENDING` *(PDF summary only; raw ping screenshot not yet added)* |
| 3 | **Traceroute Observations** | `tracert` to `[REDACTED-TARGET-IP]` showed early-hop responses (hops 1–6) followed by `Request timed out.` (hops 7–30). Historical PDF also notes `tracert` to `8.8.8.8` completed in 8 hops. | `PARTIAL` *(Target `tracert` verified in screenshot; `8.8.8.8` `tracert` `PENDING`)* |
| 4 | **TCP Port 443** | `Test-NetConnection` to `[REDACTED-TARGET-IP]:443` and `8.8.8.8:443` both returned `TcpTestSucceeded : True`. | `VERIFIED` (screenshot + PDF) |
| 5 | **HTTP to HTTPS Redirect** | Historical report records plain HTTP returning `301 Moved Permanently` redirecting to HTTPS. | `PENDING` *(PDF summary only; raw `http://` `301` screenshot not yet added)* |
| 6 | **HTTPS Response** | `curl.exe -Iv https://[REDACTED-TARGET-DOMAIN]/` returned `HTTP/1.1 200 OK` with `Server: LiteSpeed`, `X-LiteSpeed-Cache: hit`, `alt-svc: h3=":443"`, and WordPress `/wp-json/` `Link` headers. | `VERIFIED` (screenshot + PDF) |
| 7 | **TLS Certificate Validation** | `curl.exe -I https://[REDACTED-TARGET-IP]/` failed with Schannel `SEC_E_WRONG_PRINCIPAL (0x80090322)`, whereas hostname-based `curl.exe` succeeded (`200 OK`). `.NET` `SslStream` retrieved the remote X.509 certificate (`[REDACTED-CERT-ISSUER]`, subject/validity/thumbprint redacted). Note: `({$true})` callback in PowerShell `SslStream` retrieves metadata and does **not** perform validation; historical PDF claims regarding `curl --resolve` and SAN enumeration (`*.[REDACTED-TARGET-DOMAIN]` / `[REDACTED-TARGET-DOMAIN]`) lack raw screenshots here. | `PARTIAL` *(Schannel mismatch & `.NET` cert retrieval verified; `--resolve` & SAN output `PENDING`)* |
| 8 | **Performance Timing** | Historical report records a single `curl` timing sample: DNS `0.0227 s`, TCP `0.0448 s`, TLS `0.0896 s`, TTFB `0.1115 s`, total `0.1971 s` (`HTTP 200`). Not a benchmark and not independent stage durations. | `PENDING` *(PDF summary only; raw `curl -w` timing output screenshot not yet added)* |
| 9 | **DNS NS, MX & TXT Records** | `NS` returned 4 authoritative nameservers; `MX` returned `smtp.google.com` (preferences `0` and `1`); `TXT` included Microsoft verification, Google site-verification, and an SPF policy (`include:spf.protection.outlook.com +a +mx ~all`). | `VERIFIED` (screenshot + PDF) |

---

## Evidence

- **Sanitized Diagnostics Report (Public Edition):** [college_website_network_diagnostics_report_sanitized.pdf](./reports/college_website_network_diagnostics_report_sanitized.pdf)
- **Raw Screenshots Pending in `04-Networking-Reconnaissance/screenshots/`:**
  - `[PENDING]` ICMP `ping` outputs (`8.8.8.8`, `1.1.1.1`, target)
  - `[PENDING]` `tracert 8.8.8.8` (8-hop completion)
  - `[PENDING]` HTTP `301 Moved Permanently` redirect output
  - `[PENDING]` `curl --resolve`, SAN enumeration, and `curl` timing (`0.1971 s`) raw outputs

---

## Results

- Client-side DNS resolution (`A`, `NS`, `MX`, `TXT`), TCP/443 reachability, HTTPS `200 OK` response headers, and Schannel SNI/hostname behavior were confirmed in reviewed evidence.
- Historical PDF findings lacking standalone raw screenshots remain explicitly marked `PENDING` until corresponding sanitized screenshots or logs are reviewed.

## Limitations

- **Point-in-Time Snapshot:** All recorded observations reflect a single testing window and may change with DNS, routing, or hosting updates.
- **ICMP & Traceroute Ambiguity:** `ping` and `tracert` timeouts do **not** prove a network outage, packet drop, or firewall block; intermediate routers and hosting edges commonly suppress ICMP while forwarding TCP/443 traffic normally.
- **No Origin Infrastructure Inference:** `[REDACTED-TARGET-IP]` is the confirmed public DNS endpoint; underlying backend/origin infrastructure cannot be inferred from public DNS, SPF entries, or authoritative nameserver hostnames.
- **Permissive TLS Callback Caveat:** The PowerShell `SslStream` snippet with `({$true})` bypasses trust/hostname checks solely to read certificate properties and must not be represented as certificate validation.
- **Unverified Subset:** Items marked `PENDING` above rely on the historical PDF summary and await raw sanitized command screenshots.
- **No Vulnerability Claims:** No port inventory, service-version scan, or security vulnerability conclusion was performed or established.

## Learning Outcomes

- Differentiating network-layer ICMP suppression (`tracert` timeouts) from application-layer service availability (`TcpTestSucceeded : True` and `HTTP/1.1 200 OK`).
- Understanding how SNI and certificate hostname matching work on virtual-hosted HTTPS servers (`SEC_E_WRONG_PRINCIPAL` on raw IP vs. `200 OK` on hostname).
- Interpreting `NS`, `MX`, and `TXT` (`SPF` and verification) records accurately without over-claiming infrastructure ownership.
- Maintaining strict evidence integrity by marking unverified historical items as `PENDING` rather than presenting secondary summaries as independently verified.
