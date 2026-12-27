# Phase 1: Groups, Rules and the Joiner

## What I built
- Three groups: `LAB-Finance`, `LAB-IT-Support` and `LAB-HR`
- Three group rules that assign a group from the user's `department`
- Five fictional users. Nobody was added to a group by hand.

![Three active group rules](01-group-rules-active.png)

## How I proved it
- Jordan Ellis was created with the Finance department and landed in `LAB-Finance`
- Member counts matched: Finance 2, IT Support 2, HR 1
- The System Log recorded the group change

![Jordan's groups](02-jordan-finance-group.png)
![System Log entry](03-log-jordan-added.png)

## What broke
Nothing broke in this phase.

## Known lab shortcuts
- I set the passwords and didn't force a change at first sign-in
- I typed the departments. In production they'd come from an HR system.

## Why it matters
The created rules add automation to decrease the manual labor needed once an employee joins the company. As soon as the department is named the employee is added to the appropriate group.
