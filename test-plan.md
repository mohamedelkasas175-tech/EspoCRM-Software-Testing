# Manual test plan

Original design for the EspoCRM demo. The final execution snapshot is in [execution.csv](execution.csv).

## Objective

Check creation, retrieval, validation, changes and business fields in the six assigned modules on https://www.espocrm.com/demo/.

## Scope

Accounts, Contacts, Leads, Opportunities, Tasks, Cases. Use English labels and team-created data only.

## Exclusions

No load, security or destructive tests. No live messages, real customer data, portal access or changes to shared settings.

## Environment

Desktop Chrome or Edge. Record OS, browser version, demo URL, locale and time zone with each run. Use the date picker in local format.

## Strategy

Manual black-box testing. Run the first creation and search per module before other cases. Exercise valid and invalid partitions, boundaries, transitions and cancel paths. Retest fixes and adjacent flows.

## Entry

Confirm team registration, six personal accounts, permissions, reviewed inferred rules, linked Jira keys, accessible demo and available test records.

## Data

Use a unique run suffix on QA names and email local parts consistently. Reuse owned records after restoring seed values. Create related contacts by Last Name. Never overwrite demo samples.

## Schedule

Proposed days 1-2: access, review and Jira. Day 3: imports and coverage. Days 4-5: execution. Day 6: retest, review and print. See Team for roles.

## Risks

Demo resets or missing controls can block execution. Capture evidence immediately. Recreate lost seeds. Review inferred rules before calling a difference a defect.

## Cycle

Plan EspoCRM Functional v1. Link cycles C1-M1 through C1-M6, each with 36 cases. Keep earlier results when retesting in a new cycle.

## Exit

Account for all 216 cases. Resolve Not Run entries. Document each block and residual risk. Link confirmed defects, check all 36 requirements and peer-review evidence.

## Reporting

Record actual behavior even on Pass. Fail requires a confirmed mismatch. Blocked requires a reason. Collect Jira history, Zephyr runs, RTM, bug evidence, unit output and summary.
