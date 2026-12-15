# TutorBit v1.1.0 defect status
Baseline: user's uploaded v1.0.3 source. Status "Changed / needs browser test" means code changed, not verified.

## Changed, browser verification required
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

## Unresolved or limited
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
