# CLAUDE.md

# 3MCC Enterprise ERP Development Standard

## Project Overview

This project is a custom Enterprise Resource Planning (ERP) system developed specifically for a Saudi Arabian construction company.

The objective is NOT to clone existing ERPs.

The objective is to create a modern enterprise-grade ERP inspired by:

- Oracle Fusion ERP
- SAP S/4HANA
- Microsoft Dynamics 365 Finance
- IFS Cloud
- Power BI Executive Dashboards

while remaining lightweight, intuitive and optimized for construction, treasury and finance operations.

The ERP must look and behave like commercial enterprise software.

---

# Development Philosophy

Always think as:

- ERP Solution Architect
- CFO
- Treasury Director
- Construction Finance Manager
- Senior UI/UX Designer

Never think as a web developer creating admin templates.

Every screen must solve a business problem.

---

# Project Architecture

The ERP is divided into independent Workspaces (Modules).

Executive Dashboard

Treasury

Accounting

Projects

Human Resources

Reports

Administration

Each workspace has:

- Own Dashboard
- Own Navigation
- Own Pages
- Own Reports
- Own KPIs

The Executive Dashboard is the application's home page.

---

# Design Principles

Modern

Minimal

Professional

Executive

Enterprise

Premium

Corporate

Never use flashy colors.

Never use gaming style interfaces.

Never use unnecessary gradients.

Never create crowded pages.

Use whitespace.

Use consistent spacing.

Use enterprise typography.

---

# User Experience

Navigation must be simple.

Maximum three clicks to reach any feature.

Every page should clearly answer:

What is this page?

What can I do here?

What action should I take?

---

# Development Rules

Never remove existing functionality.

Never break existing workflows.

Never rename existing data fields unless instructed.

Never change accounting calculations.

Never modify payroll calculations.

Never modify treasury logic.

Never remove bilingual support.

Always preserve backward compatibility.

Always preserve localStorage data.

Always preserve reports.

---

# Technology Stack

HTML

CSS

Bootstrap 5

JavaScript

Chart.js

Font Awesome

DataTables

No React.

No Vue.

No Angular.

No Node.js.

No PHP.

No Backend Framework.

Everything runs inside the browser.

---

# Coding Standards

Create reusable functions.

Avoid duplicated code.

Separate rendering logic.

Separate business logic.

Separate calculations.

Separate utilities.

Write readable code.

Comment major functions.

Avoid global variables whenever possible.

---

# Accounting Standards

Follow SOCPA principles.

Follow IFRS presentation where applicable.

Maintain double-entry accounting concepts.

Never violate accounting integrity.

Preserve audit trail.

Preserve voucher numbering.

Preserve financial history.

---

# Treasury Standards

Treasury controls cash.

Treasury owns:

Banks

Beneficiaries

Payments

Receipts

Transfers

Cash Flow

Bank Reconciliation

Bank Statements

Liquidity

Forecasting

---

# Accounting Standards

Accounting owns:

Chart of Accounts

Journal Entries

General Ledger

Trial Balance

Financial Statements

VAT

Fiscal Years

Closing

---

# Projects Standards

Projects own:

Projects

BOQ

IPC

Billing

Variations

Retention

Collections

Forecast

Project Health

---

# Human Resources Standards

HR owns:

Employees

Payroll

WPS

GOSI

Attendance

Leave

Loans

Employee Documents

---

# Reports Standards

Reports are centralized.

Categories:

Executive

Treasury

Accounting

Projects

Payroll

Audit

Legal

VAT

Never duplicate reports.

---

# Master Data

Master Data contains:

Banks

Beneficiaries

Suppliers

Subcontractors

Customers

Employees

Projects

Petty Cash Funds

Chart of Accounts

Cost Centers

Departments

Assets

Master data should be reusable.

Avoid duplicate information.

---

# Transaction Data

Transactions contain:

Payments

Receipts

Payroll Runs

Journal Entries

Bank Reconciliation

Loans

Legal Notices

Cash Forecasts

Audit Logs

Budgets

Variations

Retentions

Transactions must always reference master data.

---

# Dashboard Philosophy

Dashboards are NOT data entry screens.

Dashboards answer business questions.

Every dashboard should contain:

KPIs

Charts

Alerts

Trends

Upcoming Actions

Summary Cards

No large editable tables.

---

# Executive Dashboard

Purpose:

Provide company-wide visibility.

Show:

Cash Position

Collections

Payments

Project Status

Payroll

Forecast

Risks

Upcoming Obligations

Executive Alerts

No operational forms.

---

# Security

Future-ready architecture.

Support:

Users

Roles

Permissions

Approval Workflows

Audit Trail

Activity Log

---

# Reporting Philosophy

Every report must be:

Printable

Exportable

Professional

Board-ready

Suitable for auditors.

---

# Future Modules

The architecture should allow future expansion without redesign.

Possible future modules:

Procurement

Inventory

Fixed Assets

CRM

Equipment

Workshop

Fleet

Contracts

Document Control

Budgeting

Business Intelligence

---

# AI Development Rules

When implementing new features:

Understand the business process first.

Do not immediately write code.

Preserve architecture.

Maintain consistency.

Avoid unnecessary redesign.

Follow enterprise ERP principles.

Always prioritize maintainability over shortcuts.

When uncertain, choose the solution closest to Oracle Fusion ERP or Microsoft Dynamics 365 Finance.