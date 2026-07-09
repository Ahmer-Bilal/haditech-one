# ERP Architecture — Current State

This document describes what is actually built today in `Dashboard_V26_Stage1_DupeFix.html`, so future work (by Claude or anyone else) starts from facts, not assumptions. It is a snapshot, not a spec — see `CLAUDE.md` for the target vision and non-negotiable rules.

Build tag in file: `APP_BUILD = '2026-07-08.9'` (bump this on every deploy-worthy change).

## 1. What This Actually Is

A single self-contained HTML file (~10,060 lines) implementing a bilingual (Arabic/English, RTL/LTR) **Treasury & Payments Management System** for شركة فالكوم العالمية (Global Falcom Company, CR 4030222065), a Saudi construction company.

Page `<title>`: "نظام إدارة الخزينة والمدفوعات — فالكوم" (Treasury & Payments Management System — Falcom).

This is **one module** of the eventual ERP described in `CLAUDE.md` (Treasury + parts of Accounting + parts of HR). It is not yet organized as the multi-workspace app (Executive Dashboard / Treasury / Accounting / Projects / HR / Reports / Administration) that `CLAUDE.md` envisions — today everything lives in one sidebar with grouped nav labels. See §7 for the gap analysis.

## 2. Technology Stack (Actual, Not Spec'd)

| Layer | What's actually used |
|---|---|
| Markup/CSS | Hand-written HTML + custom CSS (CSS variables, flex/grid). **No Bootstrap 5.** |
| Icons | Tabler Icons webfont (`@tabler/icons-webfont`). **No Font Awesome.** |
| Charts | Chart.js 4.4.4 + hand-rolled inline SVG donut charts (`svgDonutChart`) |
| Tables | Hand-rolled `<table>` render functions with custom search/filter inputs. **No DataTables.** |
| Excel import/export | `xlsx` (SheetJS) 0.18.5 + `exceljs` 4.4.0 |
| Fonts | IBM Plex Sans Arabic (Arabic UI), Inter (Latin/English UI) |
| Backend/persistence | `localStorage` (always) + optional Google Apps Script (`google.script.run`) syncing a JSON blob to Google Drive. No server DB, no PHP, no Node — matches the "everything runs in the browser" rule. The Apps Script `.gs` backend itself is **not in this directory**. |

This is a real deviation from the tech stack section of `CLAUDE.md` (which specifies Bootstrap 5, Font Awesome, DataTables). Nothing here is broken — it's a coherent, working custom design system — but be aware of the mismatch before assuming those libraries are available.

## 3. Persistence Model

- **Storage key:** `localStorage['fin_cfo_v8']` (constant `SK`), holding the entire `DB` object as JSON.
- **Load:** `load()` reads `SK`; falls back to a hardcoded default dataset (`DEF`) if empty/corrupt.
- **Save:** `save()` writes to `localStorage` synchronously, then (if cloud sync has initialized) debounces 200ms and pushes to Drive via `google.script.run.saveDB(...)`.
- **Cloud-as-source-of-truth:** `cloudLoadFresh()` runs on startup, fetches the Drive copy, and **merges** it over local state field-by-field (`Object.assign({}, DB, remote)`) rather than overwriting wholesale — this deliberately protects fields added locally that an older Drive snapshot predates (see inline comment at the function, ~line 1142). Drive still wins for any field it actually has.
- **Backward-compatible schema migration pattern:** new fields are added additively at load time, e.g. `if(!DB.clients)DB.clients=[];`, `if(!DB.legalNotices)DB.legalNotices=[];`, `if(!DB.loans)DB.loans=[];`, `if(!DB.companies)DB.companies=[];`. This is the established pattern for extending `DB` — follow it for any new field instead of changing `DEF` shape in a breaking way, per the "always preserve backward compatibility / preserve localStorage data" rules in `CLAUDE.md`.
- **Backup/restore:** Settings panel exposes manual JSON export (`exportBackup`) and import (`importJson`), plus a destructive `resetDB()`.

## 4. Data Model (`DB` object — top-level fields)

Seeded by the `DEF` constant, then persisted/migrated as above.

**Company/config**
- `companyName`, `companyNameEn`, `crNo`, `molNo`, `companyLogo` (base64 data URI)
- `signatories` — treasury/accountant/chiefAcc/finManager/ceo names (used on printed vouchers)
- `gosiEmployeeRatePct` (GOSI contribution rate, default 10.75)
- `companies` — tag list for multi-company org assignment (legal employer vs. actual working entity)

**Master data**
- `banks[]`, `accountTypes[]`, `beneficiaries[]`, `beneficiaryRoles[]`
- `projects[]`, `costCenters[]`, `departments[]`, `clients[]`
- `coa` (Chart of Accounts — full 5-level accounting tree, ~550 accounts)
- `customLists` — extensible reference lists (branches, payment methods, currencies, transaction types, business units, approval/employee/supplier categories, etc.)
- `subSubcats[]`, `vendorSubcats[]`, `empSubcats[]` — category lists for civil/electrical/mechanical works, vendor types, employee transaction types
- `subledgerMap` — maps beneficiary type → subledger GL account name (مورد→حساب الموردين, مقاول باطن→حساب المقاول الباطن, etc.)

**Employees/HR (Treasury-adjacent, not full HR)**
- `employeeProfiles[]` — salary components (basic/housing/transport/other) + WPS flag, keyed by employee name. Deliberately kept separate from the employee's actual GL accounts, which still live in `beneficiaries`/`beneficiaryRoles` (see inline comment ~line 1051).
- `orgAssignments` — supports multi-company employment (legal sponsor company ≠ actual working company + project + department + cost center + effective date range)
- `payrollRuns[]` — monthly payroll batches (imported or manual)

