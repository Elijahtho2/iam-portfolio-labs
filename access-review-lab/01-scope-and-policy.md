# Q4 2026 Access Review: Scope and Policy

> Home lab in a Microsoft Entra ID tenant. All 40 users are fictional, and the access problems were built into the test data on purpose.

## What was reviewed

| Item | Detail |
|---|---|
| Review name | `LAB-Q4-2026-Finance-App-Review` |
| Group | `SG-LAB-Finance-App` (lets members enter payments) |
| Users in scope | 40 |
| Reviewer | 1 |
| Schedule | Quarterly, 3-day window, started December 26, 2026 |
| License | Microsoft Entra ID P2 |
| Source of truth | HR roster |

## Why

Access builds up over time. People change jobs, contracts end and accounts get missed when someone leaves. This review checks that everyone who can enter payments still has a valid reason to.

## Review settings

- Results are applied automatically when the review ends
- If the reviewer doesn't respond, access is removed
- A reason is required for each decision
- Email notifications and reminders are on

## Policy

1. Access requires a current Finance role in HR, or a current approved exception.
2. HR is the source of truth. If Entra and HR disagree, HR wins.
3. Terminated workers and contractors past their end date lose access.
4. Users on leave keep access if they return within 90 days.
5. Nobody may both enter payments and approve them. If someone can do both, they keep the access that fits their job title.
6. An account with no HR record loses access.

## How decisions were made

1. Excel formulas compared all 40 users with the HR roster and flagged anyone who was terminated, past a contract end date, on leave, outside Finance or missing from HR.
2. Users with no flags and no conflicts were approved together.
3. Every flagged user was checked individually against the policy.
4. Membership in `SG-LAB-Payment-Approvers` was checked for separation of duties conflicts.
5. Three users were left undecided on purpose to test the non-response setting.
