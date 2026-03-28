# Network Protocol Post-Quantum Status

> **Legend**
> - 🔴 **Vulnerable** — Uses classical public-key cryptography with no PQC path deployed
> - 🟡 **Transitioning** — PQC hybrid or pure-PQC options available but not yet universally deployed
> - 🟢 **PQ-Safe** — Symmetric-only or hash-based; not threatened by quantum computers
> - ⚪ **N/A** — Does not rely on public-key cryptography

*Last reviewed: March 2026*

---

## Transport & Session Layer

### TLS 1.3
**Status: 🟡 Transitioning**

TLS 1.3 is the best-positioned protocol for PQC migration. Its handshake cleanly separates key exchange from authentication, making algorithm substitution tractable.

**Classical algorithms creating exposure:**
- Key exchange: ECDH (P-256, P-384, X25519) — vulnerable to Shor's algorithm
- Authentication: ECDSA, RSA signatures — vulnerable to Shor's algorithm

**Why TLS 1.3 is well-positioned for PQ deployment:**
- **Ephemeral key exchange by design** — Forward secrecy is mandatory; there are no static RSA key exchange modes (unlike TLS 1.2). This means migrating the KEM addresses the confidentiality threat cleanly.
- **Named group negotiation** — The `supported_groups` extension allows servers and clients to advertise PQC KEMs (e.g. `X25519MLKEM768`) alongside classical curves. Hybrid key exchange is supported in the same handshake.
- **Modular cipher suite design** — Authentication (certificates) and key exchange are separated. Certificates can remain RSA/ECDSA while the key exchange migrates to ML-KEM, or vice versa, enabling phased rollout.
- **HKDF-based key derivation** — The key schedule uses HKDF, which is hash-based and PQ-safe. Plugging in a PQC KEM shared secret requires no changes to the key derivation logic.
- **Active IETF standardisation** — RFC 9001 (QUIC-TLS), and active drafts `draft-ietf-tls-hybrid-design` and `draft-ietf-tls-mlkem` define exactly how ML-KEM integrates.

**Current deployment reality:**
- Cloudflare, Google, and AWS have deployed hybrid `X25519+ML-KEM-768` in production TLS 1.3.
- Chrome (v124+) and Firefox support post-quantum key exchange.
- Certificate authentication remains classical ECDSA/RSA — PQC certificates (ML-DSA) are standardised but not yet in widespread CA issuance.

**Migration path:**
1. Enable hybrid KEM (`X25519MLKEM768`) on TLS termination points — zero client-side breakage risk
2. Update certificate pipelines to support ML-DSA once CA ecosystem matures
3. Deprecate RSA/ECDSA certificates on internal PKI first; external-facing last

**Standards:** RFC 8446, FIPS 203, `draft-ietf-tls-hybrid-design`, `draft-ietf-tls-mlkem`

---

### TLS 1.2
**Status: 🔴 Vulnerable**

TLS 1.2 supports static RSA key exchange (no forward secrecy when used), and even ECDHE configurations rely on classical algorithms. It lacks the clean extensibility of TLS 1.3.

**Classical algorithms creating exposure:**
- RSA key exchange (static — catastrophic for harvest-now-decrypt-later)
- ECDHE key exchange (forward secret but classically vulnerable)
- RSA/ECDSA certificate authentication

**Additional concerns:** Many TLS 1.2 deployments use RC4, 3DES, or AES-CBC — introducing classical vulnerabilities on top of quantum ones.

**Migration path:** Migrate to TLS 1.3. Do not attempt to add PQC to TLS 1.2.

---

### QUIC (HTTP/3)
**Status: 🟡 Transitioning**

QUIC uses TLS 1.3 for its handshake (RFC 9001), inheriting both its PQC potential and its current classical exposure. AWS s2n-quic and Cloudflare's QUIC stack support ML-KEM hybrid key exchange.

**Additional QUIC-specific considerations:**
- QUIC's 0-RTT resumption uses pre-shared keys — these are PQ-safe if derived from a prior PQ-hybrid handshake
- Connection migration and path validation use per-path secrets derived from the TLS handshake — PQC migration of the handshake covers these transitively

