# Network Diagnostics — Public-Safe Evidence & Summary

**Completion Status:** `IN PROGRESS` *(Sanitized for public sharing; awaiting final review before commit)*

> [!NOTE]
> **Sanitized Public Evidence:** All screenshots in [evidence-redacted/](./evidence-redacted/) and the findings documented here have been permanently sanitized for public portfolio sharing. Local host IPs, local IPv6/gateway addresses, ISP/internal traceroute hops, target domain/IP/PTR/nameserver identifiers, certificate subject/thumbprint/exact validity timestamps, and verification TXT tokens have been replaced with solid opaque redactions and consistent placeholders (`[REDACTED-LOCAL-IP]`, `[REDACTED-TARGET-IP]`, `[REDACTED-TARGET-DOMAIN]`). Unredacted values cannot be inspected from the public artifacts alone.

---

## Objective

Document baseline client-side network diagnostics performed from a Windows host against an authorized educational web target (`[REDACTED-TARGET-DOMAIN]` / `[REDACTED-TARGET-IP]`), using flattened, metadata-stripped, privacy-redacted PowerShell and Command Prompt screenshots suitable for public GitHub visibility.

## Scope

- **Included:**
  - DNS resolution consistency checks (`nslookup` against local resolver, `8.8.8.8`, and `1.1.1.1`) and DNS `NS`, `MX`, and `TXT` record queries.
  - Standard TCP port 443 reachability (`Test-NetConnection`).
  - HTTPS header and SNI/hostname behavior inspection (`curl.exe -Iv` and `curl.exe -I`).
  - TLS certificate metadata retrieval using PowerShell `.NET` `SslStream`.
  - ICMP/route trace observation (`tracert`) and analysis of its diagnostic limitations.
- **Excluded:**
  - Port scanning, Nmap enumeration, OS fingerprinting, directory brute-forcing, vulnerability exploitation, or modifying target infrastructure.
  - Exposing local host IPs, gateway/DNS addresses, internal/ISP traceroute hops, target identities, exact cert validity timestamps, or verification tokens.

## Environment

| Component | Observed Context (Sanitized) |
| :--- | :--- |
| **Client Host** | Windows PowerShell 5.1 / Windows Command Prompt (non-admin session, `IsAdmin : False`) |
| **Client Interface** | `Wi-Fi` (`[REDACTED-LOCAL-IP]`, `[REDACTED-GATEWAY]`, `[REDACTED-LOCAL-DNS]`) |
| **Target Domain** | `[REDACTED-TARGET-DOMAIN]` |
| **Target Public IPv4 (A Record)** | `[REDACTED-TARGET-IP]` |

## Tools Used

- `tracert` (Windows Command Prompt)
- `nslookup` (Windows PowerShell 5.1)
- `Test-NetConnection` (Windows PowerShell 5.1)
- `curl.exe` (`curl/8.22.0` with Windows Schannel TLS backend)
- `.NET` `TcpClient`, `SslStream`, and `X509Certificate2` (certificate metadata inspection)

---

## Work Performed

1. Verified DNS `A`, `NS`, `MX`, and `TXT` resolution behavior for `[REDACTED-TARGET-DOMAIN]` across `[REDACTED-LOCAL-DNS]`, Google Public DNS (`8.8.8.8`), and Cloudflare DNS (`1.1.1.1`).
2. Verified TCP port 443 connectivity to both `[REDACTED-TARGET-IP]` and `8.8.8.8`.
3. Tested HTTPS connectivity using `curl.exe` against both the target hostname (`https://[REDACTED-TARGET-DOMAIN]/`) and raw IP (`https://[REDACTED-TARGET-IP]/`) to observe Schannel SNI/hostname behavior.
4. Retrieved and inspected remote X.509 certificate metadata via `.NET` `SslStream` (distinct from certificate validation).
5. Executed `tracert` toward `[REDACTED-TARGET-IP]` and documented why hop timeouts do not contradict successful TCP/443 HTTPS reachability.
6. Applied irreversible opaque redactions to all sensitive local and target identifiers (including exact certificate validity timestamps) and exported flattened, metadata-free PNG copies under [evidence-redacted/](./evidence-redacted/).

---

## Evidence (Sanitized for Public Sharing)

All screenshots below are flattened PNG exports stripped of image metadata (`meta_chunks = []`) with opaque redactions over private network addresses, ISP hops, target identifiers, exact certificate validity timestamps, and tokens:

