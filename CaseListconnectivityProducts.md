# Power Automate Flow Documentation

## Contract Case Initializer Flow

---

## 1. Overview

| Property | Details |
|----------|---------|
| **Flow Name** | Contract Case Initializer Flow |
| **Platform** | Microsoft Power Automate |
| **Organization** | Deutsche Börse |
| **SharePoint Site** | `https://deutscheboerse.sharepoint.com/sites/sp0757/internal` |
| **Purpose** | Automatically creates the **first task** in a task sequence when a new case is created in SharePoint |
| **Version** | 1.0.0.0 |

### What This Flow Does
This flow acts as the **entry point / kickstarter** for the contract lifecycle automation system. When a **new case is created** in the Case List, this flow:
1. Reads the case details (type, title, service, IDs)
2. Determines the **case type** (Contract, Archive, Termination, Merger)
3. Creates the **first task (Order 10)** in the Task List for that case type
4. Hands off to the **Task Progression Flow** (the previously documented flow) to continue sequencing

> **Relationship to Other Flow:**
> This flow **starts** the task chain → The [Contract Onboarding Task Automation Flow] **continues** it step-by-step as each task gets approved.

---

## 2. Connections & Dependencies

| Connection | Type | Purpose |
|------------|------|---------|
| `shared_sharepointonline` | SharePoint Online | Read new cases & create first task |
| `shared_office365` | Office 365 Outlook | Send failure notification emails |

### SharePoint Lists Used

| List | List ID | Purpose |
|------|---------|---------|
| **Case List** | `cc6bf328-3670-4cdc-9d6a-6a8f73c75e00` | Source — monitors for new cases |
| **Task List** | `2d529f60-77ac-4075-af58-2e4322b376ad` | Destination — first task created here |

---

## 3. Trigger

### When an Item is Created

| Property | Value |
|----------|-------|
| **Type** | SharePoint — Get On New Items |
| **Monitored List** | Case List (`cc6bf328-3670-4cdc-9d6a-6a8f73c75e00`) |
| **Polling Interval** | Every **1 Minute** |
| **Split On** | Each new item processed individually |
| **Trigger Conditions** | None — fires on **every** new case created |

> **Summary:** Every minute, the flow checks for new cases. When found, each new case is processed individually to create its first task.

---

## 4. Variables Initialized

| Variable Name | Internal Name | Type | Source Field | Description |
|---------------|---------------|------|--------------|-------------|
| `varCaseId` | `intCaseId` | Integer | `ID` | SharePoint ID of the new case |
| `varCaseType` | `strCaseType` | String | `CaseType/Value` | Type of case (Contract, Archive, etc.) |
| `varTitle` | `strTitle` | String | `Title` | Case title |
| `varService` | `strService` | String | `Service/Value` | Service associated with the case |
| `varBPID` | `strBPID` | String | `BPID` | Business Partner ID |
| `varMemIdKV` | `strMemIdKV` | String | `MemID_x002f_KV` | Member ID / KV reference |
| `varCRM` | `strCRM` | String | `CRMContractID` | CRM Contract ID |
| `varSirionNo` | `strSirionNo` | String | `CLM_x0020_Contract_x0020_no_x002` | Sirion/CLM contract number |
| `varTasks` | `arrTasks` | Array | *(empty on init)* | Holds the task definition before creation |

### Variable Initialization Order
```
intCaseId → strCaseType → strTitle → strService → 
strBPID → strMemIdKV → strCRM → strSirionNo → arrTasks
```

---

## 5. Main Logic — First Task Created Per Case Type

### 5.1 Flow Overview

```
New Case Created in SharePoint
        │
        ▼
Initialize All Variables
        │
        ▼
Switch on varCaseType
  ├── "Contract"    → Create Task Order 10: Look up customer in CRM7
  ├── "Termination" → Create Task Order 10: Identify customer & contract in CRM7
  ├── "Archive"     → Create Task Order 10: Look up service entry in CRM7
  ├── "Merger"      → Create Task Order 10: Identify both companies & survivor in CRM7
  └── "Others"      → No action taken
        │
        ▼
[On Failure / Timeout / Skip]
        │
        ▼
Send Failure Email Notification
```

---

### 5.2 Case Type: Contract

| Property | Value |
|----------|-------|
| **Action** | Set `varTasks` → Compose → Create SharePoint Task Item |
| **Task Order** | 10 |
| **Task Type** | CRM7 |
| **Task Name** | Look up the customer account in CRM7 |
| **Description** | Locate the customer in CRM7 using provided details |

**Fields Written to Task List:**

