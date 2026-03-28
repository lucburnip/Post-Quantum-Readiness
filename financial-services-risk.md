# Financial Services: Post-Quantum Risk Deep Dive

## Executive Summary

Financial services institutions face a uniquely compounded quantum risk profile. Unlike many industries where quantum threats are primarily about future confidentiality, financial services face risks across **confidentiality, integrity, and authenticity** — and many of these risks are already materialising through harvest-now-decrypt-later attacks.

The sector's combination of long data retention requirements, real-time transaction authentication, complex third-party ecosystems, and heavy regulatory scrutiny makes it among the highest-priority industries for post-quantum migration.

---

## Risk Taxonomy

### 1. Transaction Integrity and Authentication

**Current exposure:** Payment instructions, settlement messages, and trade confirmations are authenticated using digital signatures (RSA/ECDSA). A quantum-capable adversary who breaks ECDSA can forge arbitrary payment instructions or repudiate legitimate ones.

**Affected systems:**
- SWIFT messaging (SWIFT uses TLS and PKI for message transport and authentication)
- FIX protocol over TLS (electronic trading)
- ISO 20022 messages
- RTGS systems (TARGET2, CHAPS, Fedwire)
- Card payment authorisation networks

**Why this is different from ordinary TLS risk:** Breaking transport confidentiality is damaging. Breaking *authentication* is catastrophic. It enables fraudulent transfers that appear legitimate to all participants, with no reliable forensic trail.

---

### 2. Long-Lived Data Confidentiality

**Current exposure:** Financial data subject to 7–25 year regulatory retention periods is transmitted and stored under classical cryptographic protection. This data is an ideal target for harvest-now-decrypt-later.

**Affected data types:**
- Trade records and confirmations
- Client due diligence (KYC/AML) files
- Merger and acquisition communications
- Credit and risk models (commercially valuable)
- Regulatory correspondence and filings
- Custody and beneficial ownership records

**Regulatory context:** MiFID II (7 years), EMIR (10 years), Dodd-Frank (varies, up to indefinite), FCA SYSC (up to 7 years) all mandate retention of records that, if decrypted, could expose market-sensitive information, client identity, and institution strategy.

---

### 3. PKI and Trust Infrastructure

**Current exposure:** Financial institutions operate extensive internal PKI hierarchies. Root CAs, intermediate CAs, and end-entity certificates all rely on RSA or ECDSA. Hardware Security Modules (HSMs) that protect private keys often cannot be updated to support PQC algorithms.

**Scope of impact:**
- Internal certificate authorities (user auth, code signing, device identity)
- External-facing TLS certificates (customer banking, API gateways)
- Inter-bank mutual TLS (mTLS) authentication
- Payment terminal certificates (EMV, PCI DSS scope)
- Trading venue connectivity certificates

**The HSM problem:** HSMs have 5–10 year lifespans. Many deployed HSMs cannot support ML-KEM or ML-DSA. Procurement planning for replacement hardware should begin immediately given typical enterprise procurement and validation timelines.

---

### 4. Digital Asset and Blockchain Infrastructure

**Current exposure:** Cryptocurrencies and tokenised assets use ECDSA (Bitcoin, Ethereum) or EdDSA (Solana, Cardano) for transaction signing. These are directly vulnerable to Shor's algorithm.

**Specific risks:**
- **Exposed public keys** — In Bitcoin and Ethereum, reused addresses expose the public key, allowing a quantum attacker to derive the private key and steal funds
- **Smart contract authentication** — Smart contracts that use ECDSA-based access control are vulnerable
- **Custodial wallet infrastructure** — Cold and hot wallets protected by classical signatures

**Regulatory/compliance note:** Institutions with digital asset custody mandates under MiCA (EU), FCA guidance, or NYDFS regulations need to account for PQC in their operational resilience assessments.

---

### 5. Supply Chain and Third-Party Risk

**Current exposure:** Financial institutions depend on hundreds of third-party vendors, each with their own cryptographic posture.

**High-risk integration categories:**
- **Core banking vendors** (Temenos, Finastra, FIS, Fiserv) — Migration dependent on vendor roadmaps
- **Market data providers** — Data feeds authenticated over classical TLS
- **Clearing houses and CCPs** (LCH, DTCC, Eurex) — Critical infrastructure with complex upgrade cycles
- **Cloud providers** — AWS, Azure, GCP are ahead of most institutions; ensure PQC is enabled in configurations
- **Payment processors** — Visa, Mastercard PQC roadmaps are in progress
- **Regulatory reporting platforms** — EMIR, MiFID, CFTC reporting infrastructure

