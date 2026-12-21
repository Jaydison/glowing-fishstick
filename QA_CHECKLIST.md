# TutorBit QA checklist

## Smoke test
- Landing page loads without console errors.
- Language and theme controls work.
- Every QA profile can sign in and sign out.
- Reset demo data restores the original records.

## Critical isolation checks
- Organisation Administrator sees only ABC Tuition Centre data.
- Independent Tutor sees only Daniel Mathematics Tutoring data.
- Tutor cannot approve organisation applications.
- Guardian cannot open administrator functions.
- Tutor feedback is anonymous.

## Core journeys
- Submit provider and independent-tutor applications.
- Review, request information, approve, and reject applications.
- Invite a tutor and process an organisation-code join request.
- Create a classroom and generate sessions for a date range.
- Submit a provider-specific matching request.
- Confirm that wrong mode, full class, closed class, and wrong organisation are excluded.
- Approve a placement and verify capacity changes.
- Open QR-assisted check-in and finalise attendance.
- Submit feedback for a completed session.
- Review the four operational reports.

## Viewports
Test at 320, 375, 768, 1024, and 1440 CSS pixels in Chrome, Firefox, and Microsoft Edge.

## Severity
- Blocker: application cannot load or most roles cannot proceed.
- Critical: tenant leakage, unauthorized operation, negative capacity, private-data exposure.
- Major: required workflow cannot be completed.
- Minor: validation, translation, responsive, or accessibility issue with workaround.
- Cosmetic: visual inconsistency only.

## End-to-end organisation journey
- Create a new QA account with verification code `123456`.
- Submit a tuition centre or independent tutor application.
- Sign in with the newly created browser-local account and view pending status.
- Use Platform Administrator to add a review note, request information, and approve the application.
- Return to the new Organisation Administrator account and complete the onboarding tracker.
- Copy and open the provider-specific matching link.
- Submit a learner request and approve the placement.
- Confirm the classroom capacity increases only once.
- Print the matching poster and check the QR placeholder and provider route.

## Independent tutor activation regression
- Register an independent tutor and approve the application as Platform Administrator.
- Sign in again as the new independent tutor.
- Confirm both Organisation Administrator and Tutor navigation are available.
- Create a classroom without receiving “Add an active tutor first”.
- Confirm the automatically created tutor profile is active and assigned to the classroom.

## Provider-link routing regression
- Create and approve a new organisation with slug `test`.
- Copy its matching link and confirm it uses `#provider-match/test`.
- Open the link in another tab in the same browser profile.
- Confirm the fresh organisation, not ABC Tuition Centre, is displayed.
- Confirm its recommendations contain only that organisation's tutors and classrooms.
- Change the slug to an invalid value and confirm “Organisation not found” appears instead of a fallback tenant.
- Confirm the legacy format `#provider-match?org=test` still resolves correctly.

## Test-result regression suite, 22 November 2026
- Landing hero explains the preview purpose and no unexplained “One controlled journey” card remains.
- Switching to Bahasa Melayu translates landing, dashboard, forms, tables, actions, empty states and modal content, not navigation alone.
- Open matching page changes to the correct provider page immediately without refresh.
- Provider workspace displays a scannable QR image and a Download QR action.
- Classroom form explicitly requires an active tutor selection.
- Classroom can be edited, closed/reopened and deleted; related QA sessions/enrolments require confirmation and are cleaned up.
- Pending matching table contains pending requests only; approved/rejected requests appear in History.
- Matching request Selection displays the classroom or tutor name, never a raw ID such as `c1`.
- Each session has an Attendance QR action with session code, QR image and download action.
- Attendance cards show session/classroom details, check-in controls, enrolled learners and verification status.
- Selected learner is highlighted, exposed with `aria-pressed`, shown under the guardian name and repeated on the matching page.
- TutorBit wordmark has no space between Tutor and Bit.
- Independent tutor registration accepts up to two initial availability blocks.
- Tutor profile supports adding, editing and deleting multiple availability blocks.

