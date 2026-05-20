# Power Automate Flow Documentation

## Contract Onboarding Task Automation Flow

---

## 1. Overview

| Property | Details |
|----------|---------|
| **Flow Name** | Contract Onboarding Task Automation |
| **Platform** | Microsoft Power Automate |
| **Organization** | Deutsche Börse |
| **SharePoint Site** | `https://deutscheboerse.sharepoint.com/sites/sp0757/internal` |
| **Purpose** | Automates sequential task creation and progression for contract lifecycle management cases in SharePoint |
| **Version** | 1.0.0.0 |

### What This Flow Does
This flow **monitors a SharePoint task list** and automatically creates the **next task** in a predefined sequence whenever a task is approved. It supports **four case types**, each with its own task workflow:
- **Contract** (Onboarding)
- **Archive**
- **Termination**
- **Merger**

When all tasks in a case are completed, the flow **automatically marks the parent case as "Completed"** in SharePoint.

---

## 2. Connections & Dependencies

| Connection | Type | Purpose |
|------------|------|---------|
| `shared_sharepointonline` | SharePoint Online | Read/Write tasks and cases |
| `shared_office365` | Office 365 Outlook | Send failure notification emails |

### SharePoint Lists Used

| List | List ID | Purpose |
|------|---------|---------|
| **Task List** | `2d529f60-77ac-4075-af58-2e4322b376ad` | Stores individual workflow tasks |
| **Case List** | `cc6bf328-3670-4cdc-9d6a-6a8f73c75e00` | Stores parent case records |

---

## 3. Trigger

### When an Item is Created or Modified

| Property | Value |
|----------|-------|
| **Type** | SharePoint — Get On Updated Items |
| **List** | Task List (`2d529f60-77ac-4075-af58-2e4322b376ad`) |
| **Polling Interval** | Every **1 Minute** |

### Trigger Conditions (Both must be true)
| # | Condition | Description |
|---|-----------|-------------|
| 1 | `TaskApproved = "Yes"` | Only fires when a task has been approved |
| 2 | `Task ≠ "Finished"` | Ignores already-finished tasks |

> **Summary:** The flow runs every minute and only processes items where a task has been **approved** but is **not yet finished**.

---

## 4. Variables Initialized

| Variable Name | Type | Source | Description |
|---------------|------|--------|-------------|
| `varCaseId` | String | Trigger body | ID of the linked Case (BP ID) |
| `intTaskorder` | Integer | Trigger body | Current task order number |
| `varContractExists` | String | Trigger body | Decision: does contract already exist? (`Yes`/`No`) |
| `varBranch` | String | Trigger body | Branch decision (`Addition` / `Replacement`) |
| `varCaseType` | String | Trigger body | Type of case (`Contract`, `Archive`, `Termination`, `Merger`) |
| `varTasks` | Array | Hardcoded | Task sequence for Contract Onboarding |
| `varTasksArchive` | Array | Hardcoded | Task sequence for Archive cases |
| `varTaskTermination` | Array | Hardcoded | Task sequence for Termination cases |
| `varTaskMerger` | Array | Hardcoded | Task sequence for Merger cases |

---

## 5. Task Definitions

### 5.1 Contract Onboarding Tasks (`varTasks`)

| Order | Task Type | Task Name | Description | Branch |
|-------|-----------|-----------|-------------|--------|
| 10 | CRM7 | Look up the customer account in CRM7 | Locate the customer in CRM7 using provided details | — |
| 20 | Decision | Does a contract with the same service already exist? | Select Yes/No in ContractExistDecision | ContractExists |
| 30 | Decision | Decide if the document is an addition or replacement | Select Addition or Replacement in BranchDecision | Branch |
| 40 | CRM7 | Create new contract entry and Configure new contract in CRM7 (Addition) | Add the new contract entry in CRM7 | Addition |
| 50 | Sirion | Look up and Update metadata of the contract document (Addition) in Sirion | Search and update metadata in Sirion | Addition |
| 60 | CRM7 | Create new contract entry, Configure and Update old contract entry in CRM7 (Replacement) | Create the replacement contract entry in CRM7 | Replacement |
| 70 | Sirion | Look up and Update metadata of the old contract document in Sirion | Find the old contract record in Sirion | Replacement |
| 80 | Sirion | Look up and Update metadata of the new contract document in Sirion | Locate the new replacement contract in Sirion | Replacement |
| 90 | Final Activation | Proceed with Final Activation in CRM7 | This task is successfully completed | Finished |

---

### 5.2 Archive Tasks (`varTasksArchive`)

