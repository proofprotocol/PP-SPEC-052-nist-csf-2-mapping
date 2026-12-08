# PP-SPEC-052: Proof of Efficacy Mapping to the NIST Cybersecurity Framework (CSF) 2.0

<!-- DRAFT-BANNER -->
> **DRAFT, under revision (December 7, 2026).** This specification is being corrected. Do not implement against this version until this notice is removed.

**Status:** DRAFT v0.2
**Author:** Craig Thomas Ellrod
**License:** CC BY 4.0. See LICENSE.md.

**Normative specification:** [`PP-SPEC-052-NIST-Cybersecurity-Framework-2-Mapping.md`](./PP-SPEC-052-NIST-Cybersecurity-Framework-2-Mapping.md)

## Purpose

This repository defines a Proof Protocol mapping between the NIST Cybersecurity Framework (CSF) 2.0 (NIST CSWP 29) and Proof Protocol evidence, efficacy, and proof semantics.

The external framework supplies context describing what may be tested or examined. Proof Protocol remains framework-agnostic and independently establishes whether a selected control performed as claimed.

## Repository contents

- `PP-SPEC-052-NIST-Cybersecurity-Framework-2-Mapping.md`: normative mapping specification
- `README.md`: repository overview
- `LICENSE`: license for original Proof Protocol material
- `CONTRIBUTING.md`: contribution guidance
- `CITATION.cff`: citation metadata

## Architectural principle

> **Threat, control, audit, and regulatory frameworks are pluggable inputs to Proof Protocol. Proof Protocol is framework-agnostic.**

External frameworks identify what may be tested. Proof Protocol independently establishes whether a control worked and what evidence proves the result.

## Ownership and external-framework notice

This Proof Protocol mapping is independently authored. The NIST Cybersecurity Framework (CSF) 2.0 is published by the National Institute of Standards and Technology (NIST). External names, identifiers, trademarks, standards text, and upstream materials remain subject to their applicable ownership and licensing. Mapping establishes interoperability, not dependency, endorsement, certification, or transfer of ownership. No affiliation, endorsement, certification, or sponsorship by NIST is implied.

**Required notice:** NIST Cybersecurity Framework (CSF) 2.0, NIST CSWP 29 (February 26, 2024), https://doi.org/10.6028/NIST.CSWP.29. Source: National Institute of Standards and Technology. Use of CSF identifiers does not imply NIST endorsement.
