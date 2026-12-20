# Week 1 · Lab 1: Protect the Learning Centre

Learner name: Afunanya Emmanuel Chukwuebuka
Date: 2026-12-20

## Build the asset map

Evidence file and row ID: assets.csv (A01–A04)
Observation: Four core assets are recorded—Learner contact register (A01), Assessment marks (A02), Teaching portal (A03), and Backup archive (A04)—each assigned to a specific business owner and business need.
Interpretation: Mapping business needs and ownership first clarifies what must be protected and who is accountable before choosing security tools.
Uncertainty: Operational SLAs (e.g., exact teaching hours or acceptable downtime/RTO) are not specified in the CSV.
Recommended action and owner: Confirm owner sign-off and document specific sensitivity/recovery requirements (Admissions, Academic lead, Operations, IT lead).

- Which asset ID identifies the assessment marks?
  My answer and reasoning: A02. Row A02 in assets.csv lists "Assessment marks" (owner: Academic lead) with the business need that marks must remain accurate and every correction traceable.
- Who owns the learner contact register?
  My answer and reasoning: Admissions. Row A01 in assets.csv lists "Learner contact register" with owner "Admissions" and the need that only authorised admissions staff may read contact details.

## Separate the three security goals

Evidence file and row ID: events.csv (E01–E03)
Observation: Three events occurred—E01 (contact register disclosed to an unauthorised person), E02 (mark changed without approval), and E03 (teaching portal unavailable during a class).
Interpretation: Each event maps to one pillar of the CIA triad: E01 violates Confidentiality, E02 violates Integrity, and E03 violates Availability.
Uncertainty: The evidence does not confirm the root cause, duration, or number of affected learners for each event.
Recommended action and owner: Link each event to its corresponding asset owner to prioritise controls and incident response (Admissions for E01, Academic lead for E02, Operations for E03).

- What is the primary security goal affected by E01?
  My answer and reasoning: Confidentiality. E01 describes unauthorised disclosure of the contact register, violating the need that only authorised staff read contact details.
- What is the primary security goal affected by E02?
  My answer and reasoning: Integrity. E02 describes an unapproved change to a mark, violating accuracy and traceability.

## Match a control to a weakness

Evidence file and row ID: observations.txt (O01–O02)
Observation: O01 shows a shared admissions account used by five staff with MFA disabled. O02 shows a marks spreadsheet editable by anyone with the link.
Interpretation: Both weaknesses allow unauthorised access or untraceable edits, directly threatening Confidentiality (O01) and Integrity (O02).
Uncertainty: It is unknown whether any unauthorised edits or logins have already occurred through these gaps.
Recommended action and owner: Implement C01 (individual accounts and MFA) for Admissions and C02 (restricted editing and change history) for the Academic lead.

- Which control ID directly addresses the shared account and missing MFA in O01?
  My answer and reasoning: C01. C01 provides individual accounts and MFA, eliminating shared credentials and adding a second authentication factor.
- Which control ID directly addresses O02?
  My answer and reasoning: C02. C02 restricts editing permissions and enables change history so marks remain accurate and traceable.

## Check whether a backup can actually recover data

Evidence file and row ID: observations.txt (O04) and assets.csv (A04)
Observation: The backup job reports "completed," but no restore test has been performed (O04). The Backup archive is owned by the IT lead (A04).
Interpretation: A "completed" job status does not prove data can actually be recovered after accidental deletion; recovery remains unverified.
Uncertainty: Backup integrity, retention period, and actual restore duration are unknown until tested.
Recommended action and owner: Schedule and document a timed restore exercise (C04), led by the IT lead.

- Which control ID tests the weakness recorded in O04?
  My answer and reasoning: C04. C04 is a timed restore exercise that directly tests whether the backup can actually recover data.
- Who owns the backup archive?
  My answer and reasoning: IT lead. Row A04 in assets.csv lists "Backup archive" with owner "IT lead".