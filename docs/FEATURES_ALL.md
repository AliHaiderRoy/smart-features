# SmartSlot: all 130 features in one file

**130 features: 57 built, 41 partial, 32 not started.** Work left: 73 features (finish 41, start 32). Verified end to end: 0.

Built = main behaviour exists in code. Partial = some of it exists (backend only, one case, no screen, or placeholder). Not started = nothing in code. Nothing counts as done until it runs on a real Supabase database and its test case passes.

## Summary

| Module | Built | Partial | Not started |
|---|---|---|---|
| Module 1: Admin Dashboard (Core) | 7 | 3 | 0 |
| Module 2: University Management (Core) | 2 | 3 | 3 |
| Module 3: Teacher Management (Core) | 4 | 3 | 0 |
| Module 4: Course Management (Core) | 5 | 1 | 1 |
| Module 5: Classroom & Laboratory Management (Core) | 3 | 1 | 3 |
| Module 6: Smart Timetable Generation (Core) | 5 | 5 | 1 |
| Module 7: Clash Detection System (Core) | 6 | 2 | 0 |
| Module 8: AI Integration (Extended) | 1 | 5 | 6 |
| Module 9: Advanced Filters & Search (Core) | 0 | 7 | 3 |
| Module 10: Teacher Portal (Core) | 4 | 2 | 1 |
| Module 11: Student Portal (Core) | 4 | 2 | 1 |
| Module 12: Reports & Analytics (Core) | 3 | 1 | 5 |
| Module 13: Notifications & Communication (Extended) | 6 | 0 | 0 |
| Module 14: Security & Administration (Core) | 6 | 4 | 1 |
| Module 15: Advanced University Features (Extended) | 1 | 2 | 7 |
| **Total** | **57** | **41** | **32** |

## All features

### Module 1: Admin Dashboard (Core)

Report test cases: RP01, AD05

| ID | Feature | Status | Notes |
|---|---|---|---|
| F001 | Total Departments | Built | GET /dashboard (counts.departments, scoped to the caller) and the Next.js Dashboard card. |
| F002 | Total Teachers | Built | GET /dashboard counts.teachers; Dashboard card. |
| F003 | Total Students | Partial | Dashboard shows the sum of section sizes as a proxy; a real students table and CSV import are still missing. |
| F004 | Total Courses | Built | GET /dashboard counts.courses; Dashboard card. |
| F005 | Total Classrooms | Built | GET /dashboard counts.classrooms; Dashboard card. |
| F006 | Total Laboratories | Built | GET /dashboard counts.laboratories; Dashboard card. |
| F007 | Today's Classes | Built | GET /dashboard counts.todayClasses from published timetables for today's weekday (0 on weekends). |
| F008 | Timetable Completion Status | Built | GET /dashboard completion: placed vs required sessions per department and shift, with status and version. |
| F009 | Teacher Workload Statistics | Partial | workloadReport and GET /reports/:id/workload exist; no dashboard widget. |
| F010 | Classroom Utilization Statistics | Partial | utilisationReport and GET /reports/:id/utilisation exist; no dashboard widget. |

### Module 2: University Management (Core)

Report test cases: AD05

| ID | Feature | Status | Notes |
|---|---|---|---|
| F011 | Campus Management | Partial | campuses table and seed (KIU Main Campus); no CRUD endpoints or screen. |
| F012 | Faculty Management | Not started | No faculty entity; add faculties between campus and department. |
| F013 | Department Management | Partial | departments table, seed of 19, GET /departments; no create, edit or delete. |
| F014 | Degree Program Management | Not started | Program is only a text field on sections; create a programs entity with CRUD. |
| F015 | Academic Session Management | Not started | Add academic_sessions entity and screen. |
| F016 | Semester Management | Partial | Semester is an integer on sections; make a real semester entity linked to session and program. |
| F017 | Section Management | Built | POST/GET /sections and the Manage screen; add edit and delete. |
| F018 | Morning / Evening Shift Management | Built | sections.shift; generation runs per shift (OfferingsController.generate). |

### Module 3: Teacher Management (Core)

Report test cases: TG03, CD05

| ID | Feature | Status | Notes |
|---|---|---|---|
| F019 | Teacher Profiles | Built | teachers entity, 94 seeded, GET/POST/PATCH /teachers, CSV import, Manage screen. |
| F020 | Teacher Availability | Built | teacher_unavailable, GET/PUT /teachers/:id/availability, Availability screen; respected by generator and editor. |
| F021 | Teacher Working Days | Partial | working_days column and PATCH exist; Mon-Fri placeholder for everyone; no UI to edit. |
| F022 | Maximum Weekly Teaching Hours | Built | max_weekly_hours enforced as H9 in the generator; 18 is a placeholder. |
| F023 | Teacher Free Periods | Built | portal.ts buildWeek computes gaps; shown by the portal API and mobile app. |
| F024 | Teacher Workload Management | Partial | Workload report exists; AI balancing (F062) and a reassignment UI are missing. |
| F025 | Teacher-wise Timetable | Partial | GET /portal/me/timetable shows a teacher their own; admin view of any teacher is missing. |