**Transactions**
- `transactions[]` — the core ledger: every payment/receipt, with bank, subledger/account ref, project, cost center, amount, type (مدين/دائن), date, category, attached files
- `clearingItems[]` — bank reconciliation clearing items
- `legalNotices[]` — government enforcement notices/claims tracking (pre-seizure risk)
- `loans[]` — loan/financing contracts with amortization schedules (`generateInstallmentSchedule`)
- `auditLog[]` — action log (add/edit/delete/login events), capped at 500 entries, prepended (newest first)

## 5. Navigation / Page Registry

Sidebar nav is grouped into four labeled sections (`grpFinance`, `grpOps`, `grpDocs`, `grpLegal`), each `<div class="hnav" onclick="switchPage('id',this)">`. Every routable page has a matching entry in `PAGE_META` (Arabic, ~line 1992) and `PAGE_META_EN` (English, ~line 2019) — same keys, `{title, desc, icon}}` — consumed by `renderPageTitle()`.

| Group | Page id | Title (AR) |
|---|---|---|
| (home) | `dashboard` | لوحة التحكم |
| الإدارة المالية (Finance) | `banks` | البنوك |
| | `bankrecon` | التسوية البنكية |
| | `payroll` | نظام الرواتب (WPS) |
| | `beneficiaries` | المستفيدون |
| | `employees` | الموظفون |
| | `accounttypes` | أنواع الحسابات |
| | `coa` | شجرة الحسابات |
| | `trialbalance` | ميزان المراجعة |
| | `customlists` | قوائم النظام |
| | `projclients` | المشاريع والعملاء |
| العمليات (Ops) | `cashflow` | التدفق النقدي |
| | `transactions` | المعاملات |
| | `receipts` | سندات القبض |
| | `pv` | سند صرف يومي |
| المستندات والتقارير (Docs/Reports) | `daily` | التقرير اليومي |
| | `bankstmt` | كشف حساب بنكي |
| | `statement` | كشف مستفيد |
| | `reports` | التقارير |
| | `audit` | سجل المراجعة |
| المخاطر القانونية (Legal) | `legalnotices` | التنفيذات والمطالبات |
| | `loans` | القروض والأقساط |

Plus a slide-over **Settings** panel (`openSettings()`, triggered via `showPanel('settings')`, not a sidebar page) for company info, logo, signatories, departments/companies tag lists, backup/restore/reset, GOSI rate, and a built-in System Diagnostics check (`runDiagnostics()`).

## 6. Reports Module (`reports` page)

Tabs (`renderReportTabs`, ~line 6097), each backed by a `report*()` function returning HTML:

| Tab key | Label | Status |
|---|---|---|
| `cfo` | تقرير تنفيذي (CFO) | Implemented (`reportCfo`) |
| `beneficiary` | تقرير المستفيدين | Implemented — payments (دائن) only, by design |
| `benefSummary` | ملخص المستفيدين | Implemented — grouped totals per beneficiary |
| `empProject` | تقرير الموظفين | Implemented — active-employee-only workforce/payroll report with donut charts |
| `project` | مدفوعات المشاريع | **Placeholder** (`reportPlaceholder`) — wired but not built |
| `bankwise` | البنوك | **Placeholder** |
| `txtype` | نوع المعاملة | **Placeholder** |
| `subledger` | الحسابات الفرعية | **Placeholder** |

The placeholders are pre-existing gaps (confirmed present before recent work, per inline comment ~line 6187), not regressions — real candidates for the next reporting build-out.

## 7. Gaps vs. the `CLAUDE.md` Target Vision

Documenting these honestly so future work knows what's genuinely missing vs. already covered elsewhere:

- **Multi-workspace structure** (Executive Dashboard / Treasury / Accounting / Projects / HR / Reports / Administration as independent workspaces with their own dashboards/nav/KPIs) — not yet built. Today's `dashboard` page is Treasury-flavored (bank/cash KPIs), not a company-wide executive view.
- **Projects module** (BOQ, IPC, Billing, Variations, Retention, Collections, Forecast, Project Health) — only `projclients` (basic project + client master data) exists. No BOQ/IPC/billing engine.
- **Full HR module** (Attendance, Leave, full Employee Documents) — only salary/WPS-relevant employee data and org assignments exist; this is intentionally Treasury-adjacent HR, not full HR.
- **Security** (Users, Roles, Permissions, Approval Workflows) — not implemented. `auditLog` exists and works; there is only a static `approvalCategories` reference list (a customizable label list under System Lists), no real workflow engine, no login/user identity (audit entries always attribute to a fixed `'المستخدم'` string).
- **Fixed Assets, Procurement, Inventory, CRM, Equipment, Fleet, Contracts, Document Control, Budgeting, BI** — none present; all listed in `CLAUDE.md` as future modules only.

## 8. Conventions Worth Preserving

- **I18N pattern:** two parallel translation tables (`I18N.ar` / `I18N.en` for nav/labels; `PAGE_META` / `PAGE_META_EN` for page titles/descriptions), keyed identically, with Arabic as the unconditional fallback so a missing English key never renders blank. Extend both tables together; never remove the Arabic default.
- **`dir` attribute drives layout**, not a hardcoded CSS `direction` — see the cautionary comment at the `body{direction:rtl}` rule (~line 37-44) about a past bug where a blanket rule silently broke language switching.
- **Additive schema migration only** (§3) — never restructure an existing `DB` field shape; add new fields with `if(!DB.x)DB.x=...` guards.
- **Beneficiary vs. Employee data split:** `employeeProfiles` (salary) is deliberately decoupled from `beneficiaries`/`beneficiaryRoles` (the actual GL-postable accounts) — don't merge these without understanding why they were split (~line 1051 comment).
