# ServiceNow Demo – Configuration Guide
## Mandatory Field Enforcement Using UI Policies + Update Sets

---

## Overview

| Item | Detail |
|------|--------|
| Table Used | `incident` (existing – no new table created) |
| Method | UI Policies (not Business Rules) |
| Migration | Update Set named "Mandatory Field Enforcement Demo" |
| ServiceNow Version | Compatible with San Diego / Tokyo / Utah / Vancouver |

---

## Application Creation Steps

Since we use the existing **Incident** table, no new application or table is required.  
All configuration is done in **Global** scope (or your target application scope).

### Pre-requisites
- Admin or `ui_policy_admin` role
- Access to `System Update Sets`
- Access to `System UI > UI Policies`

---

## Step 1 – Create the Update Set

**Navigation:** `System Update Sets > Local Update Sets > New`

| Field | Value |
|-------|-------|
| Name | Mandatory Field Enforcement Demo |
| Application | Global |
| Release Date | (today's date) |
| State | In Progress |
| Description | UI Policies enforcing mandatory fields on the Incident table |

Click **Submit** to save.

> **Screenshot placeholder:** Update Set form showing all fields filled before save.

After saving:
1. Open the record
2. Click **"Make This My Current Set"** in the header
3. Confirm: the top-right banner shows the active update set name

---

## Step 2 – UI Policy Configuration

Navigate to: `System UI > UI Policies > New`

---

### UI Policy 1 – Hardware: Subcategory Mandatory

| Property | Value |
|----------|-------|
| Table | incident |
| Short Description | Hardware - Subcategory Mandatory |
| Active | ✓ true |
| On Load | ✓ true |
| Reverse if False | ✓ true |
| Inherit | false |

**Condition:**
```
Category  is  Hardware
```

**UI Policy Action:**
| Field | Mandatory | Visible | Read Only |
|-------|-----------|---------|-----------|
| subcategory | true | true | — |

> **Screenshot placeholder:** UI Policy 1 form with condition and action tabs filled.

---

### UI Policy 2 – High Priority: Comments Mandatory

| Property | Value |
|----------|-------|
| Table | incident |
| Short Description | High Priority - Comments Mandatory |
| Active | ✓ true |
| On Load | ✓ true |
| Reverse if False | ✓ true |

**Condition:**
```
Priority  is  2 - High
```

**UI Policy Action:**
| Field | Mandatory | Visible | Read Only |
|-------|-----------|---------|-----------|
| comments | true | true | — |

> **Screenshot placeholder:** UI Policy 2 with Priority condition highlighted.

---

### UI Policy 3 – Closed State: Comments Mandatory + Read-Only

| Property | Value |
|----------|-------|
| Table | incident |
| Short Description | Closed State - Comments Mandatory Read-only |
| Active | ✓ true |
| On Load | ✓ true |
| Reverse if False | ✓ true |

**Condition:**
```
State  is  Closed   [integer value: 7]
```

**UI Policy Action:**
| Field | Mandatory | Visible | Read Only |
|-------|-----------|---------|-----------|
| comments | true | true | **true** ← important |

> **Screenshot placeholder:** UI Policy 3 action tab showing Read Only = true.

---

### UI Policy 4 – Hardware: Show/Hide Subcategory

| Property | Value |
|----------|-------|
| Table | incident |
| Short Description | Hardware - Show Subcategory Field |
| Active | ✓ true |
| On Load | ✓ true |
| Reverse if False | ✓ true |

**Condition:**
```
Category  is  Hardware
```

**UI Policy Action:**
| Field | Mandatory | Visible | Read Only |
|-------|-----------|---------|-----------|
| subcategory | — | true | — |

*(Reverse if False automatically sets Visible = false for all other categories)*

> **Screenshot placeholder:** Subcategory field hidden on form when Category = Software.

---

## Step 3 – Client Script (Optional)

Required only if you need dynamic subcategory option filtering.

**Navigation:** `System UI > Client Scripts > New`

| Property | Value |
|----------|-------|
| Name | Category Change – Clear Subcategory |
| Table | incident |
| Type | onChange |
| Field Name | category |
| UI Type | All |
| Active | ✓ true |

**Script:**
```javascript
function onChange(control, oldValue, newValue, isLoading) {
    if (isLoading || newValue === '') return;
    // Clear subcategory selection when category changes
    g_form.setValue('subcategory', '');
    g_form.clearMessages();
}
```

---

## Step 4 – Verify Captured Changes

1. Navigate to: `System Update Sets > Local Update Sets`
2. Open "Mandatory Field Enforcement Demo"
3. Scroll to the **Update Set Previews** related list
4. You should see:
   - 4 × `sys_ui_policy` records
   - 4 × `sys_ui_policy_action` records
   - 1 × `sys_script_client` record (if Client Script was created)

> **Screenshot placeholder:** Update Set detail view showing all captured items in related list.

---

## Step 5 – Export to XML

1. Open your Update Set record
2. Click **"Export to XML"** (right-click menu or related links)
3. Save the `.xml` file for transport to the target instance

---

## Step 6 – Import and Preview on Target Instance

**On the TARGET instance:**

1. Navigate to: `System Update Sets > Retrieved Update Sets`
2. Click **"Import Update Set from XML"**
3. Upload the exported XML file
4. Open the imported record
5. Click **"Preview Update Set"**
6. Review the preview log for any conflicts:
   - Green = No issues
   - Yellow = Warning (inspect manually)
   - Red = Conflict (resolve before committing)

> **Screenshot placeholder:** Preview log showing "No problems found."

---

## Step 7 – Commit the Update Set

1. After preview passes, click **"Commit Update Set"**
2. Confirm the dialog
3. State changes: `Loaded` → `Committed`
4. Verify: Navigate to `System UI > UI Policies` on target — your 4 policies should appear

> **Screenshot placeholder:** Update Set record with State = Committed.

---

## Field Reference

| Field | Always Mandatory | Policy-Driven Mandatory | Can Be Read-Only |
|-------|-----------------|------------------------|-----------------|
| short_description | ✓ | — | — |
| category | ✓ | — | — |
| subcategory | — | When category = Hardware | — |
| priority | ✓ | — | — |
| state | ✓ | — | — |
| comments | — | When priority = High OR state = Closed | When state = Closed |

---

## Important Notes

1. **"Reverse if False"** must be enabled on all policies so the mandatory/visible states reset when the condition is no longer true.
2. **"On Load"** must be enabled so the policies apply when editing an existing record that already meets the condition.
3. UI Policies fire **client-side** — they do not replace server-side validation (Business Rules or ACLs).
4. For production, add a matching **Business Rule** to enforce the same constraints server-side (e.g., REST API calls bypass UI Policies).
5. Update Sets migrate **configuration**, not data.
