# Module 11: Student Portal (Core)

Test cases from the report: PT01-PT03
Status: 4 built, 2 partial, 1 not started (of 7).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F088 | Student Login | Partial | Login works; no student data and no way to create student accounts except SQL. |
| F089 | Personal Semester Timetable | Built | Portal API by the user's section; mobile view. |
| F090 | Daily Class Schedule | Built | Mobile daily view. |
| F091 | Course and Teacher Details | Built | Course title and teacher name in each session. |
| F092 | Classroom Information | Built | Room name in each session. |
| F093 | Timetable Change Notifications | Partial | Notifications API and mobile list; no web inbox, no push. |
| F094 | PDF Timetable Download | Not started | Add a server-side PDF of the section timetable and a download button. |

## Tasks for Cursor (partial and not started)

- [ ] F088 Student Login: Login works; no student data and no way to create student accounts except SQL.
- [ ] F093 Timetable Change Notifications: Notifications API and mobile list; no web inbox, no push.
- [ ] F094 PDF Timetable Download: Add a server-side PDF of the section timetable and a download button.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
