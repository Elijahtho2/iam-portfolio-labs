# Notes: Broken/Fixed Log

Times are Eastern.

## 1. No P2 license

- **Broken:** The tenant showed Microsoft Entra ID Free, so access reviews weren't available.
- **Cause:** The earlier P2 subscription had lapsed.
- **Fix:** Activated P2 and confirmed it on the tenant Overview page.

## 2. Bulk user creation failed

- **Broken:** "Unexpected error while submitting bulk create users bulk operation," even though the file passed validation.
- **Likely cause:** Microsoft's template replaced `Block sign in (Yes/No)` with `Account enabled (true/false)`. The old values were the wrong type, and their meaning was reversed.
- **Fix:** Changed `No` to `true` and `Yes` to `false`, then uploaded again.
- **Result:** The job succeeded. The tenant went from 7 users to 47.
- **Evidence:** `troubleshooting/01-bulk-create-error.png`, `troubleshooting/02-bulk-create-fixed.png`

## 3. Group member import failed

- **Broken:** Imports into both groups showed Failed.
- **Likely cause:** The import file had the header from the create users template. Group imports need one column with this header: `Member object ID or user principal name [memberObjectIdOrUpn] Required`
- **Also:** The user creation file was run as a group import by mistake at 11:02 PM on December 25. The members it added were removed before the correct import.
- **Fix:** Used clean one-column files with the correct header.
- **Result:** 40 members in `SG-LAB-Finance-App` and 2 in `SG-LAB-Payment-Approvers`.
- **Lesson:** Each bulk operation has its own template. Download it from the page you're working on.

## 4. New review wasn't available right away

- **Broken:** The review showed "Not started," and My Access had nothing to review.
- **Cause:** New reviews take time to start.
- **Fix:** Confirmed the start date and duration, then waited. No second review was created.

## 5. Unfamiliar name in the audit log

- **Question:** The 14 removals were made by "Request Approvals Read Platform," not "Access Reviews."
- **Check:** All 14 names and times match the review results. For Trevor Haines, "Access Reviews" logged the decision one second after the removal.
- **Conclusion:** These are the review's automatic removals.

## Roster check formulas

Column I flags users who need a closer look:

```
=IF(F2="Terminated","LOOK: terminated",IF(AND(E2="Contractor",G2<>"",G2<TODAY()),"LOOK: contract ended",IF(F2<>"Active","LOOK: on leave",IF(D2<>"Finance","LOOK: not in Finance","Clean"))))
```

Column L finds accounts with no HR record. Column K holds the group member list:

```
=IF(COUNTIF(B:B,SUBSTITUTE(MID(K2,5,FIND("@",K2)-5),"."," "))=0,"LOOK: not in HR","In HR")
```

**Result:** 27 clean, 12 flagged and 1 with no HR record.

**Limit:** The formulas don't check for separation of duties conflicts. Those were checked by hand.
