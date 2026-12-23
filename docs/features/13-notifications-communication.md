# Module 13: Notifications & Communication (Extended)

Test cases from the report: PT04-PT06
Status: 6 built, 0 partial, 0 not started (of 6).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F104 | Timetable Publication Notifications | Built | NotificationsService.onPublished from WorkflowService on publish. |
| F105 | Timetable Change Alerts | Built | diffEntries to buildChangeAlerts; only affected people. |
| F106 | Teacher Notifications | Built | Teacher users are matched by teacher_id. |
| F107 | Student Notifications | Built | Student users are matched by section_id. |
| F108 | Email Notifications | Built | nodemailer queue with 5 and 15 minute retry; never sent a real e-mail, needs SMTP settings. |
| F109 | In-app Notifications | Built | GET /notifications and mark read; mobile list; no web bell. |

## Tasks for Cursor (partial and not started)

- Nothing left to write. Run it, test it and fix errors.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
