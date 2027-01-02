# Phase 1: Role Settings and the Eligible Assignment

## What I built
- I used the low-risk Reports Reader role. A great option because its low risk has a lower blast radius if compromised.  
- To activate this role, Jordan, the user, must pass MFA and give a reason for needing the access when sending a request to the assigned approver. 
- The approvers of the Reports Reader role are Simone Archer, and myself the Admin (Elijah Thomas)
- Jordan received an eligible assignment. So he must activate the role in order to use the privileges of the role. The activation ends after an hour. The eligible end date for Jordan ends after 7 days. 

![Role settings](03-role-settings.png)
![Eligible assignment](04-eligible-assignment.png)

## How I proved it
- Jordan first attempted to view the audit logs, with no role and was denied. An eligible assignment for the Report Reader Role was assigned to Jordan. He logged in and attempted to view the Audit logs, and was still denied. 
- After Jordan was given the eligible assignment for the Reports Reader, as expected, he was still denied access to review the logs.
- Together these results prove that eligibility does not equal access.

![Blocked before the assignment](02-before-access-denied.png)
![Still blocked while eligible](05-eligible-still-denied.png)

## What broke
- Nothing broke.

## Known lab shortcuts
- I played all three users in this scenario. Jordan the requestor, Simone the approver, and Elijah the admin.

## Why it matters
An admin role that's always on means there is a constant attack vector open to break into.
With an eligible assignment, a stolen password alone is not enough to assume the privileges of an admin role. The attacker would need the approval from a selected user.
Because the access ends by itself no one has to remember to remove that access. 
