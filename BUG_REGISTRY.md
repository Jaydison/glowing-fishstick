# TutorBit defect registry

## v1.1.5 local regression — 15 December 2026

The local candidate passed the 80 checks in sections 12–17 against a copy of existing v1.1.4 browser data. Chromium covered the connected workflows. Firefox also covered interface, responsive layout, form and reset checks. Edge and the deployed build were not tested in this run.

| ID | Status | Verification |
| --- | --- | --- |
| 16.2 | Fixed | Compared the badge and page count with the guardian's unread records for each workspace. |
| 16.5 | Fixed | Marked all records read in ABC, refreshed and verified that Daniel's unread records remained. |
| 16.6 | Fixed | Checked a cancelled session, placement for a different learner, feedback navigation, and older alerts without IDs. |
| 16.8 | Fixed | Checked one new notification for automatic approval and a separate alert for manual approval. |
| 16.10 | Fixed | Switched workspaces with the same guardian and checked both lists. |
| 17.5 | Fixed in tested screens | Reviewed Malay session controls, report columns and counts, attendance, feedback and notifications. |
| 17.6 | Fixed in tested forms | Checked Malay registration, session date and recurrence fields, unavailable-date errors and invalid verification codes. |
| Session navigation | Fixed | Administrator created and rescheduled from Sessions. Combined administrator and tutor saw one Sessions link. |
| Recurring classroom choices | Fixed | Tutor saw assigned open classrooms only. Another tutor's control classroom was absent. |

Regression coverage included a real QR decode, pending attendance in a second tab, rejection of a retained form after closure, a previously expired feedback record, and filtered CSV and PDF contents. Layout checks used 320, 375, 390, 768, 1024 and 1440 CSS pixels. Reset ran on a separate copy.

This remains a browser-local QA application. Device-to-device sync, production authentication and concurrent write protection are outside this release. User-supplied names and comments are not part of the translation checks.

## Historical v1.1.0 defect status
Baseline: user's uploaded v1.0.3 source. Status "Changed / needs browser test" means code changed, not verified.

### Changed, browser verification required at v1.1.0
- 1.4 Independent tutor organisation type defaults to Independent tutor.
- 3.3 Organisation Settings now edits contact phone.
- 3.9 Tutor expertise form added for active tutors and organisation admins; onboarding opens Members for admin management.
- 3.9 Matching-link onboarding Open now opens the actual provider-specific route.
- 3.10 Onboarding expertise/availability checks same tutor; receiving a rejected request still counts as having received a request, not as approved placement.
- 3.11 Provider route reference separated from active administrator workspace.
- 4.7 Rejected or removed tutor reapplication reuses existing membership instead of adding another.
- 5.3/5.5 Classroom mode and branch choices constrained to organisation settings, with save validation.
- 6.4 Classroom matching excludes tutors without matching expertise or sufficient weekly availability.
- 6.6 Matching branch options limited to configured branches, plus Online only if supported.
- 6.11 Recommendations cleared when provider changes.
- 7.1 Guest recommendation selection routes to guardian sign-in, retaining provider context in memory; no real public guardian registration backend.
- 8.5 Guardian My Requests now filters selected learner and rerenders on learner selection.
- 9.5-9.8 Printable poster opens in-app modal with print button instead of popup window.
- 10.13 Cross-tab IndexedDB refresh via localStorage event after check-in/save.
- 10.15 Existing attendance verification records now set verifiedBy and rerender.
- 10.16 Public check-in re-reads IndexedDB before accepting stale form submission.
- 11.4 Additional Malay dictionary entries; full coverage still unverified.
- 11.5 Responsive topbar navigation shown on mobile and overflow constrained.
- 11.2 Prepared QA login now saves session identity, selected learner set for guardian.
- Combined-role sidebar tutor profile label clarified.

### Limitations recorded at v1.1.0
- No browser automation engine was available in the execution environment. Real end-to-end browser tests at 320px/390px, Chrome/Firefox/Edge are still required.
- Full Bahasa Melayu coverage, accessibility and all role/tenant regression tests remain unverified.
- Cross-device attendance cannot work in the IndexedDB-only build; cross-tab same-profile only.
- Public guardian registration and secure production authentication are not implemented.
- In-memory provider recommendation selection may be lost if the user refreshes during simulated sign-in.
- Race conditions between two simultaneous IndexedDB writes are not transactionally prevented.


## v1.1.2 localisation retest (user-reported, 15 Dec 2026)
User reports 48 PASS, 12 FAIL out of 60 checkpoints on v1.1.1. Functional regression PASS, Malay localisation FAIL.
Failed: 3.1 How It Works headings; 3.2 Skip to content; 3.3 footer; 3.6 availability block labels; 3.7 registration instructions/documents; 3.8 consent declarations; 3.13 classroom schedule weekdays; 3.16 matching back Home; 3.18 provider modes; 3.19 matching reasons/differences; 3.20 learner check-in instructions; 3.21 attendance statuses and counts.
v1.1.2 adds localisation keys and dynamic text handling for these areas. Browser verification outstanding. Previously passing functional checks should remain unchanged.


### v1.1.7: Three retest failures (code changed, not browser verified)
- BUG-01 Notifications workspace switch remains on notifications and updates URL.
- BUG-02 Reschedule title and required-field Malay validation.
- BUG-03 My Requests descriptions, pending/history headings and cancel/withdraw actions translated.

### v1.1.10: v1.1.9 QA report (64/65) corrections
- 19.14 FAIL fixed: role guards on #members, #classrooms, #applications, #organisations and #tutor-profile, plus the add-classroom and toggle-org handlers.
- Rough edges: Sign out contrast; pending organisations showed Suspend; guardian dashboard showed onboarding; public header showed Sign In while signed in; physical branch missing from matching; matching form reset after search; untranslated Register as Guardian/Learner; favicon 404; workflow card layout; raw ISO timestamps; report type needed Apply filters; dialog close button wrapping and Save/Cancel clipping; no visible build version.