## Case-test data integrity
- Deleting a classroom removes only its QA sessions and enrolments, never another organisation’s records.
- Classroom tutor choices contain active tutors from the current organisation only.
- Attendance QR contains the selected session ID and a generated session code.
- Invalid classroom or availability time ranges are rejected when end time is not later than start time.

## Public matching navigation regression
- Open a provider matching link in a normal tab.
- Select Home in the header and confirm the landing page renders immediately without refresh.
- Return to the provider matching page, then select How it works and Support; each destination must render immediately.
- Select QA sign in and confirm the sign-in page renders immediately.
- Use the browser Back and Forward buttons between Home, QA sign in and provider matching.
- Confirm the URL hash and visible page remain synchronized after every navigation action.

### Attendance presentation regression
- Sign in as a tutor and open Attendance; confirm Generate Attendance QR appears on each assigned session.
- Open check-in and open the generated check-in URL in a second tab in the same browser profile.
- Enter the enrolled learner's attendance ID and the displayed session code; confirm a pending check-in is created.
- Return to the tutor tab and confirm the learner shows pending verification; choose Present or Late and confirm it is verified.
- Submit the same learner's check-in again; confirm duplicate submission is rejected.
- Close check-in and confirm the public check-in form is unavailable after refreshing the second tab.
- Test an invalid learner ID and an invalid session code.
- Check the attendance layout at 320px and 375px widths.
- Cross-device QR scanning is NOT supported in this IndexedDB-only build.

### Session management regression
- Add an extra session within assigned tutor availability, including outside the classroom's regular day.
- Reject end time before start time, unavailable date, out-of-availability time and overlapping tutor session.
- Reschedule an existing scheduled session and confirm its new time and guardian notification.
- Cancel a scheduled session, verify check-in closes and guardian notification and simulated email are created.
- Generate recurring sessions using the classroom day; verify 1–12 occurrence limit and no partial writes on conflict.
- Confirm a tutor cannot manage a different organisation's classroom or another tutor's assigned classroom.
- Confirm completed/cancelled sessions cannot be rescheduled.

### Phase 3 placement regression
- Submit a provider-scoped classroom request and approve it once; verify exactly one active enrolment.
- Attempt approval when full, closed, wrong-organisation or when tutor inactive; verify rejection.
- Try enrolling one learner in overlapping classrooms; verify conflict protection.
- Check automatic approval against capacity and duplicate enrolments.
- Cancel a pending request and withdraw an approved placement; confirm capacity is released.
- Search with no eligible options and submit an unmatched request; verify no classroom is created.
- Verify guardian access and tenant-specific administrator approval permissions.

### Phase 4 membership regression
- Invite an existing QA tutor email and accept from My invitations after switching to that account in the same browser profile.
- Confirm a second active organisation membership and use the workspace selector; no records from the other organisation should appear.
- Submit an organisation-code request and approve/reject it from the target organisation administrator account.
- Confirm accepting an invitation activates an organisation-scoped tutor profile.
- Attempt tutor removal with assigned classrooms; verify every classroom requires an active replacement tutor.
- Verify removal preserves the tutor's membership in other organisations and retains their account.
- Verify non-administrators cannot approve membership requests or remove tutors.

### Phase 5 feedback regression
- Guardian opens My feedback and sees only their learner profiles with completed sessions and verified Present/Late attendance.
- Pending, Absent, Excused or unverified attendance must not permit submission.
- Submit scores (1–5), attend-again preference and optional comments for an eligible session.
- Confirm only one feedback record exists per learner/session and editing updates it rather than duplicating it.
- Edit within 24 hours; verify a record older than 24 hours is read-only.
- Organisation administrator sees the learner source; tutor sees anonymous feedback without learner names.
- Confirm no feedback from other organisations is displayed and no public tutor rankings are generated.