| Field | Value |
|-------|-------|
| `Title` | "Look up the customer account in CRM7" |
| `TaskApproved` | Please Select |
| `TaskOrder` | 10 |
| `Task` | CRM7 |
| `TaskDescription` | "Locate the customer in CRM7 using provided details." |
| `CaseType` | Contract |
| `Case_x0020_ID` | `varCaseId` |
| `CreatedByFlow` | true |
| `CRM_x0020_Contract_x0020_ID` | `varCRM` |

---

### 5.3 Case Type: Termination

| Property | Value |
|----------|-------|
| **Action** | Set `varTasks` → Compose → Create SharePoint Task Item |
| **Task Order** | 10 |
| **Task Type** | Identify in CRM7 |
| **Task Name** | Identify customer & contract in CRM7 |
| **Description** | Locate the correct contract in CRM7 |

**Fields Written to Task List:**

| Field | Value |
|-------|-------|
| `Title` | "Identify customer & contract in CRM7" |
| `TaskApproved` | Please Select |
| `TaskOrder` | 10 |
| `Task` | Identify in CRM7 |
| `TaskDescription` | "Locate the correct contract in CRM7." |
| `CaseType` | Termination |
| `Case_x0020_ID` | `varCaseId` |
| `CreatedByFlow` | true |
| `CRM_x0020_Contract_x0020_ID` | `varCRM` |

---

### 5.4 Case Type: Archive

| Property | Value |
|----------|-------|
| **Action** | Set `varTasks` → Compose → Create SharePoint Task Item |
| **Task Order** | 10 |
| **Task Type** | Lookup CRM7 |
| **Task Name** | Look up respective service entry in CRM7 |
| **Description** | Confirm correct service record |

**Fields Written to Task List:**

| Field | Value |
|-------|-------|
| `Title` | "Look up respective service entry in CRM7" |
| `TaskApproved` | Please Select |
| `TaskOrder` | 10 |
| `Task` | Lookup CRM7 |
| `TaskDescription` | "Confirm correct service record." |
| `CaseType` | Archive |
| `Case_x0020_ID` | `varCaseId` |
| `CreatedByFlow` | true |
| `CRM_x0020_Contract_x0020_ID` | `varCRM` |

---

### 5.5 Case Type: Merger

| Property | Value |
|----------|-------|
| **Action** | Set `varTasks` → Compose → Create SharePoint Task Item |
| **Task Order** | 10 |
| **Task Type** | Identify in CRM7 |
| **Task Name** | Identify both companies & survivor in CRM7 |
| **Description** | Determine survivor entity |

**Fields Written to Task List:**

| Field | Value |
|-------|-------|
| `Title` | "Identify both companies & survivor in CRM7" |
| `TaskApproved` | Please Select |
| `TaskOrder` | 10 |
| `Task` | Identify in CRM7 |
| `TaskDescription` | "Determine survivor entity." |
| `CaseType` | Merger |
| `Case_x0020_ID` | `varCaseId` |
| `CreatedByFlow` | true |
| `CRM_x0020_Contract_x0020_ID` | `varCRM` |

---

### 5.6 Case Type: Others

| Property | Value |
|----------|-------|
| **Action** | No action taken |
| **Result** | Flow completes without creating any task |

---

## 6. First Task Summary — All Case Types

| Case Type | Task Order | Task Type | First Task Name |
|-----------|-----------|-----------|-----------------|
| **Contract** | 10 | CRM7 | Look up the customer account in CRM7 |
| **Termination** | 10 | Identify in CRM7 | Identify customer & contract in CRM7 |
| **Archive** | 10 | Lookup CRM7 | Look up respective service entry in CRM7 |
| **Merger** | 10 | Identify in CRM7 | Identify both companies & survivor in CRM7 |
| **Others** | — | — | *(No task created)* |

---

## 7. Error Handling

### Failure Scope
If the **Main Logic scope** results in:
- ❌ **Failed**
- ⏱️ **Timed Out**
- ⏭️ **Skipped**

The flow automatically sends an **email notification**.

### Failure Email Details

