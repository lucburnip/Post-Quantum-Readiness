# Contributing to Post-Quantum Protocol Watch

Thank you for contributing. This repo aims to be a reliable, well-sourced reference — not just a list of opinions.

## What We Need

- **Protocol status updates** — as IETF drafts progress, vendor support lands, or new vulnerabilities emerge
- **Standards references** — RFC numbers, FIPS publications, IETF draft identifiers
- **Vendor implementation notes** — which versions of which products support PQC, with documentation links
- **Code examples** — working, tested snippets for migration tasks
- **Corrections** — if something is wrong, please open an issue or PR

## Guidelines

### Accuracy
Every status claim should be traceable to a primary source: an RFC, a NIST publication, a vendor's official documentation, or a peer-reviewed paper. Do not cite blog posts or secondary sources as the primary reference (they can be supplementary).

### Neutrality
This repo is a technical reference, not a vendor showcase. Do not promote specific products. Vendor examples should illustrate patterns, not endorse platforms.

### Versioning
Protocol status changes. When adding information, note the date and the version of the standard or software you're referencing.

### Format
- Use the established status icons: 🔴 Vulnerable / 🟡 Transitioning / 🟢 PQ-Safe / ⚪ N/A
- Keep the summary table in `PROTOCOLS.md` in sync with any detailed protocol entries
- Link to primary sources (NIST, IETF RFCs, vendor docs)

## Pull Request Process

1. Fork the repo and create a branch: `git checkout -b update/protocol-name`
2. Make your changes
3. Ensure any new claims have source references
4. Open a PR with a brief description of what changed and why
5. PRs without sources for new status claims will be asked to provide them before merging

## Opening Issues

Issues are welcome for:
- Outdated information
- Missing protocols
- Broken links
- Requests for coverage of specific protocols or sectors

## Code of Conduct

Be precise. Be constructive. Be kind. This is a technical community with a serious shared purpose.