| Order | Task Type | Task Name | Description |
|-------|-----------|-----------|-------------|
| 10 | Lookup CRM7 | Look up respective service entry in CRM7 | Confirm correct service record |
| 20 | Open in Sirion | Open relevant contract in Sirion | Navigate to the contract |
| 30 | Upload Document | Upload the document under the right folder | Place document in correct Sirion folder |
| 40 | Set Properties | Configure & save document file properties | Set metadata/properties correctly |
| 50 | Finished | Task is Completed | This task is successfully completed |

---

### 5.3 Termination Tasks (`varTaskTermination`)

| Order | Task Type | Task Name | Description |
|-------|-----------|-----------|-------------|
| 20 | Update CRM7 | Update contract in CRM7 | Apply termination in CRM7 |
| 30 | Update and Upload Termination in Sirion | Update the contract in Sirion | Reflect termination in Sirion system |
| 40 | Final Cancellation | Task is Completed | This task is successfully completed |

---

### 5.4 Merger Tasks (`varTaskMerger`)

| Order | Task Type | Task Name | Description |
|-------|-----------|-----------|-------------|
| 10 | Identify in CRM7 | Identify both companies & survivor in CRM7 | Determine survivor entity |
| 20 | Summarize Contracts | Summarize all relevant contracts | Compile list for movement |
| 30 | Feedback to AM | Provide impact feedback to AM | Communicate contract impacts |
| 40 | MDM Merge | Carry out merger from MDM perspective | Update master data mappings |
| 50 | Move in Sirion | Move relevant contracts in Sirion & add notes | Reassign to survivor company |
| 60 | Move in CRM7 | Move relevant contracts in CRM7 & add notes | Reassign and document |
| 70 | SEPA Mandate | New SEPA mandate | Collect and store new mandate |
| 80 | Receive from AM | Receive SEPA mandate from AM | Collect signed mandate |
| 90 | Forward to SEPA | Forward info to SEPA | Submit to SEPA team |
| 100 | Finished | Task is Completed | This task is successfully completed |

---

## 6. Main Logic Flow

### 6.1 High-Level Flow Diagram

```
Trigger (Item Modified & TaskApproved = Yes)
        │
        ▼
Initialize Variables (varCaseId, intTaskorder, varContractExists,
                      varBranch, varCaseType, Task Arrays)
        │
        ▼
Switch on varCaseType
  ├── "Contract"   → Contract Logic (with branching)
  ├── "Archive"    → Archive Logic
  ├── "Termination"→ Termination Logic
  └── "Merger"     → Merger Logic
        │
        ▼
  [On Failure / Timeout / Skip]
        │
        ▼
Send Failure Email Notification
```

---

### 6.2 Contract Case Logic (Detailed)

```
Switch Case: "Contract"
        │
        ▼
ConditionA: Is TaskOrder = 10?
   │
   ├── YES → Filter Task Order 20 → Create Next Task → Terminate (Success)
   │
   └── NO
        │
        ▼
   ConditionB: Is TaskOrder = 20 OR 30?
        │
        ├── YES (Decision Task)
        │        │
        │        ▼
        │   ConditionC: ContractExists = "No" OR Branch = "Addition"?
        │        │
        │        ├── YES → Filter Addition Branch Tasks
        │        │          → Create First Addition Task
        │        │
        │        └── NO
        │               │
        │               ▼
        │          ConditionD: Branch = "Replacement"?
        │               │
        │               ├── YES → Filter Replacement Branch Tasks
        │               │          → Create First Replacement Task
        │               │
        │               └── NO → Filter Task Order 30
        │                         → Create Task 30 (Branch Decision)
        │
        └── NO (Regular sequential task)
                 │
                 ▼
            Filter next task (order > current, within same branch range)
                 │
                 ▼
            Create Next Task in SharePoint
                 │
                 ▼
            Is new task Order = 90 (Final)?
                 │
                 ├── YES → Get Case Item → Update Case Status = "Completed"
                 │          Set CRM7ContractActive = false
                 │          Set WaitingforFeedbackAM = false
                 │          → Terminate (Success)
                 │
                 └── NO  → End (wait for next trigger)
```

---

### 6.3 Archive Case Logic

```
Switch Case: "Archive"
        │
        ▼
Filter Task where Order = current TaskOrder + 10
        │
        ▼
Create Next Task in SharePoint
        │
        ▼
Is new task Order = 30 (Upload Document)?
        │
        ├── YES → Get Case Item → Update Case Status = "Completed"
        │
        └── NO  → End
```

> ⚠️ **Note:** The Archive completion condition checks for TaskOrder = 30, which appears to be a potential configuration point to review — it may be intended to trigger at the final task (Order 50).

---

### 6.4 Termination Case Logic

```
Switch Case: "Termination"
        │
        ▼
Filter Task where Order = current TaskOrder + 10
        │
        ▼
Create Next Task in SharePoint
        │
        ▼
Is new task Order = 40 (Final Cancellation)?
        │
        ├── YES → Get Case Item → Update Case Status = "Completed"
        │          Set CRM7ContractActive = false
        │          Set WaitingforFeedbackAM = false
        │
        └── NO  → End
```

