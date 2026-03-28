# 🔐 Post-Quantum Protocol Watch

> Tracking the quantum-readiness of common network protocols — and why the clock is already ticking.

---

## The Problem

Modern cryptography is built on mathematical problems that classical computers cannot solve in any reasonable timeframe. Algorithms like **RSA**, **ECDH**, and **ECDSA** — the bedrock of TLS, SSH, IPsec, and nearly every secure protocol in use today — derive their strength from the hardness of integer factorisation and elliptic-curve discrete logarithms.

**Quantum computers change that equation entirely.**

A sufficiently capable quantum computer running **Shor's algorithm** can solve these problems exponentially faster than any classical machine. Once that threshold is crossed, the confidentiality and authenticity guarantees underpinning global digital communications collapse. This is not theoretical speculation — it is a mathematical certainty conditional only on engineering progress.

NIST finalised its first three Post-Quantum Cryptography (PQC) standards in August 2024:

| Standard | Type | Based On |
|----------|------|----------|
| **FIPS 203** (ML-KEM / Kyber) | Key Encapsulation Mechanism | Module lattices |
| **FIPS 204** (ML-DSA / Dilithium) | Digital Signature | Module lattices |
| **FIPS 205** (SLH-DSA / SPHINCS+) | Digital Signature | Hash functions |

A fourth standard, **HQC** (code-based KEM), was selected in March 2025 as a backup to ML-KEM.

---

## The Harvest Now, Decrypt Later Threat

The most urgent and underappreciated risk is not waiting for quantum computers to arrive — **it is that adversaries are already acting.**

Nation-state actors and well-resourced threat groups are intercepting and archiving encrypted traffic *today*, with the explicit intent of decrypting it once quantum capability matures. Any data that must remain confidential beyond a 5–10 year horizon — contracts, M&A communications, patient records, classified intelligence, long-dated financial instruments — is already potentially compromised in transit.

> **If your data is sensitive for more than a decade, your window to act has already partially closed.**

---

## Why Financial Services Must Lead

Regulated industries face compounded exposure. Financial services institutions carry obligations that sit at the intersection of every quantum risk vector:

### 🏦 Data Longevity
Trade records, client agreements, audit trails, and regulatory filings must be retained for decades. Much of this data traverses networks protected only by classical cryptography. Harvest-now-decrypt-later attacks mean this data is already at risk.

### ⚡ Real-Time Settlement Infrastructure
High-frequency trading, SWIFT messaging, and real-time gross settlement (RTGS) systems depend on authenticated, low-latency communication. A failure of authentication integrity — not just confidentiality — could allow fraudulent instructions to be injected or legitimate ones repudiated. Post-quantum signatures are not optional in this threat model.

### 🔑 PKI and Certificate Chains
Financial institutions operate extensive PKI hierarchies for client authentication, code signing, and inter-bank communication. RSA and ECDSA certificates are ubiquitous. Migrating certificate authorities, HSMs, and trust chains is one of the longest lead-time challenges in the entire transition.

### 📋 Regulatory and Compliance Pressure
Regulators are beginning to act:
- The **NSA CNSA 2.0** suite mandates quantum-safe key establishment for National Security Systems by 2033 and software signing by 2025.
- The **US OMB M-23-02** memo requires federal agencies to inventory cryptographic systems and begin migration planning.
- **DORA** (EU Digital Operational Resilience Act) and **Basel III** operational risk frameworks implicitly require institutions to manage cryptographic obsolescence risk.
- The **PRA and FCA** in the UK have signalled operational resilience expectations that extend to cryptographic infrastructure.

Institutions that wait for explicit mandates will find themselves in a compliance scramble — simultaneously managing regulatory deadlines, legacy system upgrades, and vendor dependencies — while their peers who started early hold a structural advantage.

### 🔗 Third-Party and Supply Chain Exposure
Banks and asset managers are only as secure as their weakest integration. Payment processors, data vendors, custodians, and SaaS platforms all expose institutions to cryptographic risk. PQ readiness assessments must extend across the entire third-party ecosystem.

---

## The Engineering Imperative

This is not a problem that can be solved with a policy memo or a checkbox audit. It requires **sustained, deliberate systems modernisation** across multiple disciplines:

### Cryptographic Agility
Systems must be designed — or redesigned — to swap cryptographic primitives without full rewrites. Hardcoded algorithm choices are a liability. Every new system built today should be engineered with algorithm agility as a first-class requirement.

### Inventory and Discovery
Most organisations lack a complete picture of where classical public-key cryptography is embedded. This includes: network protocols, TLS certificates, code-signing pipelines, HSMs, VPN concentrators, authentication tokens, mobile SDKs, embedded firmware, and third-party APIs. Discovery must precede migration.

### Hybrid Deployment as a Bridge
During the transition period, **hybrid cryptography** — combining a classical algorithm with a PQC algorithm — provides a practical path. If either algorithm holds, the session is secure. NIST permits hybrid key exchange using ML-KEM + X25519. Major cloud providers (AWS, Cloudflare, Google) have already deployed hybrid TLS at scale.

Hybrid is a bridge, not a destination. The goal is full PQC deployment.

### Hardware and HSM Upgrades
Many Hardware Security Modules do not support PQC algorithms and cannot be firmware-updated to do so. Procurement cycles for HSMs run 18–36 months. Institutions need to be planning replacements now.

### Skills and Tooling
PQC introduces new operational complexity: larger key sizes, larger signatures, different failure modes, and new implementation pitfalls. Engineering teams need training, and tooling pipelines need updating — from CI/CD signing infrastructure to certificate management platforms.

---

## This Repository

This repo tracks the **post-quantum readiness status of common network protocols**, including:

- Current vulnerability status
- Which classical algorithms create exposure
- What PQC-ready alternatives or hybrid approaches exist
- Standards references and migration guidance

→ **[View the Protocol Status Table](./PROTOCOLS.md)**

→ **[Financial Services Risk Deep Dive](./docs/financial-services-risk.md)**

→ **[Migration Guidance](./docs/migration-guide.md)**

---

## Contributing

See [CONTRIBUTING.md](./.github/CONTRIBUTING.md). Protocol status, standards references, and vendor implementation notes are all welcome contributions.

---

## References

- [NIST PQC Project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [NIST FIPS 203 (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final)
- [NIST FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205 (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)
- [NSA CNSA 2.0](https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF)
- [Cloudflare: State of the Post-Quantum Internet 2025](https://blog.cloudflare.com/pq-2025/)
- [NIST NCCoE Migration to PQC](https://www.nccoe.nist.gov/crypto-agility-considerations-migrating-post-quantum-cryptographic-standards)
- [Open Quantum Safe Project](https://openquantumsafe.org/)
- [AWS Post-Quantum Cryptography](https://aws.amazon.com/security/post-quantum-cryptography/)

---

*Last updated: March 2026. Protocol status reflects current standardisation and deployment landscape.*
