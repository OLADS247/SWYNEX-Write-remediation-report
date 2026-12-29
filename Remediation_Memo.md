# REMEDIATION MEMO

**SWYNEX Technologies – Security Analyst Internship**  
**Task 4: Write Remediation Report**  
**Project:** Authorized Practice Lab Audit (Simulated)  

**Intern:** Damilola Olaleye  
**Internship ID:** SWX-2026-006371  
**Duration:** 12 December 2026 – 11 January 2027  
**Date:** 29 December 2026  
**Document Classification:** Practice Lab – Synthetic Data Only  

---

## 1. Purpose

This remediation memo prioritizes defensive remediation actions and defines retest evidence for findings derived from the supplied practice-data.csv in the simulated authorized practice lab audit.

The goal is to provide a clear, reproducible prioritization of events that require defensive action, together with concrete validation and retesting procedures.

---

## 2. Scope and Inputs

**In-scope assets (from supplied data only):**  
- LAB-01  
- LAB-02  
- LAB-03  

**Source data:**  
- `input/practice-data.csv` (24 synthetic records)  
- `input/data-dictionary.csv`  

**Fields used (preserved exactly as supplied):**  
- event_id, asset, service, severity, event_type, decision  

**Out of scope:**  
- Any real production systems  
- Findings from previous internship tasks that were not supplied with this Task 4 package  
- Live testing or network scanning  

---

## 3. Assumptions and Limitations

### Assumptions
1. practice-data.csv is the complete and authoritative input for this task (per Task Brief and Learning Guide).
2. Preceding task outputs (Task 1–3) were not supplied; a baseline was therefore reconstructed solely from the supplied practice data (Learning Guide step 3).
3. Severity values (high / medium / low) and decision values (review / deny / allow) are to be treated as ordinal indicators for prioritization.
4. “review” decisions indicate items that require further defensive attention.
5. The environment is a fully isolated, authorized practice lab.

### Limitations
- No detailed vulnerability descriptions, CVSS scores, or exploit evidence beyond the six supplied fields are available.
- No configuration baselines or network diagrams were provided.
- Prioritization is based only on the fields present in practice-data.csv.
- Remediation recommendations are defensive and high-level; they do not include tool-specific commands that would require live lab access.
- Residual risk remains for any events not elevated to P1/P2.

---

## 4. Methodology – Prioritization of Defensive Remediation

A transparent scoring model was applied to every record:

| Factor              | Scoring Rule                                      |
|---------------------|---------------------------------------------------|
| Severity            | high = 3, medium = 2, low = 1                     |
| Decision            | review = +2, deny = +1, allow = 0                 |
| Event-type weight   | configuration_change = 1.5, access_denied = 1.3, login = 1.0 |
| Final score         | (severity + decision) × event-type weight         |

**Priority bands:**  
- **P1 – Critical:** score ≥ 6.0  
- **P2 – High:** score 4.0 – 5.9  
- **P3 – Medium:** score 2.5 – 3.9  
- **P4 – Low:** score < 2.5  

This produces a defensive focus on high-severity configuration changes and access-denied events that are still marked for review.

Working output: `output/prioritized-remediation.csv`

---

## 5. Summary of Prioritized Findings

| Priority | Count | Focus |
|----------|-------|-------|
| P1 – Critical | 7 | High/medium severity configuration_change or access_denied events requiring review or already denied |
| P2 – High     | 5 | High-severity login events + remaining review items |
| P3 – Medium   | 6 | Lower-weighted remaining items |
| P4 – Low      | 6 | Low-severity allow/deny items with minimal immediate defensive value |

**Top P1 items (require immediate defensive attention):**

