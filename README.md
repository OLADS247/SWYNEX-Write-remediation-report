# SWYNEX Task 4 – Write Remediation Report

**Intern:** Damilola Olaleye  
**Internship ID:** SWX-2026-006371  
**Project:** Authorized Practice Lab Audit (Simulated)  
**Task:** Write Remediation Report (Curriculum V2 / Task 04)  
**Date:** 29 December 2026  

---

## 1. Project Overview

This repository contains the complete deliverables for SWYNEX Security Analyst Internship Task 4.

The assignment requires prioritization of defensive remediation and definition of retest evidence using only the official supplied practice data.

---

## 2. Repository Structure

SWYNEX-Write-remediation-report/

├── input/

│   ├── practice-data.csv

│   └── data-dictionary.csv

├── output/

│   ├── Remediation_Memo.md

│   └── prioritized-remediation.csv

├── validation/

│   └── validation-results.csv

├── docs/

│   └── original-to-output-workflow.md

└── README.md


---

## 3. Tools and Environment

- Language / Tool: Python 3 (standard library only – csv module)
- Environment: Local / sandbox (no external network calls, no production systems)
- No third-party packages were used.

---

## 4. Original-to-Output Workflow

1. Copied official practice-data.csv and data-dictionary.csv into input/ unchanged.
2. Preceding task outputs (Tasks 1–3) were not supplied. Baseline was reconstructed solely from the 24 records in practice-data.csv (per Learning Guide).
3. Applied transparent prioritization scoring:
   - Severity: high=3, medium=2, low=1
   - Decision: review=+2, deny=+1, allow=0
   - Event-type weight: configuration_change=1.5, access_denied=1.3, login=1.0
   - Final score = (severity + decision) × event-type weight
4. Produced prioritized-remediation.csv and authored the Remediation Memo.
5. Executed three required validation cases and recorded results.

---

## 5. Assumptions

- practice-data.csv is the complete authoritative input for this task.
- Severity and decision fields are ordinal and suitable for scoring.
- “review” decisions indicate items needing defensive attention.
- The three assets (LAB-01, LAB-02, LAB-03) constitute the full in-scope set.

## 6. Limitations

- No CVSS scores, detailed vulnerability descriptions, or network diagrams were supplied.
- Prioritization is based only on the six fields present in the practice data.
- Implementation of recommended controls cannot be verified without lab access.
- Residual risk exists for lower-priority (P3/P4) items.

---

## 7. Acceptance Criteria Mapping

| Requirement | Evidence Location |
|-------------|-------------------|
| Remediation memo present | output/Remediation_Memo.md |
| Prioritize defensive remediation | Memo Sections 4–6 + prioritized CSV |
| Define retest evidence | Memo Section 7 |
| ≥3 validation cases with expected/observed/evidence | validation/validation-results.csv |
| Inputs, assumptions, setup, limitations documented | This README + Memo Sections 2–3 |

---

**Prepared by:** Damilola Olaleye  
**Internship ID:** SWX-2026-006371  
**Status:** Ready for SWYNEX review
