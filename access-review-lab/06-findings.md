# Q4 2026 Access Review: Findings

> Home lab with fictional users.

## Summary

The review removed 14 of 40 users from the finance application group. Eleven were denied by the reviewer, and three were removed automatically because no decision was made. Those three had a valid need for access.

|Stage|Members in `SG-LAB-Finance-App`|
|-|-|
|Before the review|40|
|After results were applied|26|
|After three valid users were restored|29|

## Findings

### 1\. Terminated employees still had access (4 users)

* **Users:** Monica Vance, Paul Whitaker, Irene Caldwell, Felix Grant
* **Issue:** All four were still in the group after their HR end dates. Monica's and Paul's accounts were also still enabled.
* **Risk:** A former employee could sign in and enter payments.
* **Fix:** Removed all four from the group. Disabled Monica's and Paul's accounts.
* **Closed:** Group removal December 26, 2026. Accounts disabled December 26, 2026.

### 2\. Contractors kept access after their contracts ended (2 users)

* **Users:** Omar Haddad (ended October 31, 2026), Tessa Lindgren (ended November 30, 2026)
* **Issue:** HR still listed both as Active, so checking status alone would have missed them.
* **Risk:** People with no current contract could enter payments.
* **Fix:** Removed both from the group and disabled their accounts.
* **Closed:** Group removal December 26, 2026. Accounts disabled December 26, 2026.

### 3\. Employees kept access after leaving Finance (3 users)

* **Users:** Trevor Haines (Marketing), Kayla Jennings (Human Resources), Derek Lawson (Sales)
* **Issue:** Their finance access wasn't removed when they transferred. Trevor's Entra record also still showed his old title and department.
* **Risk:** Access builds up as people change jobs, and outdated records make it harder to spot.
* **Fix:** Removed all three from the group. Corrected Trevor's title and department to match HR.
* **Closed:** December 26, 2026

### 4\. Users could both enter and approve payments (2 users)

* **Users:** Ryan Maddox (AP Clerk), Joanna Pike (AP Manager)
* **Issue:** Both were in the payment entry group and the payment approval group.
* **Risk:** One person could create and approve a fraudulent payment.
* **Fix:** Ryan kept payment entry and lost approval. Joanna kept approval and lost payment entry.
* **Closed:** Joanna December 26, 2026. Ryan December 26, 2026.

### 5\. Account with no HR record (1 user)

* **User:** Kevin Strand
* **Issue:** The account had finance access, but HR had no record of the person.
* **Risk:** Nobody is accountable for an orphan account, and it may not belong to a real employee.
* **Fix:** Removed from the group and disabled the account. In a real environment, the next step is to find out who created it and why.
* **Closed:** Group removal December 26, 2026. Account disabled December 26, 2026.

### 6\. Valid users lost access when no decision was made (3 users)

* **Users:** Talia Monroe, Bianca Russo, Gavin Shaw
* **Issue:** These users were left undecided on purpose. The non-response setting removed them, as configured.
* **Risk:** The setting is secure, but a reviewer who misses the deadline can stop people from doing their jobs.
* **Fix:** Restored all three.
* **Closed:** December 26, 2026

## Kept access after a closer look

|User|Why access was kept|Check again by|
|-|-|-|
|Alicia Boone|Approved exception EX-104 for the Q4 audit|February 28, 2027|
|Wesley Tran|Approved exception EX-098 for application support|June 30, 2027|
|Carmen Diaz|On leave, returning within 90 days|February 1, 2027|

## Recommendations

1. Remove group access automatically when HR records a termination, transfer or contract end date.
2. Block users from being in both payment groups at the same time.
3. Assign an owner to `SG-LAB-Finance-App`. It currently has none.
4. Name a backup reviewer so a missed deadline doesn't remove valid users.
5. Don't rely on sign-in recommendations alone. Entra recommended Deny for all 40 users because none had signed in recently, but 29 had a valid need for access.

