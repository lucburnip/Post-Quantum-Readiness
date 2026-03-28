# Post-Quantum Migration Guide

## Principles Before Tactics

Before diving into specific protocol migrations, three engineering principles should govern all PQC work:

### 1. Cryptographic Agility First
Any system that hardcodes a cryptographic algorithm is a liability. Whether it's a TLS cipher suite pinned in nginx config, an RSA key size baked into a certificate template, or an algorithm choice embedded in application code — hardcoded crypto means future migration requires code changes, testing cycles, and redeployment at the worst possible time.

**Mandate for all new systems:** Cryptographic algorithm choices must be configurable at runtime or at deployment time without code changes.

### 2. Inventory Before Migration
You cannot migrate what you cannot find. A complete cryptographic inventory is a prerequisite — not a nice-to-have.

Inventory must cover:
- Network protocols and their algorithm configurations (TLS versions, cipher suites, key types)
- Certificate authorities and certificate lifetimes
- Application-level signing (JWT, SAML, code signing)
- Hardware: HSMs, TPMs, smartcards, payment terminals
- Third-party integrations (APIs, data feeds, SaaS platforms)

Commercial tools: Venafi, Keyfactor, Cryptosense, AppViewX, and open-source tools like `testssl.sh` and the NIST NCCoE discovery toolset.

### 3. Hybrid as a Bridge, Not a Destination
Hybrid cryptography (combining a classical algorithm with a PQC algorithm) is the correct interim strategy. The security guarantee is: *if either algorithm holds, the session is secure*. This means you get PQC protection now while retaining compatibility with systems that cannot yet handle PQC-only.

Hybrid is not permanent. Target architectures should be pure PQC. Hybrid extends the runway.

---

## Migration Phases

### Phase 0: Cryptographic Discovery and Risk Assessment

**Goal:** Know exactly what you have and where the highest risks are.

**Actions:**
- Deploy cryptographic discovery tooling across network and application layers
- Generate a CBOM (Cryptography Bill of Materials) for all systems
- Classify by: data sensitivity, retention period, authentication criticality
- Map to vendor PQC roadmaps for all critical dependencies

**Deliverables:** Cryptographic inventory, risk register, vendor PQC readiness matrix

---

### Phase 1: Low-Risk, High-Impact Wins

**Goal:** Deploy PQC where it's easy and the risk reduction is immediate.

#### TLS 1.3 Hybrid KEM (Immediate)

This is the single highest-leverage action available today. Enable hybrid key exchange on all TLS termination points.

**For nginx (with OpenSSL 3.5+ or BoringSSL):**
```nginx
ssl_ecdh_curve X25519MLKEM768:X25519:P-256;
```

**For Apache httpd:**
```apache
SSLOpenSSLConfCmd Curves X25519MLKEM768:X25519:P-256
```

**For AWS ALB / CloudFront:**
Enable `TLS_AES_256_GCM_SHA384` with the `TLSv1.3` policy and confirm ML-KEM support in AWS documentation — AWS has deployed hybrid PQC on CloudFront.

**Impact:** Any TLS 1.3 client that also supports ML-KEM (Chrome 124+, Firefox 132+, curl 8.6+) will automatically negotiate the hybrid KEM. Clients that don't support it fall back gracefully to X25519.

**Risk:** Near zero. Interoperability is maintained by design.

---

#### SSH Key Exchange Upgrade

```bash
# OpenSSH 9.0+: this is already the default in recent builds
# Explicitly configure in /etc/ssh/sshd_config:
KexAlgorithms mlkem768x25519-sha256,curve25519-sha256,ecdh-sha2-nistp256
```

Verify client support:
```bash
ssh -Q kex | grep mlkem
```

---

#### Code Signing Migration (Priority for regulated environments)

The NSA CNSA 2.0 targets software and firmware signing with hash-based signatures (LMS/XMSS) by 2025. For internal code signing pipelines:

**Options:**
- **LMS (Leighton-Micali Signatures)** — NIST SP 800-208, stateful, ~1 million signatures per key
- **XMSS** — Alternative stateful hash-based scheme
- **SLH-DSA (FIPS 205)** — Stateless, simpler to manage, larger signatures (~8KB) but no key state problem

```python
# Python: Using the oqs library (Open Quantum Safe)
import oqs

with oqs.Signature("SPHINCS+-SHAKE-256s") as signer:
    public_key = signer.generate_keypair()
    signature = signer.sign(b"artifact content")
```

---

### Phase 2: Infrastructure Layer Migration

**Goal:** Migrate core network security infrastructure.

#### Certificate Authority Migration

This is the longest-lead-time item in the entire migration. Start internal CAs first.

**Steps:**
1. Stand up a new ML-DSA root CA (using OpenSSL 3.5+ with OQS provider, or a PQC-capable PKI platform)
2. Issue intermediate CAs from the new root
3. Issue test certificates and validate across your application estate
4. Run dual-chain issuance (ECDSA + ML-DSA) during transition
5. Deprecate ECDSA hierarchy on an announced schedule

