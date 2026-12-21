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

### Corrective build
This build adds an Organisation Settings sidebar route and form, tutor code-request page, application rejection status synchronisation, multiline internal review notes, classroom approval policy, matching selectors sourced from provider classrooms and tutor expertise, unavailable-date controls and overlap validation, and guardian enrolment summaries. The QA banner was removed for presentation appearance only. This remains an IndexedDB-based QA application with simulated authentication and no shared backend. Browser-level verification is still required. Known gaps: custom classroom deletion modal, reliable cross-origin QR download, full matching-ranking calibration, full pending/history separation, and registration-modal root-cause verification.

### v0.8.1 Registration dialog correction
After a successful organisation or independent tutor application, TutorBit now waits for IndexedDB save, closes and clears the dialog, then renders the updated page. Invalid fields still keep the form open. Browser verification is required.

### v0.8.2 Classroom deletion confirmation
Classroom deletion now uses a TutorBit-styled confirmation showing related sessions, enrolments, matching requests, attendance and feedback record counts. Confirmed deletion removes these related browser-local records in the current organisation. Closing a classroom is recommended when records must be retained. Browser interaction testing is outstanding.

### v0.8.3 QR download correction
The matching QR Download button now attempts a Blob download rather than navigating to the external image URL. Browser cross-origin restrictions may prevent the external QR endpoint from being fetched; the UI then explains that the displayed image must be saved manually. A guaranteed offline download requires a bundled client-side QR encoder.

### v0.8.4 Matching recommendation labels

Recommendation labels now come directly from the matching algorithm, rather than being overwritten by the display component. A Best Match requires a score of at least 90 and no important differences; Good Match requires at least 70 and at most two differences; remaining eligible options are Possible Alternatives. Options sort by score, then preferred type and title. Scores remain internal and are not shown to learners. A deterministic Node test verified that an exact match is Best Match, an option with multiple differences is Possible Alternative, and another organisation's classroom is excluded. Full browser testing is outstanding.

### v0.8.5 Guardian request separation
The guardian My Requests page now shows pending requests and request history in distinct sections. It displays readable selected classroom/tutor names, filters to learners owned by the guardian in the current organisation, and retains cancellation/withdrawal actions. The administrator page already had separate pending/history sections. Browser QA is still outstanding.

### v0.8.6 Tutor availability schedule protection
Adding/editing/deleting a tutor's weekly availability blocks now checks that all non-cancelled scheduled or completed sessions assigned to that tutor remain covered by at least one weekly block. Changes that would strand a session are rejected with the affected date and time; reschedule first. This uses existing session records in the current IndexedDB profile. Browser regression testing remains outstanding.

### v0.8.7 Onboarding checklist
The organisation dashboard now shows ten onboarding milestones tied to existing organisation, tutor, expertise, availability, classroom, session and request records. Incomplete steps have Open buttons linking to relevant existing pages. A milestone is not marked complete merely because a placeholder UI exists. Browser navigation testing remains outstanding.

### v0.8.8 How It Works navigation
The How It Works link now uses a dedicated #how history entry and scrolls to the landing-page section. Browser Back/Forward and direct #how navigation restore the section instead of losing the location after a render. Browser interaction testing remains outstanding.

### v0.8.9 Application decision synchronisation
Platform application decisions now validate administrator access and pending application status, then synchronise application, organisation, applicant membership and independent-tutor profile statuses. The applicant receives a browser-local notification. Rejected applicants see Rejected rather than Pending when signing in to the same browser profile. Browser interaction verification remains outstanding.

### v0.9.0 Tutor-initiated organisation code requests
Removed the administrator's artificial "Simulate code request" button and its form/handler. Organisation administrators see the organisation code on Members and can share it with an existing QA tutor. Tutors use Join organisation to submit their own membership request in the same browser profile, and see pending, approved or rejected status. A rejected tutor can resubmit for review. Administrators use the existing Approve/Reject actions. No cross-browser sharing is available without a shared backend.

### v0.9.1 Workspace entry permissions
The organisation matching-link/QR workspace-entry card now appears only to the current organisation's active administrator. Guardians see learner enrolments instead; tutors and other roles do not receive administrator sharing controls. Browser verification remains outstanding.

### v0.9.2 Classroom branch selection
Classroom creation/editing now includes an explicit branch/location selector populated from the current organisation's saved branches. Physical classrooms must use a configured branch; online classrooms retain the Online location. The previous implicit tutor.branch assignment was removed. Browser interaction testing remains outstanding.

