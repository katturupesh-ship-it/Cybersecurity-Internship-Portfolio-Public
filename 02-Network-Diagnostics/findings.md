# Technical Findings — Network Diagnostics (Sanitized Public Edition)

This document separates **directly observed outputs** (from the sanitized screenshots in [evidence-redacted/](./evidence-redacted/)) from **technical interpretations and limitations**.

> [!NOTE]
> **Public Sanitization Notice:** All private host/network addresses, ISP traceroute hops, target domain/IP/PTR/nameserver values, certificate subject/validity timestamps/thumbprint fields, and DNS verification tokens are masked with opaque redactions in the screenshots and represented below using consistent placeholders (`[REDACTED-LOCAL-IP]`, `[REDACTED-TARGET-IP]`, `[REDACTED-TARGET-DOMAIN]`). Because redacted values are masked, they are not presented as independently verifiable from the public artifacts.

---

## 1. DNS Resolution Consistency

### Observed Facts
- Querying Google Public DNS (`8.8.8.8`) via `nslookup [REDACTED-TARGET-DOMAIN] 8.8.8.8` and Cloudflare DNS (`1.1.1.1`) via `nslookup [REDACTED-TARGET-DOMAIN] 1.1.1.1` returned non-authoritative IPv4 answers (`[REDACTED-TARGET-IP]`) (`02-dns-txt-and-resolver-consistency.png`).
- Verbose `curl.exe -Iv https://[REDACTED-TARGET-DOMAIN]/` resolved `[REDACTED-TARGET-DOMAIN]:443` to IPv4 `[REDACTED-TARGET-IP]` and reported `IPv6: (none)` (`05-https-curl-verbose-headers.png`, `06-https-ip-vs-hostname-curl.png`).
- `Test-NetConnection [REDACTED-TARGET-IP] -Port 443 -InformationLevel Detailed` returned `NameResolutionResults` containing `[REDACTED-TARGET-IP]` and a reverse PTR hostname `[REDACTED-TARGET-PTR]` (`07-tcp-443-test-netconnection.png`).

### Interpretation & Limitations
- In the pre-redaction session, `8.8.8.8`, `1.1.1.1`, and the client's local resolver path returned matching IPv4 answers, suggesting consistent DNS A-record propagation without an observed local DNS override.
- No AAAA (IPv6) address was observed for `[REDACTED-TARGET-DOMAIN]` in `curl.exe`.
- Public DNS `A` and reverse `PTR` records do not identify the website's underlying origin server or full infrastructure topology.

---

## 2. HTTPS & TCP Port 443 Connectivity

### Observed Facts
- `Test-NetConnection [REDACTED-TARGET-IP] -Port 443 -InformationLevel Detailed` returned `TcpTestSucceeded : True` over `InterfaceAlias : Wi-Fi` (`[REDACTED-LOCAL-IP]`, next hop `[REDACTED-GATEWAY]`) (`07-tcp-443-test-netconnection.png`).
- `Test-NetConnection 8.8.8.8 -Port 443` returned `TcpTestSucceeded : True` (`07-tcp-443-test-netconnection.png`).
- `curl.exe -Iv https://[REDACTED-TARGET-DOMAIN]/` completed TCP and TLS setup on port 443, negotiated `http/1.1` via ALPN (`ALPN: curl offers http/1.1`, `ALPN: server accepted http/1.1`), sent `HEAD / HTTP/1.1`, and received `HTTP/1.1 200 OK` (`05-https-curl-verbose-headers.png`, `06-https-ip-vs-hostname-curl.png`).

### Interpretation
- Baseline outbound internet TCP/443 connectivity (`8.8.8.8:443`) and target TCP/443 + HTTPS service availability (`[REDACTED-TARGET-DOMAIN]:443`) were both operational at the time of capture.
- Although the `alt-svc` response header advertised HTTP/3 (`h3=":443"`), `curl.exe` used HTTP/1.1 over TCP/443 for this `HEAD` request.

---

## 3. TLS Hostname-Validation Observation vs. Certificate Metadata Inspection

### Observed Facts
1. **Client Validation Behavior (`curl.exe` / Windows Schannel):**
   - `curl.exe -I https://[REDACTED-TARGET-IP]/` failed with:
     `curl: (60) schannel: SNI or certificate check failed: SEC_E_WRONG_PRINCIPAL (0x80090322) - The target principal name is incorrect.` (`06-https-ip-vs-hostname-curl.png`).
   - `curl.exe -Iv https://[REDACTED-TARGET-DOMAIN]/` completed without TLS validation errors and returned `HTTP/1.1 200 OK` (`05-https-curl-verbose-headers.png`, `06-https-ip-vs-hostname-curl.png`).
2. **PowerShell `.NET` Certificate Metadata Retrieval:**
   - The PowerShell snippet opened a `TcpClient` to `[REDACTED-TARGET-DOMAIN]:443`, wrapped it in `[Net.Security.SslStream]::new($tcp.GetStream(),$false,({$true}))`, called `$ssl.AuthenticateAsClient("[REDACTED-TARGET-DOMAIN]")`, and printed `$cert` fields (`03-https-headers-and-tls-inspection.png`):
     - `Subject    : [REDACTED-CERT-SUBJECT]`
     - `Issuer     : CN=YR1, O=Let's Encrypt, C=US`
     - `NotBefore  : [REDACTED-CERT-NOTBEFORE]`
     - `NotAfter   : [REDACTED-CERT-NOTAFTER]`
     - `Thumbprint : [REDACTED-CERT-THUMBPRINT]`