### Phase 6 reports regression
- Organisation Administrator sees all four operational reports; tutor sees only assigned-classroom reports.
- Test date range, classroom and tutor filters; reject invalid date ranges and out-of-scope IDs.
- Matching report includes submitted, pending, approved, rejected and placement-rate metrics.
- Capacity report shows current enrolments, available seats and utilisation; date filters do not reconstruct historical capacity.
- Attendance report shows Present, Late, Absent, Excused and verified attendance rate.
- Tutor activity report counts assigned classrooms, scheduled sessions and completed sessions without quality ratings.
- Export filtered reports as CSV and PDF; verify both files open and contain the expected scoped records.
- Switch organisation workspaces and confirm no records leak into another provider's reports.

### Phase 7 notification and polish regression
- Trigger session, placement and feedback events and check the correct recipient's unread count.
- Mark one notification as read, then mark all as read; refresh and confirm persistence.
- Click Open on a notification and verify navigation to the relevant page and authorised workspace.
- Switch organisation workspaces and ensure unrelated notifications do not appear.
- Confirm temporary action toast still appears after supported actions.
- Verify the notification bell and cards at 320px, 375px, 768px and desktop widths.
- Switch English/Bahasa Melayu and inspect new notifications, reports, attendance and feedback screens for untranslated strings.
- Verify deep-link recovery, browser Back and Forward, and provider matching navigation without refresh.

### Corrective build regression checks
- Organisation Administrator: sidebar Organisation Settings opens, saves and persists description, contact, branches and modes.
- Tutor: Join organisation form submits an active provider code; administrator can approve the pending request.
- Platform Administrator: reject an application, then sign in as the applicant and verify rejected status.
- Platform Administrator: edit and save multiline internal notes.
- Guardian: verify current classroom enrolments appear in the dashboard.
- Create a new classroom subject/topic/level and confirm it appears in provider matching.
- Verify tutor availability blocks cannot overlap; add and remove unavailable dates.
- Configure Automatic approval for a classroom and verify its saved policy.
- Check How It Works scrolling, registration modal closing, matching request history and QR download manually.

### v0.8.5 regression
- Guardian submits a pending request: it appears only in Pending requests.
- Administrator approves or rejects: after guardian refresh, the request appears only in Request history.
- Guardian cancels a pending request or withdraws an approved placement: status moves into history.
- Another organisation's requests must not appear, even if the guardian has a separate membership there.

### v0.8.6 availability regression
- Add or edit a block that covers an existing session: save succeeds.
- Shrink/move the only block covering an existing session: save is rejected with session date/time.
- Delete the only block covering an existing session: deletion is blocked.
- Delete a redundant block while another block covers the session: deletion succeeds.
- Cancel the conflicting session and retry the change: change succeeds.

### v0.8.7 onboarding regression
- Newly approved organisation: confirm only milestones backed by existing data are marked complete.
- Click Open for incomplete profile, tutor, classroom, session and matching steps; verify correct navigation.
- Create the required records and return to Dashboard; milestones update.
- Delete/close the last relevant record; the corresponding milestone must no longer be complete.

### v0.8.9 application regression
- Platform Administrator rejects a pending application; confirm organisation and membership status are rejected.
- Sign in as the rejected applicant in the same browser profile; confirm Rejected status on dashboard and notification.
- Approve an independent tutor; confirm organisation, membership and tutor profile all become active.
- Non-platform users cannot approve/reject applications; decisions cannot be applied twice.

### v0.9.0 code-request regression
- Admin views Members and reads the organisation code; there is no Simulate code request button.
- Existing QA tutor signs in in the same browser profile, enters that code under Join organisation, sees Pending.
- Admin switches to the target organisation, sees request and approves; tutor sees Active and organisation-specific profile.
- Repeat with rejection; tutor sees Rejected and can resubmit.
- Unknown code, duplicate pending request and cross-organisation administration are rejected.

### v0.9.2 branch regression
- Add two branches under Organisation Settings; verify both appear when creating a classroom.
- Create a Physical classroom at each branch and confirm its stored/displayed branch.
- Edit the classroom branch and confirm persistence after refresh.
- Reject a branch not configured in the current organisation; Online mode stores Online.

