# SmartSlot: feature files

One file per module. Work through them with Cursor, one module at a time. All in one file: [../FEATURES_ALL.md](../FEATURES_ALL.md).

**130 features: 57 built, 41 partial, 32 not started.** Still to work on: 73 (finish 41, start 32). Verified end to end: 0.

| # | Module | Built | Partial | Not started | File |
|---|---|---|---|---|---|
| 1 | Admin Dashboard (Core) | 7 | 3 | 0 | [01-admin-dashboard.md](01-admin-dashboard.md) |
| 2 | University Management (Core) | 2 | 3 | 3 | [02-university-management.md](02-university-management.md) |
| 3 | Teacher Management (Core) | 4 | 3 | 0 | [03-teacher-management.md](03-teacher-management.md) |
| 4 | Course Management (Core) | 5 | 1 | 1 | [04-course-management.md](04-course-management.md) |
| 5 | Classroom & Laboratory Management (Core) | 3 | 1 | 3 | [05-classroom-laboratory-management.md](05-classroom-laboratory-management.md) |
| 6 | Smart Timetable Generation (Core) | 5 | 5 | 1 | [06-smart-timetable-generation.md](06-smart-timetable-generation.md) |
| 7 | Clash Detection System (Core) | 6 | 2 | 0 | [07-clash-detection-system.md](07-clash-detection-system.md) |
| 8 | AI Integration (Extended) | 1 | 5 | 6 | [08-ai-integration.md](08-ai-integration.md) |
| 9 | Advanced Filters & Search (Core) | 0 | 7 | 3 | [09-advanced-filters-search.md](09-advanced-filters-search.md) |
| 10 | Teacher Portal (Core) | 4 | 2 | 1 | [10-teacher-portal.md](10-teacher-portal.md) |
| 11 | Student Portal (Core) | 4 | 2 | 1 | [11-student-portal.md](11-student-portal.md) |
| 12 | Reports & Analytics (Core) | 3 | 1 | 5 | [12-reports-analytics.md](12-reports-analytics.md) |
| 13 | Notifications & Communication (Extended) | 6 | 0 | 0 | [13-notifications-communication.md](13-notifications-communication.md) |
| 14 | Security & Administration (Core) | 6 | 4 | 1 | [14-security-administration.md](14-security-administration.md) |
| 15 | Advanced University Features (Extended) | 1 | 2 | 7 | [15-advanced-university-features.md](15-advanced-university-features.md) |
| | **Total** | **57** | **41** | **32** | |

## Suggested order

1. Get everything running (see ../SmartSlot_Master_Prompt.md section 9, step 0).
2. Modules 2 and 14 (structure, user provisioning), because other modules need them.
3. Modules 6 and 7 (generator quality, rules H7 and H11, soft constraints).
4. Modules 10, 11, 12, 13 (portals, reports, notifications in Next.js).
5. Module 8 (AI), then module 15 (advanced).
