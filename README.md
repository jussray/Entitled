# Entitled

## Current source evidence — 2026-12-20

**Application-code commit audited:** `4f72a87438386b5d0129cf72de9a3835f906f3b2`. This README status addition is documentation-only. Exact-main CI passed; the exact-main Governance workflow failed.

This repository contains the bounded ruleset/evidence determination product and local tests. Its separate Base44 app/runtime is not verified by source CI. A determination is not an official decision, legal right, benefit award, or authorization. Governance failure must remain visible; do not describe this as a fully governed or launched service.


Entitled answers a different question from Living Truth:

> **Given an applicable ruleset and the evidence in this case, what does the person appear eligible or entitled to, what requirements are satisfied, what is missing or conflicting, and what should happen next?**

Entitled is the repurposed product formerly prototyped in Base44 as `Living Truth (Copy)`. It is **not** a public clone of Living Truth.

## Core loop

```text
CASE + RULESET + EVIDENCE
        |
        v
REQUIREMENT CHECKS
        |
        v
ELIGIBLE / INELIGIBLE / NEEDS_EVIDENCE / CONFLICT / UNKNOWN
        |
        v
DETERMINATION RECEIPT + NEXT ACTIONS
```

Determinations are bounded to the loaded rules and evidence. They do not themselves create legal rights, authorize provider actions, or replace an official decision-maker.

## Base44 binding

Canonical Base44 app id: `6a94a9bdf1ac72972e1d1470`.

## Run

```bash
npm test
```

No third-party runtime dependencies are required.
