# WRLAMS — Role-Based Access Control Reference

> **System**: Western Railway Land Acquisition Management System (WRLAMS)  
> **Source**: [config.php](file:///Applications/XAMPP/xamppfiles/htdocs/wrlams/config.php) · [wrAction.php](file:///Applications/XAMPP/xamppfiles/htdocs/wrlams/action/wrAction.php) · [sidebarmenu.php](file:///Applications/XAMPP/xamppfiles/htdocs/wrlams/includes/sidebarmenu.php)

---

## Overview — 9 Roles, 3 Pillars

WRLAMS uses a **fixed role hierarchy** with 9 roles organized into 3 functional pillars:

| Pillar | Roles | Purpose |
|---|---|---|
| **Administration** | Super Admin | Full system control |
| **Engineering** | Eng Dept User → Unit Office Admin → Chief Engineer → Deputy Chief Engineer | Project creation, geography, and field supervision |
| **Finance** | Finance Admin → Finance Maker → Finance Checker → CALA Admin | Award data, beneficiary management, review, and payment |

```mermaid
graph TD
    SA["🔑 Super Admin (1)"]
    SA --> EDU["🏗️ Engineering Dept User (2)"]
    SA --> FA["💰 Finance Admin (6)"]
    EDU --> CE["👷 Chief Engineer (4)"]
    UOA["🏢 Unit Office Admin (3)"]
    UOA --> DCE["👷‍♂️ Deputy Chief Engineer (5)"]
    UOA --> FM2["Finance Maker"]
    UOA --> FC2["Finance Checker"]
    FA --> FM["📝 Finance Maker (7)"]
    FA --> FC["✅ Finance Checker (8)"]
    FA --> CA["🏛️ CALA Admin (9)"]
```

---

## 1. Super Admin (Role ID: 1, Level: 1)

**Slug**: `super_admin`  
**Purpose**: God-mode system administrator with unrestricted access to every module and action.

### Data Scope
- **No geography or project scope filter** — sees ALL projects, award data, and beneficiaries across all units.

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ✅ |
| Master Data | ✅ |
| Unit Offices | ✅ |
| Chief Engineers | ✅ |
| Projects | ✅ |
| Finance | ✅ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **Create Users** — Eng Dept User, Finance Admin | ✅ |
| **Toggle User Status** (activate/deactivate) | ✅ |
| **Create/Edit/Toggle Unit Offices** | ✅ |
| **Assign Unit Office Geography** | ✅ |
| **Create/Edit/Publish Projects** | ✅ |
| **Map Units, CEs, DCEs to Projects** | ✅ |
| **Upload Project Documents** (DPR, Sanction, KMZ) | ✅ |
| **Save Project Geography/Demography** | ✅ |
| **Save Land Estimates** | ✅ |
| **Master Data — Add/Edit Categories** (Land, Asset) | ✅ |
| **Set Project Compensation Rates** | ✅ |
| **Upload Gazette Notifications** | ✅ |
| **Upload Award PDF / Excel** | ✅ |
| **Edit Award Data** | ✅ |
| **Add/Update/Deactivate Beneficiaries** | ✅ |
| **Upload Beneficiary Documents** | ✅ |
| **Submit Beneficiaries for Review** | ✅ |
| **Review Beneficiaries** (acts as Admin reviewer) | ✅ |
| **Process Payments** (initiate ENET disbursement) | ✅ |
| **Mark/Resolve Dispute Cases** | ✅ |
| **Upload Mutation Documents** (post-payment) | ✅ |
| **Create CALA Accounts** (via Finance Admin path) | ✅ |
| **Map/Remove CALA → Projects** | ✅ |
| **Toggle CALA Account Status** | ✅ |
| **Set Interest %** on projects | ✅ |
| **CE/Unit/DCE Geography assignment** | ✅ |

> [!IMPORTANT]
> Super Admin is the only role that can **set the Interest Percent** (`InterestPercent`) field on projects. Other roles see it as read-only.

---

## 2. Engineering Department User (Role ID: 2, Level: 3)

**Slug**: `eng_dept_user`  
**Purpose**: Top-level engineering authority from the Western Railway Engineering Department. Manages the **project lifecycle** from creation to publication, organizes unit offices, and manages chief engineer assignments.

### Data Scope
- **No geography or project scope filter** — sees ALL projects (same as Super Admin).

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ✅ |
| Master Data | ✅ |
| Unit Offices | ✅ |
| Chief Engineers | ✅ |
| Projects | ✅ |
| Finance | ❌ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **Create Users** — Chief Engineer only | ✅ |
| **Create/Edit/Toggle Unit Offices** | ✅ |
| **Assign Unit/CE Geography** | ✅ |
| **Create/Edit/Publish Projects** | ✅ |
| **Map/Remove Units, CEs to Projects** | ✅ |
| **Upload Project Documents** | ✅ |
| **Save Project Geography** | ✅ |
| **Save Land Estimates** | ✅ |
| **Master Data Categories (add/edit)** | ✅ |
| **Set Interest %** on projects | ✅ |
| Award Data / Beneficiary management | ❌ |
| Finance / Payments | ❌ |
| CALA Account management | ❌ |

> [!NOTE]
> The Eng Dept User is the **project architect** — they build the project skeleton (geography, units, CEs, rates, documents) so that the finance pillar can populate it with award data and beneficiaries.

---

## 3. Unit Office Admin (Role ID: 3, Level: 4)

**Slug**: `unit_office_admin`  
**Purpose**: Administrative head of a specific **Unit Office** (e.g., Vadodara Division). Manages DCE assignments and oversees the financial users at the unit level.

### Data Scope
- **Scoped to their Unit** — only sees projects mapped to their `UnitID` via `wr_project_unit_mapping`.

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ✅ |
| Master Data | ❌ |
| Unit Offices | ❌ |
| Chief Engineers | ❌ |
| Projects | ✅ |
| Finance | ❌ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **Create Users** — DCE, Finance Maker, Finance Checker | ✅ |
| **Map/Remove DCEs to Projects** | ✅ |
| **Upload Award PDF** | ✅ |
| **View Projects** (unit-scoped) | ✅ |
| **View Award Data** (page access) | ✅ |
| **View Beneficiaries** (page access) | ✅ |
| Create/Edit Projects | ❌ |
| Unit Office / CE management | ❌ |
| Master Data | ❌ |
| Finance module | ❌ |
| Submit/Review beneficiaries | ❌ |

> [!TIP]
> The Unit Office Admin acts as the **organizational bridge** between engineering (DCE assignments) and finance (creating Maker/Checker users). They don't directly handle award data or payments.

---

## 4. Chief Engineer (Role ID: 4, Level: 5)

**Slug**: `chief_engineer`  
**Purpose**: A senior engineering officer assigned to specific projects. Primarily a **read/oversight role** — monitors projects and award data within their assigned geography.

### Data Scope
- **Project-scoped** — only sees projects where they are mapped via `wr_project_ce_mapping` (CE → Project).

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ❌ |
| Master Data | ❌ |
| Unit Offices | ❌ |
| Chief Engineers | ❌ |
| Projects | ✅ |
| Finance | ❌ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **View Projects** (CE-scoped) | ✅ |
| All other actions | ❌ |

> [!NOTE]
> The Chief Engineer is assigned a **geography scope** (via `wr_ce_demography`) that defines which villages/tehsils/districts they cover. This demography is managed by the Eng Dept User.

---

## 5. Deputy Chief Engineer (Role ID: 5, Level: 6)

**Slug**: `deputy_chief_engineer`  
**Purpose**: A field-level engineering officer who manages **CALA accounts** and oversees financial operations at the project level. Acts as the link between engineering and finance.

### Data Scope
- **Project-scoped** — only sees projects where they are mapped via `wr_project_dce_mapping` (DCE → Project).

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ❌ |
| Master Data | ❌ |
| Unit Offices | ❌ |
| Chief Engineers | ❌ |
| Projects | ✅ |
| Finance | ❌ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **View Projects** (DCE-scoped) | ✅ |
| **Create CALA Accounts** | ✅ |
| **Toggle CALA Account Status** | ✅ |
| **Map/Remove CALA → Projects** | ✅ |
| Award Data editing | ❌ |
| Beneficiary management | ❌ |
| Payments | ❌ |

> [!IMPORTANT]
> Despite being an "engineering" role, the DCE has a critical **finance-adjacent** power: they are the only non-admin role that can create and manage CALA (Competent Authority for Land Acquisition) bank accounts. These accounts are the **source of payment funds**.

---

## 6. Finance Admin (Role ID: 6, Level: 4)

**Slug**: `finance_admin`  
**Purpose**: Senior finance authority at the unit level. Oversees all financial workflows — the **Maker-Checker-Admin review pipeline** — and has the final say on payment initiation.

### Data Scope
- **Scoped to their Unit** — only sees projects mapped to their `UnitID` via `wr_project_unit_mapping`.

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ✅ |
| Master Data | ❌ |
| Unit Offices | ❌ |
| Chief Engineers | ❌ |
| Projects | ✅ |
| Finance | ✅ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **Create Users** — Finance Maker, Finance Checker, CALA Admin | ✅ |
| **View Finance Dashboard** (CALA accounts, disbursement stats) | ✅ |
| **Review Beneficiaries** (acts as **Admin reviewer** — final approval/rejection/query) | ✅ |
| **Process Payments** (initiate ENET disbursement) | ✅ |
| **CALA Account management** (toggle, map/remove) | ✅ |
| **View Award Data / Beneficiaries** | ✅ |
| Award Data editing | ❌ |
| Upload Award PDF/Excel | ❌ |
| Add/Update Beneficiaries | ❌ |
| Submit for Review (Maker action) | ❌ |

> [!IMPORTANT]
> Finance Admin is the **final gatekeeper** in the review pipeline. They perform the **Admin Review** step, which gives the `admin_approved` status required before payment can proceed.

---

## 7. Finance Maker (Role ID: 7, Level: 5)

**Slug**: `finance_maker`  
**Purpose**: The **data entry workhorse** of the finance pillar. Creates and manages award data, beneficiaries, and submits records for review.

### Data Scope
- **Scoped to their Unit** — only sees projects mapped to their `UnitID` via `wr_project_unit_mapping`.

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ❌ |
| Master Data | ❌ |
| Unit Offices | ❌ |
| Chief Engineers | ❌ |
| Projects | ✅ |
| Finance | ✅ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **Set Project Compensation Rates** | ✅ |
| **Upload Gazette Notifications** | ✅ |
| **Upload Award PDF** | ✅ |
| **Upload Award Excel (bulk import)** | ✅ |
| **Edit Award Data** (survey number, CALA account) | ✅ |
| **Add Beneficiaries** (manual entry) | ✅ |
| **Update Beneficiary Data** | ✅ |
| **Deactivate Beneficiaries** (soft delete) | ✅ |
| **Upload Beneficiary Documents** | ✅ |
| **Submit Beneficiaries for Review** (→ to Checker) | ✅ |
| **Mark/Resolve Dispute Cases** | ✅ |
| **Upload Mutation Documents** (post-payment) | ✅ |
| **Set Interest Effective Dates** (From/To) | ✅ |
| **View Finance Dashboard** | ✅ |
| Review Beneficiaries (Checker/Admin action) | ❌ |
| Process Payments | ❌ |
| Create Users | ❌ |
| Create/Edit Projects | ❌ |

> [!TIP]
> The Finance Maker is the role that **enters all the real data** — beneficiary names, bank details, land areas, compensation amounts. They prepare records and hit "Submit for Review" to push them to the Checker.

---

## 8. Finance Checker (Role ID: 8, Level: 5)

**Slug**: `finance_checker`  
**Purpose**: The **first-level reviewer** in the Maker-Checker-Admin pipeline. Reviews beneficiary data submitted by the Maker and either approves (sends to Admin), rejects, or queries back to Maker.

### Data Scope
- **Scoped to their Unit** — only sees projects mapped to their `UnitID` via `wr_project_unit_mapping`.

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ❌ |
| Master Data | ❌ |
| Unit Offices | ❌ |
| Chief Engineers | ❌ |
| Projects | ✅ |
| Finance | ✅ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **Review Beneficiaries** (Checker level: approve → `checker_approved`, reject → `checker_rejected`, query → `checker_query`) | ✅ |
| **View Finance Dashboard** | ✅ |
| **View Award Data / Beneficiaries** | ✅ |
| Edit/Add/Upload Award Data | ❌ |
| Add/Update Beneficiaries | ❌ |
| Submit for Review | ❌ |
| Process Payments | ❌ |
| Create Users | ❌ |

> [!NOTE]
> The Checker **can only act on** beneficiaries in `submitted` or `admin_rejected` status. Their approval pushes the record to the Finance Admin for final review.

---

## 9. CALA Admin (Role ID: 9, Level: 5)

**Slug**: `cala_admin`  
**Purpose**: The **CALA (Competent Authority for Land Acquisition)** administrator. Manages master data, sets project rates, and handles the full beneficiary data lifecycle — effectively doing the same data entry work as the Finance Maker, but with additional master data privileges.

### Data Scope
- **CALA Account-scoped** — sees projects linked to their CALA account's geography (state/district) via `wr_cala_accounts` ↔ `wr_unit_office_demography` ↔ `wr_project_unit_mapping`.

### Sidebar Menu Access
| Menu Item | Access |
|---|:---:|
| Dashboard | ✅ |
| Manage Users | ❌ |
| Master Data | ✅ |
| Unit Offices | ❌ |
| Chief Engineers | ❌ |
| Projects | ✅ |
| Finance | ✅ |

### Key Permissions

| Action | Allowed |
|---|:---:|
| **Master Data — Add/Edit Categories** (Land, Asset) | ✅ |
| **Set Project Compensation Rates** | ✅ |
| **Upload Gazette Notifications** | ✅ |
| **Upload Award PDF / Excel** | ✅ |
| **Edit Award Data** | ✅ |
| **Add/Update/Deactivate Beneficiaries** | ✅ |
| **Upload Beneficiary Documents** | ✅ |
| **Submit Beneficiaries for Review** | ✅ |
| **Mark/Resolve Dispute Cases** | ✅ |
| **Upload Mutation Documents** | ✅ |
| **Set Interest Effective Dates** (From/To) | ✅ |
| **Process Payments** | ✅ |
| **View Finance Dashboard** | ✅ |
| Review Beneficiaries (Checker/Admin) | ❌ |
| Create Users | ❌ |
| Create/Edit Projects | ❌ |

> [!TIP]
> CALA Admin is essentially a **super-powered Finance Maker** — they have all the Maker's data entry abilities plus Master Data management and payment processing. The key difference is their geography scope is tied to their CALA account, not a unit office.

---

## Beneficiary Review Workflow (Maker → Checker → Admin)

This is the core approval pipeline for beneficiary records:

```mermaid
stateDiagram-v2
    [*] --> draft: Beneficiary Created
    draft --> submitted: Maker/CALA submits
    submitted --> checker_approved: Checker approves
    submitted --> checker_rejected: Checker rejects
    submitted --> checker_query: Checker queries
    checker_rejected --> draft: Maker revises
    checker_query --> draft: Maker revises
    checker_approved --> admin_approved: Finance Admin approves
    checker_approved --> admin_rejected: Finance Admin rejects
    checker_approved --> admin_query: Finance Admin queries
    admin_rejected --> submitted: Checker re-reviews
    admin_query --> submitted: Checker re-reviews
    admin_approved --> payment_pending: Ready for payment
    payment_pending --> payment_processing: Payment initiated
    payment_processing --> payment_success: ENET confirms
    payment_processing --> payment_failed: ENET fails
```

| Step | Who Does It | From Status | To Status |
|---|---|---|---|
| **Create/Edit** | Finance Maker, CALA Admin | — | `draft` |
| **Submit for Review** | Finance Maker, CALA Admin | `draft`, `checker_rejected`, `checker_query`, `admin_rejected`, `admin_query` | `submitted` |
| **Checker Approve** | Finance Checker | `submitted`, `admin_rejected` | `checker_approved` |
| **Checker Reject** | Finance Checker | `submitted`, `admin_rejected` | `checker_rejected` |
| **Checker Query** | Finance Checker | `submitted`, `admin_rejected` | `checker_query` |
| **Admin Approve** | Finance Admin | `checker_approved` | `admin_approved` |
| **Admin Reject** | Finance Admin | `checker_approved` | `admin_rejected` |
| **Admin Query** | Finance Admin | `checker_approved` | `admin_query` |
| **Initiate Payment** | Finance Admin, CALA Admin | `admin_approved` + `PaymentStatus = pending` | `payment_processing` |

---

## User Creation Hierarchy

Who can create whom — defined in [config.php:175-180](file:///Applications/XAMPP/xamppfiles/htdocs/wrlams/config.php#L175-L180):

| Creator Role | Can Create |
|---|---|
| **Super Admin** | Engineering Dept User, Finance Admin |
| **Engineering Dept User** | Chief Engineer |
| **Unit Office Admin** | Deputy Chief Engineer, Finance Maker, Finance Checker |
| **Finance Admin** | Finance Maker, Finance Checker, CALA Admin |

> [!NOTE]
> Chief Engineer, Deputy Chief Engineer, Finance Maker, Finance Checker, and CALA Admin are **leaf roles** — they cannot create any other users.

---

## Cross-Reference Matrix — Actions × Roles

| Action | SA | EDU | UOA | CE | DCE | FA | FM | FC | CA |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Create/Edit Projects | ✅ | ✅ | — | — | — | — | — | — | — |
| Publish Projects | ✅ | ✅ | — | — | — | — | — | — | — |
| Manage Unit Offices | ✅ | ✅ | — | — | — | — | — | — | — |
| Manage CE Geography | ✅ | ✅ | — | — | — | — | — | — | — |
| Map DCE to Projects | ✅ | — | ✅ | — | — | — | — | — | — |
| Create CALA Accounts | — | — | — | — | ✅ | ✅ | — | — | — |
| CALA Project Mapping | ✅ | — | — | — | ✅ | ✅ | — | — | — |
| Master Data (Categories) | ✅ | ✅ | — | — | — | — | — | — | ✅ |
| Set Project Rates | ✅ | — | — | — | — | — | ✅ | — | ✅ |
| Upload Award PDF | ✅ | — | ✅ | — | — | — | ✅ | — | ✅ |
| Upload Award Excel | ✅ | — | — | — | — | — | ✅ | — | ✅ |
| Edit Award Data | ✅ | — | — | — | — | — | ✅ | — | ✅ |
| Add/Update Beneficiaries | ✅ | — | — | — | — | — | ✅ | — | ✅ |
| Submit for Review | ✅ | — | — | — | — | — | ✅ | — | ✅ |
| Review (Checker) | ✅ | — | — | — | — | — | — | ✅ | — |
| Review (Admin) | ✅ | — | — | — | — | ✅ | — | — | — |
| Process Payments | ✅ | — | — | — | — | ✅ | — | — | ✅ |
| Mark/Resolve Disputes | ✅ | — | — | — | — | — | ✅ | — | ✅ |
| Upload Mutations | ✅ | — | — | — | — | — | ✅ | — | ✅ |
| Set Interest % | ✅ | ✅ | — | — | — | — | — | — | — |
| Set Interest Dates | ✅ | — | — | — | — | — | ✅ | — | ✅ |
| Create Users | ✅ | ✅ | ✅ | — | — | ✅ | — | — | — |
| View Finance Module | ✅ | — | — | — | — | ✅ | ✅ | ✅ | ✅ |

**Legend**: SA = Super Admin, EDU = Eng Dept User, UOA = Unit Office Admin, CE = Chief Engineer, DCE = Deputy Chief Engineer, FA = Finance Admin, FM = Finance Maker, FC = Finance Checker, CA = CALA Admin
