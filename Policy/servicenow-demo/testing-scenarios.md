# ServiceNow Demo – Testing Scenarios
## UI Policy Enforcement on Incident Table

---

## Test Environment Setup

| Item | Value |
|------|-------|
| Instance | Developer (PDI) or Sandbox |
| Table | incident |
| Role Required | itil or admin |
| Update Set | Mandatory Field Enforcement Demo (committed) |

---

## Test Case TC-001 – Category = Hardware triggers Subcategory mandatory

**UI Policies Tested:** Policy 1, Policy 4

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Open New Incident form | Subcategory field is **hidden** |
| 2 | Select Category = "Hardware" | Subcategory field becomes **visible** |
| 3 | Observe Subcategory label | Red asterisk (*) appears — field is **mandatory** |
| 4 | Click Submit without filling Subcategory | Error: "Subcategory is mandatory" |
| 5 | Fill Subcategory = "Laptop" | Error clears |
| 6 | Change Category to "Software" | Subcategory field **hidden** again, no longer mandatory |

**Expected Outcome:** PASS  
**Policy Triggered:** `Hardware - Subcategory Mandatory` + `Hardware - Show Subcategory Field`

---

## Test Case TC-002 – Priority = High triggers Comments mandatory

**UI Policy Tested:** Policy 2

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Open New Incident form | Comments has no mandatory indicator |
| 2 | Select Priority = "2 - High" | Comments label shows red asterisk (*) |
| 3 | Click Submit with empty Comments | Error: "Comments is mandatory" |
| 4 | Enter text in Comments | Error clears |
| 5 | Change Priority to "3 - Moderate" | Comments no longer mandatory, asterisk removed |

**Expected Outcome:** PASS  
**Policy Triggered:** `High Priority - Comments Mandatory`

---

## Test Case TC-003 – State = Closed makes Comments mandatory AND read-only

**UI Policy Tested:** Policy 3

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Open New Incident form | Comments is normal text area (editable) |
| 2 | Select State = "Closed" | Comments field turns **gray** (read-only styling) |
| 3 | Attempt to type in Comments | No input accepted — field is read-only |
| 4 | Click Submit | Error: "Comments is mandatory" (field is empty and read-only) |
| 5 | Change State to "Resolved" | Comments field becomes editable again |
| 6 | Type in Comments, set State back to Closed | Form submits (comments were pre-filled) |

**Expected Outcome:** PASS  
**Policy Triggered:** `Closed State - Comments Mandatory Read-only`

**Note:** In a real workflow, the Resolve Notes / Comments should be filled **before** setting State = Closed. The read-only lock prevents tampering after closure.

---

## Test Case TC-004 – Multiple policies active simultaneously

**UI Policies Tested:** Policy 1, 2, 3

| Step | Action | Expected Result |
|------|--------|-----------------|
| 1 | Select Category = "Hardware" | Subcategory visible + mandatory |
| 2 | Select Priority = "2 - High" | Comments mandatory |
| 3 | Select State = "Closed" | Comments mandatory + read-only (Policy 3 overrides Policy 2) |
| 4 | All three conditions active at once | Subcategory mandatory, Comments mandatory + read-only |
| 5 | Submit form | Errors on Subcategory (if empty) and Comments (if empty) |

**Expected Outcome:** PASS — policies stack correctly

---

## Test Case TC-005 – Form submission with all mandatory fields filled (Happy Path)

| Step | Input | Expected |
|------|-------|----------|
| Short Description | "Laptop screen cracked" | Accepted |
| Category | Hardware | Subcategory becomes visible + mandatory |
| Subcategory | Laptop | Accepted |
| Priority | 2 - High | Comments becomes mandatory |
| State | In Progress | No extra policies triggered |
| Comments | "User dropped laptop on floor" | Accepted |
| Submit | — | Incident created, INC number generated |

**Expected Outcome:** PASS — form submits, no validation errors

---

## Test Case TC-006 – Submit with ALL mandatory fields empty

| Step | Action | Expected |
|------|--------|----------|
| 1 | Open blank form | — |
| 2 | Click Submit immediately | Errors on: Short Description, Category, Priority, State |
| 3 | Count errors | 4 required-field errors visible |

**Expected Outcome:** PASS — baseline mandatory fields enforced

---

## Test Case TC-007 – Update Set committed correctly (migration test)

| Step | Check | Expected |
|------|-------|----------|
| 1 | Navigate to System UI > UI Policies on target | 4 policies visible |
| 2 | Open "Hardware - Subcategory Mandatory" | Condition = Category is Hardware; Action = subcategory mandatory |
| 3 | Open "Closed State - Comments Mandatory Read-only" | Read Only = true on comments action |
| 4 | Test Policy 3 on target | Comments read-only when State = Closed |
| 5 | Check Update Set state | State = Committed |

**Expected Outcome:** PASS — all 4 policies migrated correctly

---

## Test Case TC-008 – Reverse if False behavior

| Step | Action | Expected |
|------|--------|----------|
| 1 | Select Category = Hardware | Subcategory mandatory |
| 2 | Change Category to Network | Subcategory hidden, NOT mandatory |
| 3 | Select Priority = High | Comments mandatory |
| 4 | Change Priority to Low | Comments NOT mandatory |
| 5 | Select State = Closed | Comments mandatory + read-only |
| 6 | Change State to New | Comments editable, NOT mandatory (from Policy 3) |

**Expected Outcome:** PASS — Reverse if False correctly undoes all policy effects

---

## Summary Table

| TC | Description | Policy | Expected | Notes |
|----|-------------|--------|----------|-------|
| TC-001 | Hardware → Subcategory mandatory | P1, P4 | PASS | Reverse if False verified |
| TC-002 | High Priority → Comments mandatory | P2 | PASS | Reverse if False verified |
| TC-003 | Closed State → Comments read-only | P3 | PASS | Read-only lock verified |
| TC-004 | Multiple policies simultaneously | P1+P2+P3 | PASS | No conflicts |
| TC-005 | Full valid submission | All | PASS | Happy path |
| TC-006 | All fields empty submission | Base | PASS | 4 errors shown |
| TC-007 | Update Set migration verified | N/A | PASS | All 4 policies on target |
| TC-008 | Reverse if False behavior | All | PASS | Clean rollback |

---

## Known Limitations

1. UI Policies are **client-side only**. A user who bypasses the browser (e.g., REST API calls) will not be subject to these policies. Pair with a **Business Rule** for server-side enforcement in production.
2. Read-only fields set by UI Policy can still be submitted with empty values **if the user submits before the policy fires** (e.g., very slow network). Use a Before Submit Client Script as a fallback.
3. The `subcategory` field on the real `incident` table is a **dependent field** — choices are filtered by `category`. Ensure category/subcategory choice lists are configured on the `sys_choice` table.