**Due diligence gap:** Most vendor due diligence questionnaires do not include PQC readiness. This should be added immediately.

---

## Regulatory Landscape

### United States

| Regulation / Body | Requirement | Timeline |
|---|---|---|
| NSA CNSA 2.0 | PQC for National Security Systems | Key establishment by 2033; code signing by 2025 |
| OMB M-23-02 | Federal agency PQC inventory and migration planning | Ongoing |
| CISA PQC guidance | Critical infrastructure PQC readiness | Guidance published; mandates anticipated |
| SEC cyber rules | Material cybersecurity risk disclosure | Quantum risk likely material for large institutions |

### European Union

| Regulation / Body | Requirement | Timeline |
|---|---|---|
| DORA (Digital Operational Resilience Act) | ICT risk management including cryptographic resilience | Enforcement from January 2025 |
| ENISA PQC guidance | Recommendations for EU critical infrastructure | Published 2021, updated guidance expected |
| ECB TIBER-EU | Threat-led penetration testing includes crypto resilience | Ongoing |

### United Kingdom

| Regulation / Body | Requirement | Timeline |
|---|---|---|
| NCSC PQC guidance | Migration guidance for UK organisations | Published; critical sector guidance in development |
| PRA / FCA operational resilience | Important business service resilience requires cryptographic inventory | Already in force |
| Bank of England CBDC infrastructure | Digital pound infrastructure to be designed PQC-native | Design phase ongoing |

---

## Risk Prioritisation Matrix

| Asset / System | Confidentiality Risk | Integrity Risk | Timeline Urgency | Priority |
|---|---|---|---|---|
| SWIFT / payment messaging | Medium | **Critical** | Immediate | 🔴 P0 |
| Client data in transit (long-retention) | **Critical** | Low | Immediate | 🔴 P0 |
| Internal CA / HSM infrastructure | High | High | 12–24 months | 🔴 P1 |
| External TLS (customer-facing) | High | Medium | 12–24 months | 🔴 P1 |
| Code signing pipelines | Low | **Critical** | 12 months | 🔴 P1 |
| Inter-bank mTLS | High | High | 24 months | 🟠 P2 |
| Trading infrastructure (FIX/TLS) | High | High | 24 months | 🟠 P2 |
| VPN infrastructure (IPsec/IKEv2) | High | Medium | 24–36 months | 🟠 P2 |
| Digital asset custody | High | **Critical** | 36 months | 🟠 P2 |
| Vendor / supply chain | Medium | Medium | Ongoing | 🟡 P3 |
| Archive / backup decryption keys | **Critical** | Low | Immediate | 🔴 P0 |

---

## Recommended Actions for Financial Institutions

### Immediate (0–6 months)
1. **Cryptographic inventory** — Identify every use of RSA, ECDH, ECDSA across network infrastructure, applications, and third parties. Commercial tools (Cryptosense, Venafi, Keyfactor) can assist.
2. **Classify data by retention and sensitivity** — Flag all data retained beyond 5 years that traverses classical encryption.
3. **Board-level risk acknowledgement** — Quantum risk should be included in technology risk frameworks and reported to risk committees.
4. **Add PQC readiness to vendor DDQ** — Include in all new and renewal vendor assessments.

### Short-term (6–18 months)
5. **Enable hybrid TLS 1.3** — Enable `X25519MLKEM768` on all TLS termination points (load balancers, API gateways). This is low-risk and deployable now.
6. **Upgrade SSH infrastructure** — Move to OpenSSH 9.0+ with ML-KEM key exchange enabled.
7. **Assess HSM estate** — Identify which HSMs support PQC; begin procurement planning for those that do not.
8. **Code signing migration** — Migrate internal code signing to LMS or ML-DSA. NSA CNSA 2.0 targets this for 2025.

### Medium-term (18–36 months)
9. **Internal CA migration** — Rebuild internal certificate hierarchies with ML-DSA roots. Test thoroughly before cutting over.
10. **VPN infrastructure** — Follow vendor PQC roadmaps; plan for hardware replacement where necessary.
11. **Cryptographic agility standards** — Mandate cryptographic agility in all new system architecture — no hardcoded algorithms.
12. **Third-party migration oversight** — Require PQC migration roadmaps from critical vendors.

### Long-term (36 months+)
13. **External PKI migration** — Work with public CAs on ML-DSA certificate issuance as the ecosystem matures.
14. **Digital asset infrastructure** — Migrate custody and smart contract infrastructure to PQC-native designs.
15. **Full deprecation of classical public-key** — Target complete retirement of RSA and ECDSA from all systems.

---

*See also: [Migration Guide](./migration-guide.md) | [Protocol Status](../PROTOCOLS.md)*