### Module 4: Course Management (Core)

Report test cases: TG05

| ID | Feature | Status | Notes |
|---|---|---|---|
| F026 | Course Title and Course Code | Built | courses entity, POST/GET /courses, Manage screen. |
| F027 | Credit Hours | Built | courses.credit_hours. |
| F028 | Theory / Practical Classes | Built | courses.type; practical means lab (H6). |
| F029 | Weekly Lecture Requirements | Built | courses.weekly_sessions drives generation. |
| F030 | Course-to-Teacher Assignment | Built | course_offerings, POST /offerings, Offerings screen. |
| F031 | Course-to-Semester Assignment | Partial | An offering links a course to a section that has a semester number; no explicit course-semester mapping. |
| F032 | Multiple Teachers per Course | Not started | One teacher per offering; add offering_teachers (main and assistant). |

### Module 5: Classroom & Laboratory Management (Core)

Report test cases: CD06

| ID | Feature | Status | Notes |
|---|---|---|---|
| F033 | Classroom Management | Built | rooms entity, POST/GET/DELETE /rooms, Manage screen. |
| F034 | Laboratory Management | Built | rooms.type = lab; labs only for practical courses. |
| F035 | Room Capacity | Built | Checked as H5 in readiness and the generator. |
| F036 | Available Equipment | Partial | rooms.equipment column exists; not used in the H6 check and no UI. |
| F037 | Room Availability | Not started | Add per-room unavailable slots like teacher availability. |
| F038 | Classroom Booking | Not started | Add room_bookings and endpoints; the generator must respect them. |
| F039 | Room-wise Timetable | Not started | Add an endpoint and screen listing a room's sessions per week. |

### Module 6: Smart Timetable Generation (Core)

Report test cases: TG01-TG07

| ID | Feature | Status | Notes |
|---|---|---|---|
| F040 | Automatic Timetable Generation | Built | GeneratorService and POST /offerings/generate (optional save). |
| F041 | Manual Timetable Creation | Partial | POST /timetables stores given placements; no UI to add a session by hand. |
| F042 | Drag-and-Drop Scheduling | Built | Editor page and PATCH /timetables/:id/entries/:entryId validated by the engine. |
| F043 | Day-wise Scheduling | Partial | Grid is by day; no day-restricted generation option. |
| F044 | Semester-wise Scheduling | Partial | Generation is per department and shift; semester is not yet a filter. |
| F045 | Department-wise Scheduling | Built | Generation and listing are per department. |
| F046 | Teacher-wise Scheduling | Partial | Teacher constraints are respected; no teacher-centred editing view. |
| F047 | Lab Scheduling | Built | Labs only in lab rooms; consecutive double slots (S6) not implemented. |
| F048 | Multiple Sections Management | Built | Many sections generated together without clashes. |
| F049 | Morning / Afternoon Scheduling | Partial | Morning and evening shifts only; afternoon is not modelled. |
| F050 | Custom Time Slots | Not started | Slots are a fixed placeholder (5 per day); add time_slots per shift. |

### Module 7: Clash Detection System (Core)

Report test cases: CD01-CD08

| ID | Feature | Status | Notes |
|---|---|---|---|
| F051 | Teacher Time Clash Detection | Built | ClashService H1. |
| F052 | Classroom Time Clash Detection | Built | ClashService H2. |
| F053 | Student Lecture Clash Detection | Partial | Same-section check only; overlap for students in two offerings (H11) is missing. |
| F054 | Semester and Section Clash Detection | Built | ClashService H3. |
| F055 | Teacher Availability Conflict | Built | H4 on working days and individual cells. |
| F056 | Laboratory Booking Conflict | Partial | Double booking caught as H2; equipment and room bookings are not checked. |
| F057 | Automatic Conflict Warnings | Built | Editor refuses with codes and reasons; POST /clashes/check. |
| F058 | Alternative Time Slot Suggestions | Built | ClashService.alternatives, shown as buttons in the editor. |

### Module 8: AI Integration (Extended)

Report test cases: AI01-AI07