---

### 6.5 Merger Case Logic

```
Switch Case: "Merger"
        │
        ▼
Filter Task where Order = current TaskOrder + 10
        │
        ▼
Create Next Task in SharePoint
        │
        ▼
Is new task Order = 90 (Forward to SEPA)?
        │
        ├── YES → Get Case Item → Update Case Status = "Completed"
        │          Set CRM7ContractActive = false
        │          Set WaitingforFeedbackAM = false
        │
        └── NO  → End
```

---

## 7. SharePoint Item Fields Reference

### Task List Fields (Written by Flow)

| Field Name | Type | Description |
|------------|------|-------------|
| `Title` | Text | Task name |
| `TaskApproved` | Choice | Approval status (`Please Select` / `Yes`) |
| `TaskOrder` | Number | Sequence order number |
| `Task` | Choice | Task type identifier |
| `TaskDescription` | Rich Text | Task instructions (HTML formatted) |
| `CaseType` | Text | Type of case |
| `Case_x0020_ID` | Lookup | Reference to parent Case |
| `CreatedByFlow` | Boolean | Flag: created by automation (`true`) |
| `CRM_x0020_Contract_x0020_ID` | Text | CRM contract reference |
| `ContractExistDecision` | Choice | `Please Select` / `Yes` / `No` |
| `BranchDecision` | Choice | `Please Select` / `Addition` / `Replacement` |

### Case List Fields (Updated by Flow on Completion)

| Field Name | Type | Value Set | Description |
|------------|------|-----------|-------------|
| `Title` | Text | Preserved | Case title |
| `BPID` | Text | Preserved | Business Partner ID |
| `Status` | Choice | `Completed` | Case status |
| `CRM7ContractActive` | Boolean | `false` | CRM7 contract activity flag |
| `WaitingforFeedbackAM` | Boolean | `false` | AM feedback pending flag |

---

## 8. Error Handling

### Failure Scope
If the **Main Logic scope** results in:
- ❌ **Failed**
- ⏱️ **Timed Out**
- ⏭️ **Skipped**

The flow automatically sends a **high-priority email notification**.

### Failure Email Details

| Property | Value |
|----------|-------|
| **To** | `ceren.suzan.girgic@deutsche-boerse.com` |
| **Subject** | `Action Required for Case ID: {CaseID}` |
| **Priority** | High |
| **Content** | Case ID, Title, Case Type, Branch, Link to Task List |
| **Task List Link** | [Contract Onboarding Tasks](https://deutscheboerse.sharepoint.com/sites/sp0757/internal/Lists/Contract%20Onboarding%20Tasks%20NEW/AllItems.aspx) |

---

## 9. Business Rules Summary

| Rule | Description |
|------|-------------|
| **Task Approval Gate** | Flow only progresses when `TaskApproved = Yes` |
| **Task Sequence** | Tasks follow strict numerical order (increments of 10) |
| **Branch Decision** | At Order 20/30, flow branches based on `ContractExists` and `BranchDecision` |
| **Addition Path** | If no existing contract OR Branch = Addition → Follow Addition tasks (40, 50) |
| **Replacement Path** | If Branch = Replacement → Follow Replacement tasks (60, 70, 80) |
| **Auto-Completion** | When final task is created, parent case is automatically set to `Completed` |
| **Flow Flag** | All flow-created tasks have `CreatedByFlow = true` |
| **Finished Guard** | Tasks with `Task = Finished` are excluded from trigger |

---

## 10. Assumptions & Limitations

| # | Item |
|---|------|
| 1 | The flow polls every **1 minute** — there may be up to 60 seconds delay between task approval and next task creation |
| 2 | Only **one task** is created per flow run (next in sequence) |
| 3 | Task arrays are **hardcoded** in the flow — changes require flow modification |
| 4 | Failure emails go to a **single fixed recipient** |
| 5 | The flow relies on `TaskOrder` being correctly set on each item |
| 6 | Archive completion triggers at Order **30** — verify if this is intentional |

---

## 11. Glossary

| Term | Definition |
|------|-----------|
| **CRM7** | Customer Relationship Management system used by Deutsche Börse |
| **Sirion** | Contract lifecycle management platform |
| **MDM** | Master Data Management |
| **AM** | Account Manager |
| **SEPA** | Single Euro Payments Area — EU payment mandate system |
| **BP ID** | Business Partner ID — unique identifier for a case |
| **Branch Decision** | User choice determining whether a contract is an Addition or Replacement |
| **TaskOrder** | Numeric sequence field controlling task progression |

---

*Documentation generated from Power Automate flow definition — Deutsche Börse Contract Lifecycle Automation*