### v0.9.3 Provider matching input options
The provider-specific matching form now populates preferred days from current provider classrooms and tutor availability, learning modes from the provider's configured modes, and branches from provider settings, classrooms and tutor profiles. Removed the hard-coded Ayer Keroh/Saturday choices and stale November 2026 default start date. Subject, level and topic selectors remain dynamic. Browser verification is outstanding.

### v0.9.4 Unmatched request follow-up
An Organisation Administrator must now enter a follow-up note before marking an unmatched request Contacted. The note, actor and timestamp are saved in the browser-local request; the request moves from Pending to History and the guardian receives a simulated notification. Repeat actions and other-organisation requests are blocked. Browser interaction verification remains outstanding.

### v0.9.5 Unmatched follow-up history detail
Administrators can now open a saved follow-up note from the matching-request History table using View follow-up. The dialog displays the recorded note and timestamp, restricted to the current organisation. Browser interaction testing remains outstanding.

### v0.9.6 Printable matching poster
The printable provider poster now displays the real provider-specific matching URL rather than a decorative /o/slug/match path. It uses the actual QR endpoint and offers a Print poster button after the page opens, allowing time for the QR image to load. Failed QR loading displays a warning. The image endpoint still requires internet access; browser testing remains outstanding.

### v0.9.7 Classroom edit permission and organisation isolation
Classroom create/edit/close/reopen actions now require an active administrator membership in the current organisation. Both the click handlers and form submit handler check that the classroom belongs to the current organisation. An ID from another organisation is rejected without changing its data. This is a browser-local QA safeguard, not server-side security.

### v0.9.8 Registration dialog lifecycle
The modal Close button and Escape key now clear the previous form contents, and successful registration closes and clears the dialog after IndexedDB save, renders the landing page and displays a success toast. Invalid forms remain open. This is a source-level correction; browser interaction testing is still required.

### v0.9.9 Matching-link onboarding persistence
Opening a valid provider-specific matching page now persists the matchingOpened onboarding milestone to IndexedDB once. The previous implementation only mutated in-memory state, so the milestone could disappear after refresh. Invalid provider links do not complete the step. Browser interaction testing remains outstanding.

### v1.0.0 Local QR generation and PNG downloads
Provider matching QR previews, attendance QR previews and printable posters now use a bundled local MIT-licensed QR encoder rather than an external QR image endpoint. The provider Download QR button generates a 600px PNG using Canvas without CORS or internet. All generated QR images encode the exact current provider/session URL. The encoder is bundled in assets/js/qr.js. This is a code-level change; browser scan testing is still required.

### v1.0.1 Attendance QR PNG download
The Attendance QR dialog now uses a real Download QR button to create a PNG locally using the bundled QR encoder. The previous link downloaded SVG content under a misleading .png filename. Downloads are restricted to the current organisation's administrator or the assigned active tutor. Browser verification remains outstanding.

### v1.0.2 Attendance check-in permissions
Open/Close check-in now checks that the session and classroom belong to the current organisation, and that the signed-in user is the current organisation administrator or assigned active tutor. Cancelled and completed sessions cannot be reopened for check-in. This is a browser-local safeguard, not production authentication. Browser interaction verification remains outstanding.

### v1.0.3 Browser defect triage
This version addresses several navigation/notification display and attendance refresh defects from the browser report. See BUG_REGISTRY.md for the complete outstanding list. Simulated sign-in is retained across refresh using sessionStorage, but this is not production authentication. No browser end-to-end verification has been completed.

### v1.1.0 Coordinated browser-defect correction candidate
This release is based on the user's uploaded v1.0.3 source, not reconstructed earlier builds. Changes address route/workspace separation, learner-scoped requests, tutor expertise entry, mode/branch restrictions, membership reapplication reuse, classroom matching eligibility, registration defaults, organisation contact phone, attendance cross-tab refresh and stale check-in validation, a printable in-app poster, expanded Bahasa Melayu dictionary, and responsive navigation. See BUG_REGISTRY.md for exact status. **Source checks are not browser verification.** The QA build remains browser-local IndexedDB with simulated sign-in.

