# Module 12: Reports & Analytics (Core)

Test cases from the report: RP01-RP04
Status: 3 built, 1 partial, 5 not started (of 9).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

| ID | Feature | Status | Notes |
|---|---|---|---|
| F095 | Teacher Workload Reports | Built | GET /reports/:id/workload with xlsx/pdf export; no Next.js screen. |
| F096 | Department-wise Timetable Reports | Not started | Add report and export. |
| F097 | Semester-wise Timetable Reports | Not started | Add report and export (needs semester entity). |
| F098 | Classroom Utilization Reports | Built | GET /reports/:id/utilisation; no screen. |
| F099 | Course Distribution Reports | Not started | Add report and export. |
| F100 | Free Classroom Reports | Built | GET /reports/:id/free-rooms; no screen. |
| F101 | Weekly and Monthly Reports | Not started | Add summaries by week and month. |
| F102 | PDF / Excel Export | Partial | Only the workload report exports; add export to the other reports. |
| F103 | Printable Timetable | Not started | Add a print stylesheet and print view for timetables. |

## Tasks for Cursor (partial and not started)

- [ ] F096 Department-wise Timetable Reports: Add report and export.
- [ ] F097 Semester-wise Timetable Reports: Add report and export (needs semester entity).
- [ ] F099 Course Distribution Reports: Add report and export.
- [ ] F101 Weekly and Monthly Reports: Add summaries by week and month.
- [ ] F102 PDF / Excel Export: Only the workload report exports; add export to the other reports.
- [ ] F103 Printable Timetable: Add a print stylesheet and print view for timetables.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