**Standards:** RFC 9000, RFC 9001, FIPS 203

---

### DTLS 1.3
**Status: 🟡 Transitioning**

DTLS (Datagram TLS) mirrors TLS 1.3 in its cryptographic structure. RFC 9147 defines DTLS 1.3. PQC integration follows the same path as TLS 1.3 but with additional complexity due to datagram fragmentation — PQC public keys and ciphertexts are substantially larger than classical equivalents, which can exceed typical UDP MTUs.

**Use cases at risk:** IoT device communication, media protocols (WebRTC), VoIP signalling

---

## Secure Shell

### SSH (OpenSSH)
**Status: 🟡 Transitioning**

**Classical algorithms creating exposure:**
- Key exchange: ECDH, DH group exchange — vulnerable to Shor's algorithm
- Host authentication: RSA, ECDSA, Ed25519 — RSA/ECDSA vulnerable; Ed25519 partially hardened (see below)
- User authentication: RSA/ECDSA public keys — vulnerable

**PQ-safe elements:**
- Symmetric encryption (AES-256-GCM, ChaCha20-Poly1305) — PQ-safe at current key lengths
- MAC algorithms (HMAC-SHA2) — PQ-safe

**Current status:**
- OpenSSH 9.0 (2022) added `mlkem768x25519-sha256` as a hybrid KEM for key exchange — this is now the default in recent builds
- Host key and user key authentication remains classical; ML-DSA SSH host keys are under IETF drafting (`draft-kampanakis-ssh-pq-hostkey`)
- NIST SP 800-208 recommends LMS/XMSS for high-assurance environments

**Note on Ed25519:** Ed25519 is based on elliptic curves and is vulnerable to Shor's algorithm for authentication. It is *not* post-quantum safe despite its modern reputation.

**Migration path:**
1. Upgrade to OpenSSH 9.0+ and enable `mlkem768x25519-sha256`
2. Audit and rotate RSA host keys — migrate to hybrid PQC host keys as tooling matures
3. Move to certificate-based authentication with PQC CA as a medium-term goal

---

## VPN and Network Layer Security

### IPsec / IKEv2
**Status: 🔴 Vulnerable (migration underway)**

IPsec relies on IKEv2 for key establishment, which uses Diffie-Hellman and ECDH — both vulnerable to Shor's algorithm.

**Classical algorithms creating exposure:**
- IKEv2 key exchange: DH, ECDH
- Authentication: RSA, ECDSA certificates or pre-shared keys

**Current status:**
- RFC 9242 and RFC 9370 define how ML-KEM integrates into IKEv2
- StrongSwan has experimental ML-KEM support
- Most enterprise VPN concentrators (Cisco, Palo Alto, Fortinet) do not yet support PQC in IKEv2 in production firmware — hardware upgrade cycles are a blocker

**Migration path:** Follow vendor firmware roadmaps; plan for hardware replacement cycles of 2–4 years

---

### WireGuard
**Status: 🔴 Vulnerable**

WireGuard's Noise protocol framework uses Curve25519 for key agreement — classically strong but quantum-vulnerable. Its clean, minimal design makes protocol-level PQC extension feasible but requires changes to the core handshake.

**Current status:**
- The `wireguard-go` experimental branch and post-quantum WireGuard (PQ-WireGuard) prototypes exist
- No standardised PQC WireGuard extension yet
- Some implementations use an outer PQC layer (ML-KEM pre-shared key injection) as an interim measure

---

### OpenVPN
**Status: 🔴 Vulnerable**

OpenVPN uses TLS for its control channel. Migrating to TLS 1.3 with PQC KEMs provides a path. The data channel uses symmetric crypto (AES-256-GCM) which is PQ-safe.

---

## Email Security

### S/MIME
**Status: 🔴 Vulnerable**

S/MIME uses RSA or ECDSA for digital signatures and RSA or ECDH for key encapsulation. Both are vulnerable to Shor's algorithm.

**Additional concern:** Email is a prime target for harvest-now-decrypt-later because messages are often stored for years.