| Property | Value |
|----------|-------|
| **To** | `ceren.suzan.girgic@deutsche-boerse.com` |
| **Subject** | `Action Required for Case ID: {CaseID}` |
| **Priority** | Normal |
| **Content Includes** | Case ID, Title, Case Type, Link to Task List |
| **Task List Link** | [Contract Onboarding Tasks](https://deutscheboerse.sharepoint.com/sites/sp0757/internal/Lists/Contract%20Onboarding%20Tasks%20NEW/AllItems.aspx) |

> **Note:** This flow sends **Normal** priority failure emails, whereas the Task Progression Flow sends **High** priority failure emails.

---

## 8. How This Flow Fits in the Overall System

```
┌─────────────────────────────────────────────────────────────┐
│                  OVERALL AUTOMATION SYSTEM                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. User creates a NEW CASE in SharePoint Case List         │
│              │                                              │
│              ▼                                              │
│  2. [THIS FLOW] — Case Initializer Flow                     │
│     • Reads case details                                    │
│     • Creates FIRST TASK (Order 10) in Task List            │
│              │                                              │
│              ▼                                              │
│  3. User approves Task (sets TaskApproved = Yes)            │
│              │                                              │
│              ▼                                              │
│  4. [OTHER FLOW] — Task Progression Flow                    │
│     • Detects approved task                                 │
│     • Creates NEXT TASK in sequence                         │
│     • Repeats until all tasks complete                      │
│              │                                              │
│              ▼                                              │
│  5. Case Status → "Completed" (auto-updated)                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. SharePoint Fields Reference

### Case List Fields (Read by This Flow)

| Field Name | Variable | Type | Description |
|------------|----------|------|-------------|
| `ID` | `varCaseId` | Integer | Unique SharePoint item ID |
| `CaseType/Value` | `varCaseType` | String | Case type (Contract/Archive/Termination/Merger) |
| `Title` | `varTitle` | String | Case title / name |
| `Service/Value` | `varService` | String | Associated service type |
| `BPID` | `varBPID` | String | Business Partner ID |
| `MemID_x002f_KV` | `varMemIdKV` | String | Member ID or KV reference |
| `CRMContractID` | `varCRM` | String | CRM system contract ID |
| `CLM_x0020_Contract_x0020_no_x002` | `varSirionNo` | String | Sirion/CLM contract number |

### Task List Fields (Written by This Flow)

| Field Name | Type | Value | Description |
|------------|------|-------|-------------|
| `Title` | Text | Task name | Descriptive task title |
| `TaskApproved` | Choice | `Please Select` | Initial pending approval state |
| `TaskOrder` | Number | `10` | Always starts at Order 10 |
| `Task` | Choice | Task type | Category of task |
| `TaskDescription` | Rich Text | HTML paragraph | Instructions for task performer |
| `CaseType` | Text | Case type string | Type inherited from parent case |
| `Case_x0020_ID` | Lookup | `varCaseId` | Link back to parent case |
| `CreatedByFlow` | Boolean | `true` | Identifies flow-generated tasks |
| `CRM_x0020_Contract_x0020_ID` | Text | `varCRM` | CRM reference from case |

---

## 10. Key Differences vs. Task Progression Flow

| Feature | This Flow (Initializer) | Task Progression Flow |
|---------|------------------------|----------------------|
| **Trigger** | New case created | Existing task approved |
| **Purpose** | Creates **first** task | Creates **next** task |
| **Task Arrays** | Defined inline per case | Pre-initialized as variables |
| **Branching Logic** | None — always Order 10 | Complex (Addition/Replacement) |
| **Case Completion** | Not handled | Auto-marks case as Completed |
| **Failure Email Priority** | Normal | High |
| **Trigger Conditions** | None | `TaskApproved = Yes` AND `Task ≠ Finished` |

---

## 11. Assumptions & Limitations

| # | Item |
|---|------|
| 1 | The flow polls every **1 minute** — new cases may take up to 60 seconds to get their first task |
| 2 | Only **one task (Order 10)** is created by this flow — all subsequent tasks are handled by the Progression Flow |
| 3 | Case type **"Others"** results in no task being created and no notification sent |
| 4 | Variables `varMemIdKV` and `varSirionNo` are captured but **not currently written** to the task item |
| 5 | All four case types start at **Order 10** regardless of case type |
| 6 | The flow does not validate whether a task already exists before creating one |

---

## 12. Glossary

| Term | Definition |
|------|-----------|
| **Case** | A business record in SharePoint representing a contract lifecycle event |
| **Task** | A work item created in SharePoint representing a step in the process |
| **CRM7** | Customer Relationship Management system used by Deutsche Börse |
| **Sirion / CLM** | Contract Lifecycle Management platform |
| **BP ID** | Business Partner ID — unique identifier for a business partner |
| **Mem ID / KV** | Member ID / KV — internal member reference number |
| **Order 10** | The first step in any task sequence — always the starting point |
| **CreatedByFlow** | Boolean flag marking tasks generated automatically by Power Automate |
| **Case Initializer** | This flow — responsible for bootstrapping the task sequence |
| **Task Progression** | The companion flow that advances tasks after each approval |

---

*Documentation generated from Power Automate flow definition — Deutsche Börse Contract Lifecycle Automation*
*This flow works in conjunction with the **Contract Onboarding Task Automation Flow***