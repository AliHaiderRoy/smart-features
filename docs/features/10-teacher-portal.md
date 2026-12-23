# Module 10: Teacher Portal (Core)

Test cases from the report: PT01-PT03
Status: 4 built, 2 partial, 1 not started (of 7).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F081 | Teacher Login | Partial | Login works (API, web, mobile); teacher accounts can only be created by SQL or script. |
| F082 | Personal Weekly Timetable | Built | GET /portal/me/timetable (published only, own data); mobile weekly view. |
| F083 | Daily Class Schedule | Built | Mobile daily view. |
| F084 | Free Period Information | Built | portal.ts gaps; mobile shows free periods. |
| F085 | Total Weekly Teaching Hours | Built | totalHours in the portal response and mobile. |
| F086 | Timetable Change Notifications | Partial | Notifications API and mobile list; no web inbox, no push. |
| F087 | PDF Timetable Download | Not started | Add a server-side PDF of the personal timetable (pdfkit) and a download button. |

## Tasks for Cursor (partial and not started)

- [ ] F081 Teacher Login: Login works (API, web, mobile); teacher accounts can only be created by SQL or script.
- [ ] F086 Timetable Change Notifications: Notifications API and mobile list; no web inbox, no push.
- [ ] F087 PDF Timetable Download: Add a server-side PDF of the personal timetable (pdfkit) and a download button.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