| # | Redacted Screenshot | Diagnostic Focus |
| :---: | :--- | :--- |
| 1 | [01-traceroute-to-target.png](./evidence-redacted/01-traceroute-to-target.png) | `tracert` toward `[REDACTED-TARGET-IP]` (target IP & hops 1–6 redacted; hops 7–30 timeouts preserved) |
| 2 | [02-dns-txt-and-resolver-consistency.png](./evidence-redacted/02-dns-txt-and-resolver-consistency.png) | `TXT` records (domain, tokens & target SPF hosts redacted) & `nslookup` via `8.8.8.8` / `1.1.1.1` |
| 3 | [03-https-headers-and-tls-inspection.png](./evidence-redacted/03-https-headers-and-tls-inspection.png) | `curl.exe` response headers (`LiteSpeed`, `X-LiteSpeed-Cache`, `Date`) & `.NET` cert retrieval (subject, validity timestamps & thumbprint redacted) |
| 4 | [04-dns-ns-mx-txt-queries.png](./evidence-redacted/04-dns-ns-mx-txt-queries.png) | `nslookup` queries for `NS`, `MX`, and `TXT` (local DNS, target domain, NS hostnames/IPs redacted) |
| 5 | [05-https-curl-verbose-headers.png](./evidence-redacted/05-https-curl-verbose-headers.png) | `curl.exe -Iv https://[REDACTED-TARGET-DOMAIN]/` connection & HTTP response headers |
| 6 | [06-https-ip-vs-hostname-curl.png](./evidence-redacted/06-https-ip-vs-hostname-curl.png) | `curl.exe -I https://[REDACTED-TARGET-IP]/` Schannel error vs. `https://[REDACTED-TARGET-DOMAIN]/` `200 OK` |
| 7 | [07-tcp-443-test-netconnection.png](./evidence-redacted/07-tcp-443-test-netconnection.png) | `Test-NetConnection` TCP/443 checks to `[REDACTED-TARGET-IP]` and `8.8.8.8` (local/target IPs & PTR redacted) |

For detailed observations, fact-vs-interpretation separation, and caveats, see [findings.md](./findings.md).

---

## Results

- **DNS Consistency:** `[REDACTED-TARGET-DOMAIN]` resolved consistently to the same target IPv4 address (`[REDACTED-TARGET-IP]`) across Google DNS (`8.8.8.8`) and Cloudflare DNS (`1.1.1.1`), matching the IPv4 address resolved by `curl.exe`.
- **TCP/443 & HTTPS Reachability:** `Test-NetConnection` confirmed `TcpTestSucceeded : True` on port 443 for both `[REDACTED-TARGET-IP]` and `8.8.8.8`; `curl.exe -Iv https://[REDACTED-TARGET-DOMAIN]/` returned `HTTP/1.1 200 OK`.
- **TLS / SNI Behavior:** `curl.exe` succeeded when connecting to `https://[REDACTED-TARGET-DOMAIN]/` and failed when connecting directly to `https://[REDACTED-TARGET-IP]/` with `SEC_E_WRONG_PRINCIPAL (0x80090322)`.
- **Certificate Metadata:** Retrieved X.509 certificate metadata showing `Issuer: CN=YR1, O=Let's Encrypt, C=US` (`Subject`, exact `NotBefore`/`NotAfter` timestamps, and `Thumbprint` masked for public privacy).
- **Traceroute:** Responded on hops 1–6 (`1 ms` to `22 ms`), followed by `Request timed out.` for hops 7–30.

## Limitations

- Evidence reflects point-in-time client observations from a single Windows host (`28 Nov 2026`, `14:58:45 GMT` HTTP `Date` header).
- Because target identifiers, certificate subject/validity timestamps/thumbprint, and hop IPs are redacted for public privacy, those masked values cannot be independently verified from the public PNGs alone.
- No origin server identity, internal hosting layout, firewall policy, or security posture is inferred from public DNS records, HTTP headers, or traceroute timeouts.
- The PowerShell `SslStream` snippet used a permissive callback (`({$true})`) solely to retrieve certificate properties and does **not** perform certificate validation.

## Learning Outcomes

- Distinguishing application-layer reachability (`HTTP 200 OK`, `TcpTestSucceeded : True`) from ICMP/traceroute hop suppression (`Request timed out.`).
- Understanding why SNI/hostname matching matters for HTTPS virtual hosting (`curl` succeeding by hostname vs. failing with `SEC_E_WRONG_PRINCIPAL` by raw IP).
- Recognizing the security difference between inspecting certificate metadata with a permissive TLS callback (`({$true})`) versus true trust-chain and hostname validation.
- Applying public-release sanitization (opaque pixel redaction, metadata removal, OCR auditing, and consistent placeholders) without altering underlying diagnostic outcomes.