### Interpretation & Important Distinction
- **The permissive PowerShell `SslStream` callback (`({$true})`) is NOT certificate validation:** Passing `({$true})` as the `RemoteCertificateValidationCallback` unconditionally accepts any certificate without verifying trust chain, expiry, revocation, or hostname match. It was used solely to retrieve the remote X.509 certificate object (`$ssl.RemoteCertificate`) for metadata inspection.
- **Actual hostname/certificate validation** was observed in `curl.exe` (via Windows Schannel): connecting by hostname (`https://[REDACTED-TARGET-DOMAIN]/`) succeeded, whereas connecting directly to the raw IPv4 (`https://[REDACTED-TARGET-IP]/`) failed with `SEC_E_WRONG_PRINCIPAL` because the raw IP does not match the certificate's hostname/SAN bindings (and no domain SNI was sent).

---

## 4. HTTP Response Headers

### Observed Facts
From `curl.exe -Iv https://[REDACTED-TARGET-DOMAIN]/` (`03-https-headers-and-tls-inspection.png`, `05-https-curl-verbose-headers.png`, `06-https-ip-vs-hostname-curl.png`):

- `HTTP/1.1 200 OK`
- `Connection: Keep-Alive`
- `Keep-Alive: timeout=5, max=100`
- `Content-Type: text/html; charset=UTF-8`
- `Link: <https://[REDACTED-TARGET-DOMAIN]/wp-json/>; rel="https://api.w.org/"`
- `Link: <https://[REDACTED-TARGET-DOMAIN]/wp-json/wp/v2/pages/9>; rel="alternate"; title="JSON"; type="application/json"`
- `Link: <https://[REDACTED-TARGET-DOMAIN]/>; rel=shortlink`
- `Etag: "3946-1795501857;;;"`
- `X-LiteSpeed-Cache: hit`
- `Date: Sat, 28 Nov 2026 14:58:45 GMT`
- `Server: LiteSpeed`
- `alt-svc: h3=":443"; ma=2592000, h3-29=":443"; ma=2592000`

### Interpretation
- The response headers indicate a LiteSpeed web server (`Server: LiteSpeed`, `X-LiteSpeed-Cache: hit`) advertising HTTP/3 (`alt-svc: h3=":443"`) alongside WordPress REST API `Link` headers (`/wp-json/`).
- These are passive observations from a single `HEAD /` request; no vulnerability testing or origin server identification was performed or implied.

---

## 5. Nameserver (`NS`), Mail (`MX`), and Text (`TXT`) Record Observations

### Observed Facts
From `nslookup -type=NS`, `-type=MX`, and `-type=TXT` against `[REDACTED-TARGET-DOMAIN]` (`04-dns-ns-mx-txt-queries.png`, `02-dns-txt-and-resolver-consistency.png`):

- **Authoritative Nameservers (`NS`):** Four nameserver records and corresponding glue IPv4 addresses were returned (`[REDACTED-NS-1]` through `[REDACTED-NS-4]`, `[REDACTED-NS-IP]`).
- **Mail Exchangers (`MX`):**
  - `MX preference = 0, mail exchanger = smtp.google.com`
  - `MX preference = 1, mail exchanger = smtp.google.com`
- **Text Records (`TXT`):**
  - SPF policy: `"v=spf1 [REDACTED-TARGET-SPF-HOSTS] include:spf.protection.outlook.com +a +mx ~all"`
  - Domain verification TXT entries (`MS=[REDACTED]` and `google-site-verification=[REDACTED-VERIFICATION-TOKEN]`).

### Interpretation & Limitations
- The domain delegates DNS to four redundant nameservers and routes inbound mail (`MX`) through `smtp.google.com`, while the SPF `TXT` record authorizes specific sender hosts alongside Microsoft 365 (`spf.protection.outlook.com`), `+a`, and `+mx` with a softfail (`~all`) policy.
- Exact hosting infrastructure and internal mail architecture cannot be determined from these public DNS records.

---

## 6. Traceroute Observations & Limitations

### Observed Facts
- `tracert` toward `[REDACTED-TARGET-IP]` (max 30 hops) showed responses for hops 1–6 with round-trip times ranging from `1 ms` (hop 1) to `19–22 ms` (hops 5–6); all hop 1–6 IP addresses (local gateway, internal/CGNAT hop, private transit, and ISP hops) are redacted (`01-traceroute-to-target.png`).
- Hops 7 through 30 all displayed `* * * Request timed out.` (`01-traceroute-to-target.png`).

### Interpretation & Limitations
- **Traceroute timeouts do NOT prove a network outage, routing failure, or firewall block.**
- Windows `tracert` sends ICMP Echo probes with incrementing TTLs and relies on ICMP Time Exceeded / Echo Reply packets. Transit routers and hosting edge devices routinely rate-limit, deprioritize, or suppress ICMP responses while forwarding TCP traffic normally.
- Normal application reachability is independently demonstrated by `Test-NetConnection` (`TcpTestSucceeded : True` on port 443) and `curl.exe` (`HTTP/1.1 200 OK`) against `[REDACTED-TARGET-IP]`.