**Migration path:** IETF drafts exist for ML-KEM and ML-DSA in S/MIME (see `draft-ietf-lamps-pq-smime`). Certificate authority ecosystem must mature before broad deployment.

---

### PGP / OpenPGP
**Status: 🔴 Vulnerable**

OpenPGP (RFC 4880) relies on RSA, ECDH, and ECDSA. A PQC extension draft exists (`draft-ietf-openpgp-pqc`) defining ML-KEM + ML-DSA for OpenPGP.

**Additional concern:** PGP long-lived key pairs mean compromise of a single key retroactively decrypts all traffic encrypted to that key.

---

## Web and Application Layer

### HTTPS / HTTP/2 over TLS
**Status: 🟡 Transitioning**

Inherits TLS 1.3 status. The application-layer protocol is not the concern; the TLS handshake beneath it is.

---

### DNSSEC
**Status: 🔴 Vulnerable**

DNSSEC authenticates DNS responses using RSA or ECDSA signatures. Quantum-capable adversaries could forge DNS records, enabling large-scale MITM attacks against the entire DNS hierarchy.

**Current status:** PQC DNSSEC algorithms are under development. The large signature sizes of ML-DSA (2420 bytes) are a significant challenge for DNS UDP responses. SLH-DSA is worse. Research into compact PQC signatures (FALCON / FN-DSA at ~666 bytes) is ongoing.

**Migration path:** Monitor IETF DNSOP working group; FALCON-based DNSSEC is the most feasible near-term path.

---

### OAuth 2.0 / OIDC
**Status: 🔴 Vulnerable (indirectly)**

OAuth and OIDC are application protocols but rely on TLS for transport security and RSA/ECDSA for JWT signing. Both vectors require migration. JWT signing algorithms must move to ML-DSA.

---

## Routing and Infrastructure

### BGP (with TLS/TCP-AO)
**Status: 🔴 Vulnerable**

BGP sessions use TCP. When secured with TLS (RFC 7454) or TCP-AO, they inherit the classical TLS vulnerability. BGP route origin authentication via RPKI uses X.509 certificates (RSA/ECDSA) — classically vulnerable.

**Concern:** Forged BGP announcements enabled by broken authentication could redirect internet traffic at national scale.

---

### RADIUS / Diameter
**Status: 🔴 Vulnerable**

RADIUS uses MD5 for authentication — already classically weak. When wrapped in TLS (RadSec, RFC 6614), it inherits TLS vulnerability. Diameter over TLS/DTLS is similarly exposed.

---

## Time and Synchronisation

### NTP / NTPsec
**Status: 🔴 Vulnerable (when authenticated)**

Unauthenticated NTP has no cryptographic exposure but no integrity. NTPsec with NTS (Network Time Security, RFC 8915) uses TLS 1.3 for key exchange — inheriting its PQC migration path. Authenticated NTP is critical: time manipulation attacks can break certificate validity windows and replay protections.

---

## Symmetric and Hash-Based Protocols (PQ-Safe)

### AES (all modes)
**Status: 🟢 PQ-Safe**

Symmetric encryption is threatened by **Grover's algorithm**, which provides a quadratic speedup for key search. AES-128 effective security drops from 128 bits to ~64 bits — inadequate. **AES-256 provides ~128-bit post-quantum security** and is recommended. AES-GCM and AES-CCM are PQ-safe at 256-bit key lengths.

---

### SHA-2 / SHA-3
**Status: 🟢 PQ-Safe**

Hash functions are threatened by Grover's algorithm (collision resistance) and BHT algorithm (birthday attacks). SHA-256 provides ~128-bit post-quantum collision resistance. SHA-384 and SHA-512 provide comfortable margins. SHA-3 family (SHAKE128, SHAKE256) is PQ-safe.

---

### HMAC
**Status: 🟢 PQ-Safe**

HMAC security reduces to hash function security. HMAC-SHA256 and above are PQ-safe.

---

### Kerberos (with AES)
**Status: ⚪ Partially Safe / 🔴 Vulnerable at PKI layer**