| Event ID   | Asset  | Severity | Event Type            | Decision | Score |
|------------|--------|----------|-----------------------|----------|-------|
| EVENT-0008 | LAB-03 | high     | configuration_change  | review   | 7.5   |
| EVENT-0012 | LAB-03 | high     | configuration_change  | review   | 7.5   |
| EVENT-0013 | LAB-02 | high     | access_denied         | review   | 6.5   |
| EVENT-0017 | LAB-01 | high     | access_denied         | review   | 6.5   |
| EVENT-0003 | LAB-01 | high     | configuration_change  | deny     | 6.0   |
| EVENT-0019 | LAB-01 | medium   | configuration_change  | review   | 6.0   |
| EVENT-0023 | LAB-01 | medium   | configuration_change  | review   | 6.0   |

---

## 6. Recommended Defensive Remediation Actions

### P1 – Critical (Immediate)

1. **Configuration Change Review (EVENT-0008, EVENT-0012, EVENT-0003, EVENT-0019, EVENT-0023)**  
   - Review all recent configuration changes on the affected LAB assets.  
   - Enforce change-control: require documented approval before any configuration modification.  
   - Implement configuration monitoring / file-integrity monitoring on critical paths.  
   - Restrict configuration privileges to authorized lab administrators only.

2. **Access Denied Events Marked for Review (EVENT-0013, EVENT-0017)**  
   - Investigate source of the denied access attempts.  
   - Confirm that the deny decision is intentional and correctly enforced.  
   - Add or tighten host-based firewall / access-control rules if the attempts are unauthorized.  
   - Enable and retain authentication and authorization logs for these assets.

### P2 – High

3. **High-Severity Login Events (EVENT-0014, EVENT-0020 and related)**  
   - Enforce multi-factor or key-based authentication for interactive logins where possible.  
   - Review and reduce standing privileges.  
   - Ensure failed and successful login events are logged and retained.

### General Defensive Controls (apply across LAB-01/02/03)

- Maintain an up-to-date asset inventory for the three lab systems.  
- Apply least-privilege principles to all services (Installation, Consultation, Repair).  
- Schedule regular review of “review”-status events until closed.  
- Document all remediation actions in a simple change log.

---

## 7. Retest Evidence and Validation Procedures

For every remediated item the following evidence must be collected:

| Check | Expected Result | Evidence to Capture |
|-------|-----------------|---------------------|
| Configuration change control | Only authorized changes succeed; unauthorized attempts are denied and logged | Before/after config snapshots + log excerpts |
| Access control enforcement | Unauthorized access attempts result in “deny” and appear in logs | Authentication/authorization log samples |
| Login hardening | Interactive logins require approved method; excess privileges removed | Login configuration review + test login attempts (authorized only) |
| Event closure | Previously “review” items move to a closed/allow or confirmed-deny state after investigation | Updated decision field + investigator notes |

**Minimum validation set required by Task Brief (see validation/validation-results.csv):**  
- T01 – Normal input processing  
- T02 – Missing / empty input handling  
- T03 – Constraint violation handling  

All three cases include expected result, observed result, and evidence.

---

## 8. Residual Risks

- Events currently scored P3/P4 may still contain latent issues that become higher priority if new context (e.g., Task 3 vulnerability data) becomes available.  
- Without live lab access, implementation of the recommended controls cannot be verified in this submission.  
- Any mis-mapping of synthetic severity or decision values would affect prioritization accuracy.

---

## 9. Conclusion

This memo delivers a transparent, reproducible prioritization of defensive remediation actions derived exclusively from the official practice-data.csv.  

P1 items (primarily high-severity configuration changes and access-denied events marked for review) should be addressed first. Clear retest evidence requirements have been defined so that each remediation can be independently verified.

All inputs, assumptions, scoring logic, and limitations are documented to allow a reviewer to reproduce the work.

---

**Document Control**  
- Original input preserved in `input/`  
- Working prioritized output in `output/prioritized-remediation.csv`  
- Validation evidence in `validation/validation-results.csv`  
- Full workflow and assumptions in `README.md`  

Prepared by: Damilola Olaleye  
Internship ID: SWX-2026-006371  
Date: 29 December 2026