### v0.9.3 matching input regression
- Add a new classroom day and branch, reopen provider-specific matching, and confirm both appear.
- Change organisation learning modes and verify matching mode options update.
- Verify another organisation's days and branches are not included.
- Earliest acceptable start date is no longer prefilled with an obsolete date.

### v0.9.4 unmatched request regression
- Submit an unmatched request as guardian; confirm administrator sees Mark contacted in Pending.
- Click Mark contacted, cancel the dialog, and confirm the request stays Pending.
- Submit a nonempty follow-up note; confirm request moves to History with status Contacted and guardian notification.
- Verify repeat submission and cross-organisation attempts are rejected.

### v0.9.5 follow-up history regression
- Mark an unmatched request contacted with a note.
- In History, click View follow-up and confirm note and timestamp are displayed.
- Confirm no View follow-up button appears for requests without notes.
- Confirm only the current organisation administrator can view the note.

### v0.9.6 poster regression
- From Organisation Administrator dashboard, open Printable poster and verify the URL matches Copy Matching Link.
- Confirm QR image loads before clicking Print poster; scan it to verify the correct organisation.
- Simulate image service failure and confirm warning appears.
- Check printed page does not include the Print poster button.

### v0.9.7 classroom isolation regression
- Organisation Administrator can edit and close/reopen classrooms in their current organisation.
- Tutor and guardian cannot submit classroom creation/edit actions.
- Attempt editing or toggling a classroom ID belonging to another organisation: no record changes.
- Switch organisation workspaces and confirm classroom actions affect only the selected organisation.

### v0.9.8 registration regression
- Open each registration type and close with Cancel/X; reopening starts with a fresh form.
- Close with Escape and confirm form is removed.
- Submit invalid verification code and duplicate email; dialog stays open with feedback.
- Submit valid organisation and independent tutor applications; after save, dialog closes and confirmation appears.
- Sign in as applicant in the same browser profile and verify pending status.

### v0.9.9 matching-link onboarding regression
- Open the organisation's valid provider-specific link in the same browser profile.
- Return to Organisation Administrator dashboard: matching-link onboarding step is complete.
- Refresh and confirm the completion persists.
- Open a nonexistent provider slug: no unrelated organisation's milestone changes.

### v1.0.0 QR regression
- Disable internet access after loading the site and verify matching QR preview remains visible.
- Download provider QR as PNG; verify it saves directly and decodes to the correct #provider-match/slug URL.
- Generate session attendance QR; verify it encodes the session-specific check-in URL.
- Open printable poster and verify its QR is visible without an external QR endpoint.
- Test long provider URLs and non-ASCII organisation slugs.

### v1.0.1 attendance QR regression
- Open a session Attendance QR dialog as its tutor; download and verify the file is an actual PNG.
- Decode the PNG and confirm it opens the correct #checkin/session-id route.
- Try a different organisation or unassigned tutor; download must be denied.
- Confirm QR preview, Open/Close check-in and attendance verification remain usable.

### v1.0.2 check-in permissions regression
- Assigned tutor and current organisation administrator can open and close scheduled session check-in.
- Unassigned tutor, guardian and other-organisation user cannot toggle check-in.
- Cancelled/completed session check-in cannot be opened.
- Existing attendance QR generation and learner pending check-in still work.

### v1.1.0 coordinated regression
- Reproduce every defect in BUG_REGISTRY.md, marking PASS/FAIL only after actual browser interaction.
- Use two tabs in the same browser profile for attendance: submit, verify immediate tutor update, close check-in, submit from stale tab and expect rejection.
- Switch between two provider workspaces; browser Back must not switch admin workspace to Platform or show old recommendations.
- Confirm guardian selection filters My Requests and cancellation buttons to only that learner.
- Check physical-only provider cannot create online classroom or choose Online matching branch.
- Test independent tutor registration defaults, phone update, tutor expertise, onboarding and membership reapplication.
- Open in-app printable poster, print preview, and verify QR/link.
- Check mobile navigation and horizontal overflow at 320px and 390px; check Bahasa Melayu forms/settings/actions.

