<img src="team.webp" width="126" align="right" alt="Test Titans Team">

# EspoCRM · Manual functional testing

**Test Titans Team** tested six modules of the [EspoCRM demo](https://www.espocrm.com/demo/) using Jira and Zephyr. We checked how records are created, found and edited, with particular attention to invalid input.

[Explore 216 test cases](test-cases.csv) · [Trace requirements](traceability.csv) · [Review four findings](defects.csv)

## Team leadership & individual contribution

**Mohamed Alaa Elkasas — Team Leader | M1 · Accounts**

I coordinated the six-member testing team and owned the Accounts functional-testing cycle (KAN-R2). My responsibilities included:

- Planning the manual testing workload and allocating 36 cases per member across six CRM modules.
- Designing and executing the Accounts test cases (TC001–TC036), including positive, negative and boundary scenarios.
- Coordinating Jira work items, Zephyr test case organization, approvals, test cycles and execution tracking.
- Monitoring completion, consolidating findings logged by the team, and preparing the final testing documentation and closure report.

| My module | Assigned | Executed | Passed | Failed |
|---|---:|---:|---:|---:|
| Accounts (M1) | 36 | 36 | 36 | 0 |

![Zephyr Accounts test cycle with test cases assigned to Mohamed Elkasas](evidence/03-accounts-assignment.webp)

The four reported defects came from other members' modules; they are **team findings**, not defects I personally discovered.

## Team Contributions

The Test Titans Team divided the functional test suite across six EspoCRM modules. The table records each member’s assigned scope in Jira and Zephyr. The results are cycle totals; they do not represent GitHub commit authorship.

| Team member | Assigned module | Zephyr cycle | Test cases | Final pass / fail |
|---|---|---|---:|---:|
| Mohamed Alaa Elkasas (M1, team leader) | Accounts | KAN-R2 | 36 | 36 / 0 |
| Seif Aldeen Mohamed (M2) | Contacts | KAN-R1 | 36 | 36 / 0 |
| Mohamed Alaa Amer (M3) | Leads | KAN-R3 | 36 | 34 / 2 |
| Youssef Ibrahim (M4) | Opportunities | KAN-R4 | 36 | 35 / 1 |
| Molham Ahmed (M5) | Tasks | KAN-R5 | 36 | 35 / 1 |
| Hussein Assem Elmansi (M6) | Cases | KAN-R6 | 36 | 36 / 0 |

See the [testing workflow](docs/testing-workflow.md) for how the team organized the work and the [execution summary](execution.csv) for the recorded cycle results.

## Final results · 19 December 2026

| Execution | Passed | Failed | Pass rate |
|:---:|:---:|:---:|:---:|
| **216 / 216** | **212** | **4** | **98.15%** |

![216 tests across six modules. Leads had two failures, Opportunities and Tasks had one each. Accounts, Contacts and Cases passed all tests.](execution.svg)

All six cycles finished. Four issues remained open at reporting time. Two involved the same risk across different modules — an impossible date silently became a valid date the user had never chosen.

## What failed

| Jira | Test | Module | Observed behavior |
|---|---|---|---|
| KAN-80 | TC099 | Leads | A first name alone allowed a save. The last-name rule was provisional and needs confirmation against the demo configuration. |
| KAN-40 | TC107 | Leads | Opportunity Amount rejected text without validation feedback. |
| KAN-55 | TC131 | Opportunities | The form changed 31 April 2028 to 1 May without warning. |
| KAN-78 | TC173 | Tasks | The form changed 30 February 2028 to 1 March without warning. |

**Recommended retest** · Try both impossible dates again alongside valid boundary dates, including 29 February 2028. Verify the message, then reload the record and check the stored value. All four Jira items were marked **To Do** in the closure report.

## Follow one test from requirement to defect

```mermaid
flowchart TD
    A["R22 · KAN-49"] --> B["US22 · KAN-50"]
    B --> C["S044 · Date validation"]
    C --> D["TC131 · Enter 31 April 2028"]
    D --> E["KAN-R4 · Opportunities"]
    E --> F["Fail · Date shifted to 1 May"]
    F --> G["KAN-55 · Review silent date correction"]
```

## Jira & Zephyr · Evidence gallery

Authentic workspace screenshots supplied by the team leader, captured after project completion. Click each image or linked filename for the full-resolution view.

### Test cycle completion

![Six completed test cycles in Zephyr showing 100% execution](evidence/01-test-cycles.webp)

### Test execution in practice

![Zephyr Test Player showing 36 passed Accounts cases and the actual result for TC001](evidence/04-test-player-pass.webp)

<details>
<summary>Approved test case library · 216 cases</summary>

![Approved Accounts cases and six test case folders, each containing 36 cases](evidence/02-test-case-library.webp)

</details>

<details>
<summary>Jira defect register · four findings</summary>

![Four Jira bugs, all medium priority and To Do](evidence/05-defect-register.webp)

</details>

<details>
<summary>Detailed defect report · KAN-55</summary>

[Open the original-size detailed report](evidence/06-defect-detail.webp)

![KAN-55 Jira defect report with reproduction steps and linked work items](evidence/06-defect-detail.webp)

</details>

[Evidence index](evidence/README.md) · [Detailed defect reports](docs/bug-reports.md) · [Testing workflow](docs/testing-workflow.md)

## Explore the evidence

| Artifact | What to inspect |
|---|---|
| [Test plan](test-plan.md) | Scope, environment, entry criteria, risks and exclusions |
| [36 requirements](requirements.csv) and [36 stories](stories.csv) | Test basis, inferred rules, acceptance criteria and Jira references |
| [72 scenarios](scenarios.csv) and [216 cases](test-cases.csv) | Preconditions, inputs, actions and expected outcomes |
| [Traceability matrix](traceability.csv) | One row per case linking the design to its cycle, result and defect |
| [Execution summary](execution.csv) and [defect register](defects.csv) | Cycle totals, reproduction steps and reported outcomes |

### Method and attribution

The design tables come from the team workbook. The final results use the last execution per case from the team closure report and Zephyr summary, excluding earlier retests. We reconstructed the case-level outcomes from the four named failures and the completed cycle totals, then reconciled all six modules against the summary. The original planning sheet still showed “Not Run” before execution.

The pass rate describes this test suite on the demo environment. It does not measure product-wide coverage. Student IDs, other members' account names and profile images, and internal workspace links are excluded. The public evidence retains the team leader's display name to demonstrate his assignment; the two defect screenshots have privacy redactions. No test was rerun for this portfolio update.
