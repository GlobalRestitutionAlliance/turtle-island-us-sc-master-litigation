# Governance & Operational Protocol - South Carolina Domestic BW-Testing Vectors

## Maintainer Council

Maintained under the **Global Restitution Alliance Maintainer Council**
structure (template baseline: `latam-us-cu-cuba-master-litigation`). Custodial
roles for this repository: archival discovery and vector curation; evidentiary
integrity (`VERIFICATION_KEYS/`); legal-accuracy review scheduling (Phase H).

## Registry Status (honest)

- **Autonomous agents:** 0 provisioned. Scaffold registry:
  `.antigravity/agents/agent-registry.yaml` (empty list).
- **Certified skills:** 0 provisioned. Scaffold registry:
  `.antigravity/skills/skill-registry.yaml` (empty list).
- No agent, skill, tool, or instrument is represented as active here.

## Evidentiary Standards

1. **Zero fabrication:** all vectors, citations, and identifiers must map to a
   real source. Secondary/excerpt material enters only as `RESEARCH_QUEUE`
   leads, labeled as such, never as verified vectors.
2. **Double-entry crosswalk:** every claim must tie to a hashed local artifact
   or remain explicitly `PENDING_PRIMARY_SOURCE`.
3. **Cryptographic chain of custody:** files hashed on modification, verified
   against `VERIFICATION_KEYS/sha256_manifest.txt`; divergence fails CI.
4. **Immutability of existing entries:** committed vector entries are modified
   only with explicit owner authorization and a logged remediation release.

## Branch & Review Policy (applies upon remote publication)

- Protected `main`; changes via pull request with CODEOWNERS review.
- `integrity-verification` CI must pass (manifest parity + computed vector
  count) before merge.