### v1.1.1 targeted regression
- Guardian opens another provider's matching link, signs in and selects a classroom with available seats; the resulting request belongs to the new provider and the correct learner profile.
- Verify Present status displays as Verified: Present, and Malay mode displays Disahkan: Hadir.
- Test Malay landing, registration organisation types, weekdays, modes, settings, matching, attendance and validation messages.
- At 320px and 390px, trigger an invalid registration toast then tap Cancel; the modal must close without intercepted clicks.


### v1.1.2 focused Malay regression
- In Malay mode, retest 3.1, 3.2, 3.3, 3.6, 3.7, 3.8, 3.13, 3.16, 3.18, 3.19, 3.20 and 3.21 from the user's latest report.
- Ensure weekday option values still save English canonical day names and provider modes remain Physical/Online internally.
- Switch back to English and verify registration, matching and attendance remain functional.

### v1.1.3 focused regression
- 3.1: Landing section 4 heading displays 4. Urus pelaksanaan.
- 3.2: Skip link displays Langkau ke kandungan in Malay, and Skip to content in English.
- 3.7-3.8: Registration file warning and both consent declarations are translated.
- 3.13: Existing classroom schedule weekdays display Isnin through Ahad in Malay without changing stored values.
- 3.19: Recommendation reasons and differences show natural Malay, no mixed-language mode/supported phrases or English seat counts.
- 3.21: Attendance shows translated enrolment counts, pending verification and ID label.
- Repeat landing and registration checks at 320px and 390px.

### v1.1.4 focused Malay regression
- In Malay, an existing Saturday classroom schedule displays Sabtu; switch back to English and confirm Saturday.
- Matching recommendation displays Kelas, available-place count and Automatik for automatic approval; switch to English and confirm classroom / Automatic.
- Classroom schedule editing and matching approval logic still work with unchanged stored values.

### v1.1.5 focused regression

1. Give one guardian memberships in two organisations and generate at least one unread session alert in each. Record the counts before opening either list.
2. Open a session alert. Verify the session date, classroom and status. Mark all read in that workspace and refresh. Switch organisations and verify the second count and list are unchanged.
3. Use different learners for automatic and manual placements. Confirm each approval generates one alert. Select another learner and open the original alert. Verify the selected learner and request after refresh.
4. Check an existing profile with pre-upgrade alerts. Confirm older session messages remain readable and ambiguous learner names require selection.
5. Confirm an administrator sees Sessions once and can schedule from it. Give two tutors separate classrooms and compare the single and recurring session selectors.
6. In Malay, check session dates and errors, report filters and status values, feedback fields, attendance and notification messages. Switch back to English and check stored values and filters.


### v1.1.7 focused retest
- Notifications > switch organisation: stay on Notifications and #notifications, display only new workspace notifications.
- Malay Sessions > Reschedule: title Jadualkan semula sesi, blank required date says Sila isi medan ini, corrected form saves.
- Malay placement notification: correct learner and translated My Requests description, headings and actions.

#### v1.1.8 focused checks
- Public guardian registers, logs out and logs back in; creates two learners and edits one.
- Independent learner registers, edits profile, searches provider classes and submits a placement request.
- Guardian and learner can see only their own sessions, attendance, placement and notifications.
- Duplicate email and mismatched password rejected; provider context retained after registration.
- Existing admin, tutor, guardian, QR, feedback, reports and Malay workflows remain functional.
- Repeat in Chromium/Firefox and at 320px/390px. Do not reset existing IndexedDB.

#### v1.1.9 guest participation focused regression
- Tutor enables guest participation on scheduled session and copies session-specific link.
- Register a guest in same browser profile, reject duplicate email and full capacity.
- Open check-in, submit guest email plus correct code, reject wrong code and duplicate.
- Tutor verifies Present/Late/Absent/Excused, guest appears separately from enrolled learners.
- Closed/cancelled sessions reject guest check-in; unrelated tutors cannot toggle guest access.
- Existing attendance, capacity, placements, feedback, reports and localisation remain unchanged.
- Test mobile 320px/390px and same-profile second tab; no cross-device sync.