| ID | Feature | Status | Notes |
|---|---|---|---|
| F059 | AI Timetable Generator | Not started | Generator is deterministic; no Gemini-assisted generation. |
| F060 | AI Timetable Assistant (Chatbot) | Partial | POST /ai/search answers from data; Gemini parsing untested; no Next.js panel; admins only. |
| F061 | AI Clash Detection and Resolution | Partial | Rule-based alternatives exist; AI ranking and explanation are missing. |
| F062 | AI Teacher Workload Balancing | Not started | Compute mean and deviation and propose reassignments (report section 3.9.5). |
| F063 | AI Classroom Allocation | Not started | Propose room reassignments validated by the engine. |
| F064 | AI Schedule Optimization | Not started | Add a local-improvement pass and AI proposals applied to a copy. |
| F065 | AI Alternative Slot Suggestions | Partial | Rule-based alternatives; AI ranking is missing. |
| F066 | AI What-if Analysis | Built | POST /ai/what-if validates on a copy (whatIf in ai.ts); ignores slot availability. |
| F067 | Natural Language Timetable Search | Partial | validateFilters and the rule parser are tested; the Gemini call and a UI are missing. |
| F068 | AI Scheduling Recommendations | Not started | Explain the main penalties and suggest moves. |
| F069 | AI Timetable Quality Score | Partial | Score uses only S2 and S5; add the other soft constraints and an AI explanation. |
| F070 | AI Automatic Schedule Improvement | Not started | Apply validated improvement moves after user confirmation. |

### Module 9: Advanced Filters & Search (Core)

Report test cases: AI02, PT01

| ID | Feature | Status | Notes |
|---|---|---|---|
| F071 | Search by Teacher | Partial | Name/subject search on the Manage screen; AI search accepts a teacher. |
| F072 | Search by Department | Partial | Department selector on Manage, Offerings and Editor. |
| F073 | Search by Program | Not started | Needs the programs entity (F014). |
| F074 | Search by Semester | Not started | Needs the semester entity (F016). |
| F075 | Search by Section | Partial | Section selector in the editor; no search endpoint. |
| F076 | Search by Course | Not started | Add course search endpoint and UI. |
| F077 | Search by Classroom | Partial | AI search accepts a room filter. |
| F078 | Search by Day | Partial | AI search accepts a day filter. |
| F079 | Search by Time Slot | Partial | AI search accepts a slot filter. |
| F080 | Combined Advanced Filters | Partial | AI search combines filters; no general search API or UI. |

### Module 10: Teacher Portal (Core)

Report test cases: PT01-PT03

| ID | Feature | Status | Notes |
|---|---|---|---|
| F081 | Teacher Login | Partial | Login works (API, web, mobile); teacher accounts can only be created by SQL or script. |
| F082 | Personal Weekly Timetable | Built | GET /portal/me/timetable (published only, own data); mobile weekly view. |
| F083 | Daily Class Schedule | Built | Mobile daily view. |
| F084 | Free Period Information | Built | portal.ts gaps; mobile shows free periods. |
| F085 | Total Weekly Teaching Hours | Built | totalHours in the portal response and mobile. |
| F086 | Timetable Change Notifications | Partial | Notifications API and mobile list; no web inbox, no push. |
| F087 | PDF Timetable Download | Not started | Add a server-side PDF of the personal timetable (pdfkit) and a download button. |

### Module 11: Student Portal (Core)

Report test cases: PT01-PT03

| ID | Feature | Status | Notes |
|---|---|---|---|
| F088 | Student Login | Partial | Login works; no student data and no way to create student accounts except SQL. |
| F089 | Personal Semester Timetable | Built | Portal API by the user's section; mobile view. |
| F090 | Daily Class Schedule | Built | Mobile daily view. |
| F091 | Course and Teacher Details | Built | Course title and teacher name in each session. |
| F092 | Classroom Information | Built | Room name in each session. |
| F093 | Timetable Change Notifications | Partial | Notifications API and mobile list; no web inbox, no push. |
| F094 | PDF Timetable Download | Not started | Add a server-side PDF of the section timetable and a download button. |

### Module 12: Reports & Analytics (Core)

Report test cases: RP01-RP04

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

### Module 13: Notifications & Communication (Extended)

Report test cases: PT04-PT06

| ID | Feature | Status | Notes |
|---|---|---|---|
| F104 | Timetable Publication Notifications | Built | NotificationsService.onPublished from WorkflowService on publish. |
| F105 | Timetable Change Alerts | Built | diffEntries to buildChangeAlerts; only affected people. |
| F106 | Teacher Notifications | Built | Teacher users are matched by teacher_id. |
| F107 | Student Notifications | Built | Student users are matched by section_id. |
| F108 | Email Notifications | Built | nodemailer queue with 5 and 15 minute retry; never sent a real e-mail, needs SMTP settings. |
| F109 | In-app Notifications | Built | GET /notifications and mark read; mobile list; no web bell. |

