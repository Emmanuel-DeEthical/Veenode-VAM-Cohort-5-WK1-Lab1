# Week 1 · Lab 1: Protect the Learning Centre

**Author:** Afunanya Emmanuel Chukwuebuka  
**Track:** VAM-Cohort-5 · Foundation  
**Result:** 80/80 (Passed — Attempt 1, Gold Medal)  
**Date:** 20 Dec 2026  

## Overview
Offline evidence-based lab for **Arete Learning Centre** (fictional scenario). The goal was to connect business needs to core security goals (the CIA Triad) before recommending technical controls.

## What Was Covered
1. **Asset Mapping:** Identified four core assets (`A01`–`A04`), their business owners, and why each matters operationally.
2. **CIA Triad Classification:** Separated real events (`E01`–`E03`) into Confidentiality, Integrity, and Availability impacts.
3. **Control Matching:** Mapped specific weaknesses (`O01`, `O02`) to targeted controls (`C01` individual accounts + MFA, `C02` restricted editing + change history).
4. **Backup Verification:** Recognised that a "completed" backup job log (`O04`) is not proof of recovery without a timed restore exercise (`C04`) owned by the IT lead.

## Key Takeaways
- Start with **asset ownership and business need**, not tools.
- A backup that has never been restored is an assumption, not a control.
- Clear documentation (`Observation → Interpretation → Uncertainty → Action & Owner`) makes security recommendations actionable.

## Files
- [`worksheet.md`](./worksheet.md) — Full analyst notes and evidence mapping.

- ## Proof of Completion
![Week 1 Lab 1 Result — 80/80 Gold Medal](./proof-80-80.png)

## Security Mapping Flow

```mermaid
flowchart LR
    A[A01: Contact Register<br/>Owner: Admissions] --> E1[E01: Unauthorised Disclosure<br/>Goal: Confidentiality]
    E1 --> C1[O01: Shared Account / No MFA<br/>Control: C01 Individual Accounts + MFA]

    B[A02: Assessment Marks<br/>Owner: Academic lead] --> E2[E02: Unapproved Mark Change<br/>Goal: Integrity]
    E2 --> C2[O02: Editable by Anyone<br/>Control: C02 Restricted Editing + History]

    C[A03: Teaching Portal<br/>Owner: Operations] --> E3[E03: Unavailable in Class<br/>Goal: Availability]
    E3 --> C3[O03: No Tested Recovery<br/>Control: C03 Tested Recovery + Monitoring]

    D[A04: Backup Archive<br/>Owner: IT lead] --> E4[O04: Backup Never Restored<br/>Goal: Availability / Recovery]
    E4 --> C4[Control: C04 Timed Restore Exercise]
