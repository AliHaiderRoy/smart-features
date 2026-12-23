# Module 8: AI Integration (Extended)

Test cases from the report: AI01-AI07
Status: 1 built, 5 partial, 6 not started (of 12).

Built = main behaviour exists in code. Nothing is verified end to end until it runs on a real database and its test case passes. Update the Status column only after that.

## Features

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

## Tasks for Cursor (partial and not started)

- [ ] F059 AI Timetable Generator: Generator is deterministic; no Gemini-assisted generation.
- [ ] F060 AI Timetable Assistant (Chatbot): POST /ai/search answers from data; Gemini parsing untested; no Next.js panel; admins only.
- [ ] F061 AI Clash Detection and Resolution: Rule-based alternatives exist; AI ranking and explanation are missing.
- [ ] F062 AI Teacher Workload Balancing: Compute mean and deviation and propose reassignments (report section 3.9.5).
- [ ] F063 AI Classroom Allocation: Propose room reassignments validated by the engine.
- [ ] F064 AI Schedule Optimization: Add a local-improvement pass and AI proposals applied to a copy.
- [ ] F065 AI Alternative Slot Suggestions: Rule-based alternatives; AI ranking is missing.
- [ ] F067 Natural Language Timetable Search: validateFilters and the rule parser are tested; the Gemini call and a UI are missing.
- [ ] F068 AI Scheduling Recommendations: Explain the main penalties and suggest moves.
- [ ] F069 AI Timetable Quality Score: Score uses only S2 and S5; add the other soft constraints and an AI explanation.
- [ ] F070 AI Automatic Schedule Improvement: Apply validated improvement moves after user confirmation.

## Definition of done for this module

- Runs on a real Supabase database (migrations applied).
- Role and scope rules are checked (department admin only own department, campus admin only own campus).
- A Next.js screen exists where users need one.
- Related test cases are executed and the real result is recorded.