### Module 14: Security & Administration (Core)

Report test cases: SE01-SE07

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

### Module 15: Advanced University Features (Extended)

Report test cases: AD01-AD05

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

## To do list for Cursor (73 features)

Tick a box only after the feature runs on a real database and its test passes.


**Module 1: Admin Dashboard (Core)**

- [ ] F003 Total Students (Partial): Dashboard shows the sum of section sizes as a proxy; a real students table and CSV import are still missing.
- [ ] F009 Teacher Workload Statistics (Partial): workloadReport and GET /reports/:id/workload exist; no dashboard widget.
- [ ] F010 Classroom Utilization Statistics (Partial): utilisationReport and GET /reports/:id/utilisation exist; no dashboard widget.

**Module 2: University Management (Core)**

- [ ] F011 Campus Management (Partial): campuses table and seed (KIU Main Campus); no CRUD endpoints or screen.
- [ ] F012 Faculty Management (Not started): No faculty entity; add faculties between campus and department.
- [ ] F013 Department Management (Partial): departments table, seed of 19, GET /departments; no create, edit or delete.
- [ ] F014 Degree Program Management (Not started): Program is only a text field on sections; create a programs entity with CRUD.
- [ ] F015 Academic Session Management (Not started): Add academic_sessions entity and screen.
- [ ] F016 Semester Management (Partial): Semester is an integer on sections; make a real semester entity linked to session and program.

**Module 3: Teacher Management (Core)**

- [ ] F021 Teacher Working Days (Partial): working_days column and PATCH exist; Mon-Fri placeholder for everyone; no UI to edit.
- [ ] F024 Teacher Workload Management (Partial): Workload report exists; AI balancing (F062) and a reassignment UI are missing.
- [ ] F025 Teacher-wise Timetable (Partial): GET /portal/me/timetable shows a teacher their own; admin view of any teacher is missing.

**Module 4: Course Management (Core)**

- [ ] F031 Course-to-Semester Assignment (Partial): An offering links a course to a section that has a semester number; no explicit course-semester mapping.
- [ ] F032 Multiple Teachers per Course (Not started): One teacher per offering; add offering_teachers (main and assistant).

**Module 5: Classroom & Laboratory Management (Core)**

- [ ] F036 Available Equipment (Partial): rooms.equipment column exists; not used in the H6 check and no UI.
- [ ] F037 Room Availability (Not started): Add per-room unavailable slots like teacher availability.
- [ ] F038 Classroom Booking (Not started): Add room_bookings and endpoints; the generator must respect them.
- [ ] F039 Room-wise Timetable (Not started): Add an endpoint and screen listing a room's sessions per week.

**Module 6: Smart Timetable Generation (Core)**

- [ ] F041 Manual Timetable Creation (Partial): POST /timetables stores given placements; no UI to add a session by hand.
- [ ] F043 Day-wise Scheduling (Partial): Grid is by day; no day-restricted generation option.
- [ ] F044 Semester-wise Scheduling (Partial): Generation is per department and shift; semester is not yet a filter.
- [ ] F046 Teacher-wise Scheduling (Partial): Teacher constraints are respected; no teacher-centred editing view.
- [ ] F049 Morning / Afternoon Scheduling (Partial): Morning and evening shifts only; afternoon is not modelled.
- [ ] F050 Custom Time Slots (Not started): Slots are a fixed placeholder (5 per day); add time_slots per shift.

**Module 7: Clash Detection System (Core)**

- [ ] F053 Student Lecture Clash Detection (Partial): Same-section check only; overlap for students in two offerings (H11) is missing.
- [ ] F056 Laboratory Booking Conflict (Partial): Double booking caught as H2; equipment and room bookings are not checked.

**Module 8: AI Integration (Extended)**

