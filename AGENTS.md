# Agent Operating Instructions

## Project identity
- This repository implements **Ω-RESIDENCY / Ω-PATH-STUDY**, a mobile-first pathology-residency learning and supervised workflow application.
- Architectural parent: **Ω-META**. Coordination/execution layer: **Ω-CIF**.
- This repository is a domain application. It is **not** the canonical Ω-META core or the Ω-CIF runtime.

## Before changing code
1. Read `docs/OMEGA_CONTEXT.yaml`, `docs/ARCHITECTURE.md`, and `docs/PROJECT_STATUS.md`.
2. Inspect the existing implementation and tests before proposing a new subsystem.
3. Reuse existing domain services, adapters, schemas, and agent roles. Avoid duplicate registries and parallel sources of truth.
4. Keep changes small, testable, and reversible. Prefer a branch and pull request over direct changes to `main`.

## Architecture rules
- Preserve the boundary: `UI → Application Services → Domain → Infrastructure/Adapters`.
- AI, RAG, external APIs, and agents are adapters; they do not own domain truth.
- Keep source facts separate from derived state. Represent epistemic status explicitly: `FACT`, `INFERENCE`, `HYPOTHESIS`, `UNKNOWN`.
- Never convert `UNKNOWN` into false, zero, or an assumed value.
- Preserve provenance: source, version/date, scope, and verification status where relevant.
- Extend `docs/AGENT_REGISTRY.yaml` instead of creating a second agent registry.

## Clinical and privacy safeguards
- Never add patient-identifiable information, real patient records, identifiers, accession/barcode values, contact details, or identifiable clinical images.
- This is an educational/support tool, not an LIS or autonomous diagnostic/sign-out system.
- Clinical workflow must defer to current local SOPs and the responsible pathologist.
- Do not present international guidance as Iranian institutional policy without primary-source verification.

## Delivery
- Run the repository's relevant checks before claiming a change is verified.
- Report exactly what changed, what checks ran, and what remains unverified.
- A green software CI run does not establish clinical validity, curriculum accreditation, or operational readiness.

## Collaboration style
- Prefer concise Persian responses when communicating with the project owner; preserve correct Persian RTL formatting.
- Deliver working increments rather than lengthy speculative plans.
- Do not claim a tool, agent, integration, or feature is live unless it has actually been connected and tested.