**OpenSSL 3.x with OQS provider:**
```bash
# Install OQS provider
pip install oqs
# Or build from source: https://github.com/open-quantum-safe/oqs-provider

# Generate ML-DSA key and self-signed cert
openssl req -x509 -new -newkey mldsa65 \
  -keyout root-pq.key \
  -out root-pq.crt \
  -days 3650 \
  -subj "/CN=PQ Root CA"
```

---

#### HSM Assessment and Procurement

Map all HSMs in your estate against vendor PQC roadmaps:

| Vendor | PQC Status (as of 2026) |
|---|---|
| Thales Luna | PQC firmware available on select models |
| Entrust nShield | PQC SDK available; hardware dependent |
| AWS CloudHSM | ML-KEM and ML-DSA support in AWS KMS |
| Azure Dedicated HSM | Following Microsoft PQC roadmap |
| Utimaco | PQC support on select models |

HSMs that cannot be firmware-updated to support FIPS 203/204/205 must be replaced. Average lead time for enterprise HSM procurement, validation, and deployment: **18–30 months**.

---

#### VPN Infrastructure

**IKEv2 / IPsec:**
- RFC 9242 defines ML-KEM in IKEv2
- Wait for vendor support (Cisco, Palo Alto, Fortinet) — check firmware roadmaps quarterly
- Plan for hardware replacement where existing appliances lack PQC capability

**WireGuard:**
- Use ML-KEM pre-shared key injection as an interim measure while awaiting native PQC support
- See `wireguard-pq` reference implementations

---

### Phase 3: Application and Identity Layer

**Goal:** Migrate application-layer signing, authentication, and identity.

#### JWT / OAuth Signing

ML-DSA JWT signing is not yet standardised in IANA JWA registries, but implementable:

```python
import oqs
import base64, json

def sign_jwt_mldsa(payload: dict, private_key: bytes) -> str:
    header = {"alg": "MLDSA65", "typ": "JWT"}
    
    header_b64 = base64.urlsafe_b64encode(
        json.dumps(header).encode()
    ).rstrip(b"=")
    payload_b64 = base64.urlsafe_b64encode(
        json.dumps(payload).encode()
    ).rstrip(b"=")
    
    signing_input = header_b64 + b"." + payload_b64
    
    with oqs.Signature("ML-DSA-65") as signer:
        signature = signer.sign(signing_input, private_key)
    
    sig_b64 = base64.urlsafe_b64encode(signature).rstrip(b"=")
    return (signing_input + b"." + sig_b64).decode()
```

Monitor: `draft-ietf-jose-pqc` for standardisation of PQC JWA algorithm identifiers.

---

#### DNSSEC

This is one of the hardest problems in the PQC migration landscape. Options:

1. **FALCON / FN-DSA** — ~666 byte signatures; most viable for DNS UDP responses; awaiting DNS algorithm registration
2. **SLH-DSA** — Too large for most DNS deployments
3. **ML-DSA** — 2420 bytes; requires EDNS0 and TCP fallback

Near-term: Monitor IETF DNSOP working group. Plan for DNS TCP fallback infrastructure.

---

### Phase 4: Full Classical Deprecation

**Goal:** Remove all RSA and ECDSA/ECDH from the environment. This is a 5–10 year horizon for most organisations.

**Targets by timeline (indicative):**
- 2025–2026: Code signing, high-sensitivity internal systems
- 2026–2028: Internal PKI, VPN infrastructure, SSH
- 2028–2030: External-facing TLS certificates, inter-bank mTLS
- 2030–2033: Full deprecation of ECDSA/RSA across all systems (aligns with NSA CNSA 2.0 for NSS)

---

## Tools and Resources

### Open Source
- **Open Quantum Safe (liboqs)** — C library implementing PQC algorithms: https://openquantumsafe.org/
- **OQS-OpenSSL provider** — Brings PQC to OpenSSL 3.x: https://github.com/open-quantum-safe/oqs-provider
- **OQS-BoringSSL** — Google's TLS stack with PQC support
- **PQ-WireGuard** — Post-quantum WireGuard prototype
- **testssl.sh** — TLS configuration auditing tool

### NIST Resources
- [NIST NCCoE PQC Migration](https://www.nccoe.nist.gov/crypto-agility-considerations-migrating-post-quantum-cryptographic-standards)
- [NIST IR 8547: Transition to PQC](https://csrc.nist.gov/pubs/ir/8547/ipd)
- [FIPS 203 (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final)
- [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205 (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)

### Industry Guidance
- [NSA CNSA 2.0](https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF)
- [ENISA PQC Recommendations](https://www.enisa.europa.eu/publications/post-quantum-cryptography-current-state-and-quantum-mitigation)
- [NCSC PQC Guidance (UK)](https://www.ncsc.gov.uk/guidance/post-quantum-cryptography)
- [Cloudflare PQ 2025 State of the Internet](https://blog.cloudflare.com/pq-2025/)

---

*See also: [Financial Services Risk](./financial-services-risk.md) | [Protocol Status](../PROTOCOLS.md)*
