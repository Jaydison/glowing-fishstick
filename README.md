# TutorBit QA build

A static GitHub Pages QA build for provider-specific education matching and session management.

## Run

Because native ES modules and JSON-style browser storage require HTTP, do not double-click `index.html`.

- GitHub Pages: publish the repository root.
- Local preview on Linux Mint: `python3 -m http.server 8080`, then open `http://localhost:8080`.

No Node.js, npm, Vite, Docker, MySQL, or AWS service is required for this QA stage.

## QA data

- Seed data is defined in `assets/js/fixtures.js`.
- Working state is stored per browser in IndexedDB (`tutorbit-qa`).
- Use QA tools to reset data or export diagnostics.
- Do not upload real identity, qualification, or organisation documents.

## AWS migration boundary

Replace the mock repository and auth adapter with:

- Amazon Cognito authentication
- Express API on EC2
- Amazon RDS for MySQL
- Private Amazon S3 uploads
- Server-side role and tenant checks

The page structure, custom CSS, translations, validation rules, and service calls can remain.

## GitHub Pages limitation

This build is not secure authentication and not shared persistence. Each tester has isolated browser data. It is intended for workflow, responsive, accessibility, and QA testing before backend integration.

## Complete organisation QA journey

New testers can create a browser-local QA account and submit an organisation application. Use verification code `123456` and a dummy password that is not used anywhere else. The Platform Administrator profile can review the application, save an internal note, request more information, approve it, or reject it. After approval, sign back in with the new QA account to test organisation onboarding, matching-link sharing, learner requests, and placement.

## QR generation in QA

TutorBit uses the public QR Server image endpoint for QA QR images. An internet connection is required to display and download provider and attendance QR codes. During AWS migration, replace this helper with a bundled QR generator or a server-generated image if third-party QR processing is not acceptable.

### Attendance check-in (presentation build)

The Attendance page now shows an explicit **Generate Attendance QR** button for each assigned session. The tutor must open check-in, display the QR and provide the session code. An enrolled learner opens the check-in link, enters their permanent learner attendance ID and the session code, and submits a pending check-in. The tutor then verifies Present, Late, Absent or Excused. Duplicate submissions are rejected. Learner IDs appear on the guardian's learner cards and, for QA demonstrations, on the tutor attendance list.

**Important limitation:** This static GitHub Pages build uses browser-local IndexedDB. Scanning the QR with a different phone or browser will not access the tutor's records. For a connected end-to-end demonstration, open the QR URL in another tab of the **same browser profile**. Real cross-device QR attendance requires a shared backend. The QR image service also requires internet access. Attendance IDs and session codes are QA identifiers, not secure authentication.

### Phase 2: Session management

Authorised organisation administrators and assigned tutors can create additional sessions, reschedule scheduled sessions, cancel sessions, and generate 1 to 12 recurring sessions. The schedule checks tutor weekly availability, unavailable dates, time ranges, and overlapping tutor sessions. Recurring generation validates all dates before saving any. Session creation, rescheduling, and cancellation create browser-local guardian notifications and simulated mailbox messages for enrolled learners. The current QA build does not deliver messages to other devices or browser profiles.

### Phase 3: Matching and placement

Provider-scoped placement now rechecks classroom status, assigned tutor, subject, mode, capacity, duplicate enrolments and overlapping learner classroom schedules before approval. Guardians can cancel pending requests or withdraw approved classroom placements. Automatic-approval classrooms use the same checks. When there are no recommendations, a guardian can submit an unmatched request for administrator review; the system does not create a classroom. Pending and historical decisions remain separate. This is a QA-only browser-local workflow, not secure production authorisation.

### Phase 4: Tutor membership

A QA account can have separate tutor memberships in multiple organisations. The sidebar provides a workspace selector when more than one active organisation membership exists. Organisation administrators can review organisation-code join requests, approve or reject them, and invite an existing QA account by email. The invited account accepts or declines from **My invitations** within the same browser profile. Approval or acceptance creates or activates an organisation-specific tutor profile. Removing a tutor requires reassignment of every affected classroom first; other organisation memberships remain intact. The development mailbox is simulated. Invitations to accounts not already present in the local QA browser are deliberately blocked, because cross-browser email invitations cannot be completed without shared persistence.

### Phase 5: Private feedback

Guardians can open **My feedback** to submit one structured feedback record per learner and completed session after the learner's attendance has been verified as Present or Late. Feedback includes three 1–5 criteria, willingness to attend again, and optional comments. A submitted record can be edited for 24 hours from its original submission timestamp; afterwards it is read-only. Organisation administrators see the learner identity and feedback for their current organisation. Tutors see only feedback assigned to their current organisation-specific tutor profile, without learner identities. Submission and editing generate simulated administrator notifications. Existing seeded feedback is retained. This QA build is not a secure substitute for server-side access control.

### Phase 6: Operational reports

The Reports page contains the four approved reports: Matching Requests, Classroom Capacity, Attendance, and Tutor Activity. Administrators can access all four for their current organisation. Tutors can access capacity, attendance, and activity reports limited to their assigned classrooms. Date range, classroom, and tutor filters apply where relevant. Capacity figures are **current snapshots**, so historical date filters do not reconstruct past enrolments. The matching report counts submitted requests and their current decisions; the attendance rate uses verified attendance records (Present and Late counted as attended). Reports recompute from IndexedDB when opened or filters are applied. CSV exports include a UTF-8 BOM and basic spreadsheet-formula escaping. PDF exports are generated offline in-browser as simple paginated, text-only PDF documents; non-ASCII glyphs are transliterated or replaced in this QA version. Both exports use the currently selected report and filters. No public tutor quality ranking is produced.

### Phase 7: Notifications and interface polish

The signed-in workspace now displays a notification bell with unread count, a notification page, individual and bulk mark-as-read actions, and navigation to relevant pages. The existing toast component continues to display temporary action confirmations. Notification records are filtered by recipient and current organisation, and read status persists in IndexedDB. The GitHub Pages 404 recovery hand-off is now consumed by the main router. Additional English/Bahasa Melayu dictionary entries and responsive notification styles were added. This does not constitute complete translation coverage, cross-browser QA, or secure server-side permission enforcement.

### Presentation readiness fixes (sections 1-10)

The public QA banner has been removed, but this remains an IndexedDB-only demonstration: browser-local data, simulated sign-in, verification code and development mailbox are **not production security**. Changes include How It Works scrolling, rejection status propagation, a styled review-note form, organisation settings (profile and branches), tutor organisation-code request form, overlapping availability validation, unavailable dates, dynamic matching selectors, configurable classroom approval, unmatched-request contact tracking, guardian enrolment visibility and an attempted same-page QR download. If the external QR endpoint blocks cross-origin fetches, the application displays a save-image fallback. Browser testing remains required.
