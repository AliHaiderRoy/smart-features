# Module 14: Security & Administration (Core)

Test cases from the report: SE01-SE07
Status: 6 built, 4 partial, 1 not started (of 11).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F110 | Role-Based Access Control | Built | JwtGuard and RolesGuard, deny by default. |
| F111 | Super Admin | Built | scripts/create-admin.ts creates the first one. |
| F112 | Campus Admin | Partial | Role and scope checks exist; no screen or invite to create campus admins. |
| F113 | Department Admin | Partial | Role and scope checks exist; no screen or invite to create department admins. |
| F114 | Teacher Access | Built | Role teacher with portal access. |
| F115 | Student Access | Built | Role student with portal access. |
| F116 | Timetable Approval System | Built | Submit, approve, reject, publish with rules and audit; WorkflowBar in the editor. |
| F117 | Timetable Version History | Built | Versions, revise and diff endpoints; no Next.js history screen. |
| F118 | Audit Logs | Partial | audit_logs written for key actions; no viewer screen and not every action is logged. |
| F119 | Backup and Restore | Not started | Document Supabase backups and a tested restore, or build backup endpoints. |
| F120 | Data Import / Export | Partial | Teacher CSV import with row errors; no import for other data and no export. |

## Tasks for Cursor (partial and not started)

- [ ] F112 Campus Admin: Role and scope checks exist; no screen or invite to create campus admins.
- [ ] F113 Department Admin: Role and scope checks exist; no screen or invite to create department admins.
- [ ] F118 Audit Logs: audit_logs written for key actions; no viewer screen and not every action is logged.
- [ ] F119 Backup and Restore: Document Supabase backups and a tested restore, or build backup endpoints.
- [ ] F120 Data Import / Export: Teacher CSV import with row errors; no import for other data and no export.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
