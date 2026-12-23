# Defect reports

The team reported four failed tests during the execution of the EspoCRM demo suite. Jira recorded all four findings as **Medium** priority and **To Do** at the time of the evidence capture. These are observations from a demo, not confirmed production defects; in particular the inferred requirement behind KAN-80 needs validation.

[Defect register (CSV)](../defects.csv) · [Jira screenshot](../evidence/05-defect-register.webp)

| Jira | Case | Cycle | Module | Finding |
|---|---|---|---|---|
| KAN-80 | TC099 | KAN-R3 | Leads | Lead saved with first name only |
| KAN-40 | TC107 | KAN-R3 | Leads | Invalid numeric text rejected without feedback |
| KAN-55 | TC131 | KAN-R4 | Opportunities | Impossible close date silently changed |
| KAN-78 | TC173 | KAN-R5 | Tasks | Impossible due date silently changed |

## KAN-80 — Last name validation

- **Reproduction:** Enter first name `QAM3099`, leave last name empty, save a lead.
- **Expected:** If the configured last-name rule requires the field, saving should be blocked with a clear validation message.
- **Actual:** The lead saved with only the first name.
- **Impact:** Potentially incomplete records if the field is mandatory.
- **Next step:** Confirm the configured requirement before treating this as a product defect.

## KAN-40 — Opportunity Amount feedback

- **Reproduction:** In a lead, enter `ten` in Opportunity Amount and attempt to save.
- **Expected:** Invalid numeric data must not be stored; clear field-level guidance should explain the rejection.
- **Actual:** Text was rejected without explaining why.
- **Impact:** Users may not understand how to correct their input.
- **Retest:** Verify accepted numerical values and invalid text, then inspect any validation message and persisted amount.

## KAN-55 — Close Date silently normalized

- **Environment:** EspoCRM demo, desktop Chrome, en_US, MM/DD/YYYY; report dated 18 Dec 2026.
- **Traceability:** R22 / KAN-49 → US22 / KAN-50 → TC131 / KAN-T131 → KAN-R4 → KAN-55.
- **Test data:** Opportunity QAM4131, amount 1250 USD, stage Prospecting.
- **Reproduction:** Open QAM4131; edit; type 04/31/2028 in Close Date; leave the field, save, reload and reopen.
- **Expected:** Save is blocked with a Close Date validation error.
- **Actual:** The application changes the date to 05/01/2028 without warning; saving succeeds and the transformed date persists.
- **Impact:** Pipeline or forecasting dates may differ from the intended dates.
- **Evidence:** [Full Jira report](../evidence/06-defect-detail.webp).
- **Retest:** Check invalid 31 April, valid 30 April and 1 May; verify validation and reload persistence.

## KAN-78 — Due Date silently normalized

- **Reproduction:** Enter the impossible due date 30 February 2028 into a task and attempt to save.
- **Expected:** Invalid dates rejected with a clear field-level error.
- **Actual:** Date changed to 1 March without warning.
- **Impact:** Deadlines may be changed without the user's knowledge.
- **Retest:** Exercise 28/29/30 February in a leap year and non-leap year; check stored values after reload.

## Closure and attribution

The Accounts (M1) cycle passed all 36 cases. These findings belong to the other module owners and were consolidated in the team closure report by the team leader. Recommended retests are proposed, not performed; fixes have not been verified.
