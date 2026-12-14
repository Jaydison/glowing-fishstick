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

### Presentation readiness rechecks (sections 1-10)
- How It Works scrolls to the intended landing-page section.
- Registration succeeds, closes the dialog and shows a confirmation.
- Reject an organisation and verify both applicant dashboard and organisation status change to rejected.
- Save an internal review note using the styled multiline form.
- Update organisation profile, branches and modes; confirm the changes persist.
- Submit a tutor code request and approve/reject it as organisation administrator.
- Reject overlapping weekly tutor availability and create an unavailable date.
- Confirm matching choices reflect newly created classrooms and expertise.
- Choose Automatic approval on a classroom and test a matching request.
- Mark an unmatched request contacted and verify it moves to history.
- Confirm guardian dashboard shows current learner classroom enrolments.
- Test QR download; external QR service may block automatic download.