### v1.1.1 Targeted browser findings
- 10.7: Provider-specific placement uses the recommendation provider ID, not the guardian's previous workspace; an existing guardian can create a provider-scoped learner profile and membership when intentionally requesting placement through another provider's link. The request then appears in that provider's workspace.
- 13.13: Attendance verified statuses use capitalised display labels.
- 16.1–16.9: Expanded Bahasa Melayu dictionary, translated modal contents and validation toasts, and added weekday, mode, attendance and organisation-setting translations. Complete coverage requires browser verification.
- 17.8: Toast notifications no longer intercept clicks on registration form controls at mobile widths.
Browser end-to-end verification remains outstanding.


### v1.1.2 Malay localisation follow-up
Based on the user's 60-checkpoint v1.1.1 browser report (48 PASS, 12 FAIL), this update expands Bahasa Melayu coverage for landing How It Works headings, skip link, footer, registration block labels and guidance, matching navigation and recommendation details, provider modes, learner check-in instructions and attendance status descriptions. No workflow logic was intentionally changed. Browser verification is required.

### v1.1.3 Focused Bahasa Melayu corrections
Added explicit translations for landing-page delivery heading, accessibility skip link, registration document guidance and declarations, matching recommendation reasons and differences, classroom weekday display, attendance enrolment counters and attendance ID labels. Dynamic recommendation and attendance labels are localised before rendering to avoid mixed-language fragments. The source remains GitHub Pages-compatible. Browser verification at 320px and 390px is still required.

### v1.1.4 Malay display labels
Existing classroom schedule weekdays are translated at render time, and recommendation type/approval labels display Kelas and Automatik in Malay. Underlying stored values remain English for matching and approval logic. Source checks passed; browser verification pending.

### v1.1.5 Workspace notifications and operational screens

- The bell, notification list and read controls now use the same recipient and workspace filter. Both automatic and manual placement approvals notify the guardian.
- Opening a placement selects the correct learner and focuses the request. Session alerts open a read-only update with the original message and current session details for enrolled families.
- Organisation administrators can open Sessions from the sidebar. Both session forms list only open classrooms the current user may manage.
- Bahasa Melayu now covers the reported operations screens, forms, alerts and validation messages. Stored status codes and form values stay unchanged.
- Existing IndexedDB data needs no reset. Legacy session alerts retain the original message. Older placement alerts without a learner ID use an unambiguous name within the guardian's current workspace. If there is no unique match, the guardian chooses a learner.


### v1.1.7 Retest corrections
Workspace switching from Notifications now keeps the Notifications view and synchronises #notifications. Reschedule title is explicitly localised, and required-field validation has a Malay custom message. Placement request headings/actions are rendered in Malay directly. Browser QA is still required.

#### v1.1.8 Public guardian registration and learner self-service candidate
- Browser-local guardian and independent learner registration with provider choice, duplicate-email check, and login using existing QA password storage.
- Guardian-managed learner profiles, independent learner profile editing, matching requests, sessions, attendance and notifications.
- No AWS integration. Not secure authentication: passwords are stored in IndexedDB as QA values; use dummy credentials only.
- Browser interaction and full regression testing remain outstanding.

#### v1.1.9 Guest participation candidate
- Tutor or administrator can enable guest registration on a scheduled session, share a session-specific link, and see registered guests separately from enrolled learners.
- Guests register with dummy name and email, subject to remaining classroom capacity, then check in using registered email and session code when check-in is open. Tutor/admin verifies guest attendance.
- No account creation or recurring enrolment for guests. Guest records remain browser-local; real cross-device guest registration/check-in needs AWS backend.
- Source checks only. Browser QA and role/tenant regression tests outstanding.

#### v1.1.10 v1.1.9 QA retest corrections
- 19.14: Members, Classrooms, Applications, Organisations and Tutor profile now deny direct-route access to unauthorised roles. Classroom creation and organisation suspension handlers also check roles.
- Only active or suspended organisations offer Suspend/Reactivate; pending applications do not.
- Guardians get their own dashboard. The organisation onboarding workflow is shown only to organisation administrators.
- When you are signed in, the public header shows Dashboard instead of Sign In.
- Matching: branch options follow the learning mode (physical branches or Online), and the form keeps your selections after a search.
- Reports refresh as soon as you change the report type. New notification and feedback timestamps display as `YYYY-MM-DD HH:MM`.
- Fixed the sidebar Sign out contrast, the onboarding card layout and the dialog title/close row. Dialog Save/Cancel buttons stay visible (sticky).
- Added Malay labels for the guardian and learner registration buttons and dashboards, a visible build label (footer and QA tools) and an inline favicon (no /favicon.ico 404).
