# Module 15: Advanced University Features (Extended)

Test cases from the report: AD01-AD05
Status: 1 built, 2 partial, 7 not started (of 10).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F121 | Multiple Campus Support | Partial | campuses and scope checks exist; one campus seeded, never tested with two. |
| F122 | Multiple University Support (SaaS) | Not started | Add a tenant id to records and scope every query. |
| F123 | Academic Calendar Integration | Partial | Holidays and blocked slots stored; .ics export honours holidays; no full academic calendar. |
| F124 | Public Holidays Management | Built | CRUD /holidays and the Availability screen (campus admins). |
| F125 | Examination Timetable Management | Not started | Exam slot sets with student clash checks. |
| F126 | Special Class Scheduling | Not started | Extra sessions on dedicated slot sets. |
| F127 | Guest Lecturer Scheduling | Not started | Guest lecturer records with limited slots. |
| F128 | Substitute Teacher Management | Not started | Versioned change with notifications (only a chat preview exists). |
| F129 | Class Cancellation Management | Not started | Versioned change with notifications (only a chat preview exists). |
| F130 | LMS Integration | Not started | .ics export exists; add a documented REST export for an LMS. |

## Tasks for Cursor (partial and not started)

- [ ] F121 Multiple Campus Support: campuses and scope checks exist; one campus seeded, never tested with two.
- [ ] F122 Multiple University Support (SaaS): Add a tenant id to records and scope every query.
- [ ] F123 Academic Calendar Integration: Holidays and blocked slots stored; .ics export honours holidays; no full academic calendar.
- [ ] F125 Examination Timetable Management: Exam slot sets with student clash checks.
- [ ] F126 Special Class Scheduling: Extra sessions on dedicated slot sets.
- [ ] F127 Guest Lecturer Scheduling: Guest lecturer records with limited slots.
- [ ] F128 Substitute Teacher Management: Versioned change with notifications (only a chat preview exists).
- [ ] F129 Class Cancellation Management: Versioned change with notifications (only a chat preview exists).
- [ ] F130 LMS Integration: .ics export exists; add a documented REST export for an LMS.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