- [ ] F059 AI Timetable Generator (Not started): Generator is deterministic; no Gemini-assisted generation.
- [ ] F060 AI Timetable Assistant (Chatbot) (Partial): POST /ai/search answers from data; Gemini parsing untested; no Next.js panel; admins only.
- [ ] F061 AI Clash Detection and Resolution (Partial): Rule-based alternatives exist; AI ranking and explanation are missing.
- [ ] F062 AI Teacher Workload Balancing (Not started): Compute mean and deviation and propose reassignments (report section 3.9.5).
- [ ] F063 AI Classroom Allocation (Not started): Propose room reassignments validated by the engine.
- [ ] F064 AI Schedule Optimization (Not started): Add a local-improvement pass and AI proposals applied to a copy.
- [ ] F065 AI Alternative Slot Suggestions (Partial): Rule-based alternatives; AI ranking is missing.
- [ ] F067 Natural Language Timetable Search (Partial): validateFilters and the rule parser are tested; the Gemini call and a UI are missing.
- [ ] F068 AI Scheduling Recommendations (Not started): Explain the main penalties and suggest moves.
- [ ] F069 AI Timetable Quality Score (Partial): Score uses only S2 and S5; add the other soft constraints and an AI explanation.
- [ ] F070 AI Automatic Schedule Improvement (Not started): Apply validated improvement moves after user confirmation.

**Module 9: Advanced Filters & Search (Core)**

- [ ] F071 Search by Teacher (Partial): Name/subject search on the Manage screen; AI search accepts a teacher.
- [ ] F072 Search by Department (Partial): Department selector on Manage, Offerings and Editor.
- [ ] F073 Search by Program (Not started): Needs the programs entity (F014).
- [ ] F074 Search by Semester (Not started): Needs the semester entity (F016).
- [ ] F075 Search by Section (Partial): Section selector in the editor; no search endpoint.
- [ ] F076 Search by Course (Not started): Add course search endpoint and UI.
- [ ] F077 Search by Classroom (Partial): AI search accepts a room filter.
- [ ] F078 Search by Day (Partial): AI search accepts a day filter.
- [ ] F079 Search by Time Slot (Partial): AI search accepts a slot filter.
- [ ] F080 Combined Advanced Filters (Partial): AI search combines filters; no general search API or UI.

**Module 10: Teacher Portal (Core)**

- [ ] F081 Teacher Login (Partial): Login works (API, web, mobile); teacher accounts can only be created by SQL or script.
- [ ] F086 Timetable Change Notifications (Partial): Notifications API and mobile list; no web inbox, no push.
- [ ] F087 PDF Timetable Download (Not started): Add a server-side PDF of the personal timetable (pdfkit) and a download button.

**Module 11: Student Portal (Core)**

- [ ] F088 Student Login (Partial): Login works; no student data and no way to create student accounts except SQL.
- [ ] F093 Timetable Change Notifications (Partial): Notifications API and mobile list; no web inbox, no push.
- [ ] F094 PDF Timetable Download (Not started): Add a server-side PDF of the section timetable and a download button.

**Module 12: Reports & Analytics (Core)**

- [ ] F096 Department-wise Timetable Reports (Not started): Add report and export.
- [ ] F097 Semester-wise Timetable Reports (Not started): Add report and export (needs semester entity).
- [ ] F099 Course Distribution Reports (Not started): Add report and export.
- [ ] F101 Weekly and Monthly Reports (Not started): Add summaries by week and month.
- [ ] F102 PDF / Excel Export (Partial): Only the workload report exports; add export to the other reports.
- [ ] F103 Printable Timetable (Not started): Add a print stylesheet and print view for timetables.

**Module 14: Security & Administration (Core)**

- [ ] F112 Campus Admin (Partial): Role and scope checks exist; no screen or invite to create campus admins.
- [ ] F113 Department Admin (Partial): Role and scope checks exist; no screen or invite to create department admins.
- [ ] F118 Audit Logs (Partial): audit_logs written for key actions; no viewer screen and not every action is logged.
- [ ] F119 Backup and Restore (Not started): Document Supabase backups and a tested restore, or build backup endpoints.
- [ ] F120 Data Import / Export (Partial): Teacher CSV import with row errors; no import for other data and no export.

**Module 15: Advanced University Features (Extended)**

- [ ] F121 Multiple Campus Support (Partial): campuses and scope checks exist; one campus seeded, never tested with two.
- [ ] F122 Multiple University Support (SaaS) (Not started): Add a tenant id to records and scope every query.
- [ ] F123 Academic Calendar Integration (Partial): Holidays and blocked slots stored; .ics export honours holidays; no full academic calendar.
- [ ] F125 Examination Timetable Management (Not started): Exam slot sets with student clash checks.
- [ ] F126 Special Class Scheduling (Not started): Extra sessions on dedicated slot sets.
- [ ] F127 Guest Lecturer Scheduling (Not started): Guest lecturer records with limited slots.
- [ ] F128 Substitute Teacher Management (Not started): Versioned change with notifications (only a chat preview exists).
- [ ] F129 Class Cancellation Management (Not started): Versioned change with notifications (only a chat preview exists).
- [ ] F130 LMS Integration (Not started): .ics export exists; add a documented REST export for an LMS.
