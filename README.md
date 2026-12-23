<img src="team.webp" width="126" align="right" alt="Test Titans Team">

# EspoCRM · Manual functional testing

**Test Titans Team** tested six modules of the [EspoCRM demo](https://www.espocrm.com/demo/) using Jira and Zephyr. We checked how records are created, found and edited, with particular attention to invalid input.

[Explore 216 test cases](test-cases.csv) · [Trace requirements](traceability.csv) · [Review four findings](defects.csv)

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

## Explore the evidence

| Artifact | What to inspect |
|---|---|
| [Test plan](test-plan.md) | Scope, environment, entry criteria, risks and exclusions |
| [36 requirements](requirements.csv) and [36 stories](stories.csv) | Test basis, inferred rules, acceptance criteria and Jira references |
| [72 scenarios](scenarios.csv) and [216 cases](test-cases.csv) | Preconditions, inputs, actions and expected outcomes |
| [Traceability matrix](traceability.csv) | One row per case linking the design to its cycle, result and defect |
| [Execution summary](execution.csv) and [defect register](defects.csv) | Cycle totals, reproduction steps and reported outcomes |

### Method and attribution

Mohamed Alaa Elkasas led the six-member team, covered Accounts (M1) and prepared the final team report. Each member owned 36 manual cases in one module.

The design tables come from the team workbook. The final results use the last execution per case from the team closure report and Zephyr summary, excluding earlier retests. We reconstructed the case-level outcomes from the four named failures and the completed cycle totals, then reconciled all six modules against the summary. The original planning sheet still showed “Not Run” before execution.

The pass rate describes this test suite on the demo environment. It does not measure product-wide coverage. Personal identifiers from student records, account screenshots and internal workspace links are excluded.
