# Testing workflow

## Scope and approach

Manual functional testing of the [EspoCRM demo](https://www.espocrm.com/demo/), covering Accounts, Contacts, Leads, Opportunities, Tasks and Cases. This exercise covers the documented suite, not every CRM feature or nonfunctional requirement.

```mermaid
flowchart LR
 A[Requirements] --> B[User stories]
 B --> C[Test scenarios]
 C --> D[Test cases]
 D --> E[Zephyr cycles]
 E --> F[Manual execution]
 F --> G{Expected matches actual?}
 G -->|Yes| H[Pass]
 G -->|No| I[Fail and log Jira finding]
 H --> J[Closure report]
 I --> J
```

| Phase | Output |
|---|---|
| Planning | [Test plan](../test-plan.md), scope and responsibilities |
| Test basis | [36 requirements](../requirements.csv), [36 user stories](../stories.csv) |
| Design | [72 scenarios](../scenarios.csv), [216 test cases](../test-cases.csv) |
| Organization | Six Zephyr folders and six test cycles, 36 cases per member |
| Execution | Compare expected vs actual results, record Pass or Fail |
| Defect management | [Four findings](bug-reports.md), reproduction and traceability |
| Closure | [Execution totals](../execution.csv), [traceability matrix](../traceability.csv), final documentation |

## Team allocation and closure

| Owner | Module | Cycle | Pass | Fail |
|---|---|---|---:|---:|
| M1 — Mohamed Alaa Elkasas (Team Leader) | Accounts | KAN-R2 | 36 | 0 |
| M2 | Contacts | KAN-R1 | 36 | 0 |
| M3 | Leads | KAN-R3 | 34 | 2 |
| M4 | Opportunities | KAN-R4 | 35 | 1 |
| M5 | Tasks | KAN-R5 | 35 | 1 |
| M6 | Cases | KAN-R6 | 36 | 0 |
| **Total** | | | **212** | **4** |

Execution completion: 216/216 (100%). Pass rate: 212/216 (98.15%). No blocked or unexecuted cases were reported at closure.

## Limitations

The case-level final statuses in the portfolio were reconstructed from the four named failures and final cycle totals, rather than from a fresh per-case Zephyr export. The original design workbook used Not Run before execution. No product-wide coverage, defect fix verification, automation or performance/security testing is claimed. See the [evidence index](../evidence/README.md) for authentic snapshots.