Kerberos symmetric ticket encryption (AES-256) is PQ-safe. However, PKINIT (public-key Kerberos) uses RSA/ECDH for initial authentication — this is quantum-vulnerable. Microsoft Active Directory environments relying on PKINIT (smartcard login, certificate-based auth) are exposed.

---

## Summary Table

| Protocol | PQ Status | Primary Vulnerability | PQC Path Available |
|---|---|---|---|
| TLS 1.3 | 🟡 Transitioning | ECDH key exchange, ECDSA certs | ✅ ML-KEM hybrid, drafts for ML-DSA certs |
| TLS 1.2 | 🔴 Vulnerable | RSA/ECDH key exchange, RSA/ECDSA auth | ⚠️ Migrate to TLS 1.3 |
| QUIC / HTTP3 | 🟡 Transitioning | Inherits TLS 1.3 | ✅ Same as TLS 1.3 |
| DTLS 1.3 | 🟡 Transitioning | ECDH key exchange | ✅ Follows TLS 1.3 path |
| SSH (OpenSSH 9+) | 🟡 Transitioning | ECDH KEX, ECDSA host keys | ✅ ML-KEM KEX deployed |
| IPsec / IKEv2 | 🔴 Vulnerable | DH/ECDH key exchange, RSA/ECDSA auth | 🔧 RFC 9242/9370 defined, limited HW support |
| WireGuard | 🔴 Vulnerable | Curve25519 key agreement | 🔧 Prototypes only |
| OpenVPN | 🔴 Vulnerable | TLS control channel | ✅ Via TLS 1.3 upgrade |
| S/MIME | 🔴 Vulnerable | RSA/ECDSA sign, RSA/ECDH encrypt | 🔧 IETF drafts in progress |
| OpenPGP / PGP | 🔴 Vulnerable | RSA/ECDH/ECDSA | 🔧 IETF draft in progress |
| HTTPS / HTTP/2 | 🟡 Transitioning | Inherits TLS | ✅ Via TLS 1.3 |
| DNSSEC | 🔴 Vulnerable | RSA/ECDSA zone signing | 🔧 Signature size challenge, FALCON feasible |
| BGP + RPKI | 🔴 Vulnerable | RSA/ECDSA certificates | 🔧 Long migration horizon |
| RADIUS / Diameter | 🔴 Vulnerable | MD5 auth, TLS | ⚠️ MD5 classically broken; TLS path available |
| NTS (authenticated NTP) | 🟡 Transitioning | Inherits TLS 1.3 | ✅ Via TLS 1.3 |
| AES-256 | 🟢 PQ-Safe | None at 256-bit | ✅ Already safe |
| SHA-2 / SHA-3 | 🟢 PQ-Safe | Marginal Grover impact at 256+ bits | ✅ Already safe |
| HMAC-SHA256+ | 🟢 PQ-Safe | None | ✅ Already safe |
| Kerberos (PKINIT) | 🔴 Vulnerable | RSA/ECDH in PKINIT | 🔧 Requires AD/IdP migration |
| OAuth 2.0 / OIDC | 🔴 Vulnerable | RSA/ECDSA JWT signing, TLS transport | 🔧 ML-DSA JWTs under development |

---

## Key Algorithms Reference

| Classical Algorithm | Quantum Attack | PQC Replacement |
|---|---|---|
| RSA-2048/4096 | Shor's algorithm | ML-KEM (key exchange), ML-DSA (signing) |
| ECDH (P-256, P-384, X25519) | Shor's algorithm | ML-KEM (FIPS 203) |
| ECDSA (P-256, P-384) | Shor's algorithm | ML-DSA (FIPS 204) or SLH-DSA (FIPS 205) |
| Ed25519 | Shor's algorithm | ML-DSA (FIPS 204) |
| DH (finite field) | Shor's algorithm | ML-KEM (FIPS 203) |
| AES-128 | Grover's algorithm (halves security) | AES-256 |
| AES-256 | Grover's algorithm (128-bit residual security) | ✅ Safe |
| SHA-256 | Grover / BHT (manageable impact) | ✅ Safe at current usage |

---

*Contributions welcome. See [CONTRIBUTING.md](./.github/CONTRIBUTING.md).*
