# Blue Light Guardian developer fixes

Updated 26 November 2026. Test results are recorded through RUN-535.

This guide lists 54 work items. For each one, read what happened, make the needed app or server change, then follow the test checks. Some items need investigation or a product decision first. The cause has not been confirmed where this is stated.

No app fix has been completed or verified in this documentation update. All 54 items remain Open. The user confirmed that alarm delivery and deletion work. Live Sleep tracking is not built in this app and is outside this test scope.

## Who does the work

Flutter developer: app screens, buttons, forms, local state and navigation. Laravel developer: APIs, validation, database records, queries, server calculations and email jobs. Each issue names its developer tasks below. A Laravel investigation does not mean the server caused the bug.

## How to use the files

1. Open `index.html` to read each issue with its screenshots underneath.
2. Use the same issue ID in the Excel tracker and your development tickets.
3. Assign the app and server work. Flutter developer = frontend app screens and behaviour. Laravel developer = backend server, API and database work.
4. Find and record the real code files and API routes. This guide has no app source code, so it does not guess file locations.
5. Keep Status Open until work starts. Use Ongoing while fixing or waiting for the retest. Use Fixed only after the checks pass and evidence is recorded.
6. Add each test attempt to Retest log with build, tester, date, result and screenshots. A code change alone does not prove the issue is fixed.

Open is red, Ongoing is amber and Fixed is green. If a decision or another fix is needed, write that in Notes. Keep the item Open or Ongoing as appropriate.

Use test records for deletion and migration checks. Do not risk existing user data. Remove private details from logs before sharing them. Do not include passwords, login tokens, reset codes or authorization headers.

## What to work on first

- SHIFT-07: stop one shift deletion from deleting another shift.
- AUTH-04 and SHIFT-03: find the missing reset email and missing saved shifts.
- PATTERN-01 and FLUID-05: fix pattern repeats and Fluid goal updates.
- Fluid totals and SLEEP-01, SLEEP-02, SLEEP-03: fix targets, calculations and star labels.
- Then work through filters, unsaved-change prompts, alarm editing and screen consistency.

Priorities are suggested: P0 is an urgent data-loss risk, P1 affects core tasks or calculations, and P2 covers usability and agreed improvements. Confirm the order with the team.

## Important test corrections

- Pattern Reset All followed by Apply works. The earlier failure was withdrawn.
- Five stars correctly shows Excellent. One-star and four-star labels need fixing.
- Alarm delivery and deletion passed by user confirmation.
- Live Sleep tracking is not implemented.


## AUTH-01 Clear old login errors and fix Dismiss

**Screen:** Login then Home and menu

**How to get there:** Login screen → sign in → Home → open menu

**Before you start:** A test account with a known password. Start logged out.

**Steps to repeat or inspect:** 1. Enter a wrong password and submit. 2. Enter the correct password and sign in. 3. Check Home and the menu for the old error. 4. Tap Dismiss if the error is visible.

**Route and test limits:** Login-to-Home and menu behaviour is recorded. Exact login button label is not recorded here.

Authentication. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The wrong-password message stayed on Home and the menu after a successful login. Waiting and tapping Dismiss did not remove it. Moving to another screen later removed it.

**Flutter developer tasks:** Remove the old error after login succeeds or the user leaves the login screen. Make Dismiss work. A late response must not bring back a dismissed error.

**Laravel developer tasks or checks:** Check whether old or delayed login responses cause the message to return. These screenshots do not show whether a login token is invalid.

**How to check the fix:** Enter a wrong password, then log in correctly. Home and the menu must show no old error. Dismiss an error and return to the screen. It must stay hidden. Check that logout and the PIN-expiry Dismiss button still work.

**Screenshots:** [E004](evidence/E004-wrong-password-rejected.jpg), [E005](evidence/E005-home-with-login-error.jpg), [E006](evidence/E006-menu-with-login-error.jpg), [E007](evidence/E007-login-error-still-visible.jpg), [E008](evidence/E008-login-after-logout.jpg), [E002](evidence/E002-empty-login-validation.jpg), [E009](evidence/E009-reopened-logged-out.jpg)

**Test record:** RUN-004–010. [Issue and pictures](BLG-Issues-and-Fixes.html#AUTH-01).

## AUTH-02 Reject an invalid reset email address

**Screen:** Password reset email form and code screen

**How to get there:** Login → password recovery → email form → code screen

**Before you start:** A safe invalid email address. Do not use private credentials.

**Steps to repeat or inspect:** 1. Open password recovery. 2. Enter an incorrectly written email address. 3. Submit once. 4. Check whether the app opens code entry and says a code was sent.

**Route and test limits:** Recovery screens are recorded. The exact link/button wording on Login is not confirmed in this export.

Password recovery. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** An incorrectly written email address opened the code screen. The app said a code had been sent.

**Flutter developer tasks:** Check the email format. Show the error beside the email field and keep the entered text. Stay on this screen until the request is accepted.

**Laravel developer tasks or checks:** Check the email format on the server too. Return a clear field error. Do not try to send mail to an invalid address.

**How to check the fix:** Try a blank address, an invalid address and a corrected valid address. Invalid addresses must not open the code screen or start an email send. Do not reveal whether an account exists.

**Screenshots:** [E014](evidence/E014-reset-code-screen-after-email-test.jpg), [E015](evidence/E015-reset-back-email-form.jpg), [E016](evidence/E016-zoho-email-overview.jpg), [E017](evidence/E017-zoho-domain-today-zero.jpg), [E018](evidence/E018-valid-email-code-screen-no-actions.jpg), [E019](evidence/E019-back-recovery-screen.jpg)

**Test record:** RUN-014–018. [Issue and pictures](BLG-Issues-and-Fixes.html#AUTH-02).

## AUTH-03 Show Verify and Resend on the code screen

**Screen:** Password reset code screen

**How to get there:** Login → password recovery → enter registered test email → code screen

**Before you start:** A registered test account. Email delivery may still be blocked by AUTH-04.

**Steps to repeat or inspect:** 1. Submit the test email. 2. Look for Verify and Resend. 3. Scroll. 4. Check with the keyboard open and closed. 5. Return to the code screen and check again.

**Route and test limits:** Code screen and missing controls are recorded. Exact Login recovery-link wording is not confirmed.

Password recovery. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** After entering a registered email address, the code screen showed no Verify or Resend controls. Scrolling did not reveal them. Both controls appeared on an earlier screen.

**Flutter developer tasks:** Show usable Verify and Resend controls when the screen first opens and when the user returns. Keep them reachable with the keyboard open. Explain any automatic verification or wait before resending.

**Laravel developer tasks or checks:** Return clear results for code checks, expired codes and resend requests. If a resend waiting period exists, return the real waiting time.

**How to check the fix:** Check the screen when first opened and reopened, with the keyboard open and closed, and with a blank or entered code. The user must have a clear next step. Test a real valid code after AUTH-04 is resolved.

**Needed first:** AUTH-04 must be resolved before testing the full reset process.

**Screenshots:** [E018](evidence/E018-valid-email-code-screen-no-actions.jpg), [E014](evidence/E014-reset-code-screen-after-email-test.jpg), [E019](evidence/E019-back-recovery-screen.jpg)

**Test record:** RUN-017. [Issue and pictures](BLG-Issues-and-Fixes.html#AUTH-03).

## AUTH-04 Find why reset emails do not arrive

**Screen:** Password reset email request and inbox

**How to get there:** Login → password recovery → enter registered test email → submit → check test inbox and mail provider

**Before you start:** Access to a registered test inbox. Laravel developer also needs safe server and mail-provider logs.

**Steps to repeat or inspect:** 1. Submit one reset request. 2. Record the request time and safe request ID. 3. Check inbox and spam. 4. Follow the request through server and provider logs. The recorded attempt still had no mail after 11 minutes.

**Route and test limits:** Missing email is user-reported and provider context is recorded. Do not send repeated requests or share reset codes.

Password recovery. P1. Investigation.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The tester received no reset email after 11 minutes. The email provider showed zero sends for Today. The earlier record of 111 minutes was corrected to 11 minutes.

**Flutter developer tasks:** Show whether the reset request was accepted or failed. Offer retry after failure. Do not say the email reached the inbox just because the request was accepted. Save useful error details without private data.

**Laravel developer tasks or checks:** Follow one test request from the app through server checks, the email job and the email provider. Check the environment, recipient and mail settings. Find where it stops before choosing a fix.

**How to check the fix:** Use one registered test account. Confirm the request reaches the provider and the email arrives. Complete the reset privately. Do not put passwords, tokens or reset codes in the report.

**Screenshots:** [E016](evidence/E016-zoho-email-overview.jpg), [E017](evidence/E017-zoho-domain-today-zero.jpg), [E018](evidence/E018-valid-email-code-screen-no-actions.jpg), [E014](evidence/E014-reset-code-screen-after-email-test.jpg), [E019](evidence/E019-back-recovery-screen.jpg), [E020](evidence/E020-home-after-relogin.jpg)

**Test record:** RUN-016–019. [Issue and pictures](BLG-Issues-and-Fixes.html#AUTH-04).

## SHIFT-01 Check shift start and end times

**Screen:** Set Shift Details in custom shift and cycle setup

**How to get there:** Shift Manager → + → Custom Shift → Next → Add shift → Set Shift Details; also inspect the cycle entry form

**Before you start:** Use an unsaved working-shift draft. Agree equal-time rules first.

**Steps to repeat or inspect:** 1. Choose Day. 2. Set start and end to 00:00. 3. Submit the entry to the draft list. 4. Check for an error and whether the entry is added. Do not report a server save from this draft-only check.

**Route and test limits:** Custom Shift route is recorded. The separate cycle entry shortcut should be checked in the current build. Final invalid save was not proved.

Shifts. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Day shifts with both times set to 00:00 were added to unsaved custom-shift and cycle lists. This does not prove the server saved them.

**Flutter developer tasks:** Check the shift duration before adding it to the list and before saving. Show a clear error for invalid times. Use separate rules for Rest Day and full-day leave.

**Laravel developer tasks or checks:** Check duration and dates when creating or updating a shift, including each shift in a batch. Use the agreed rules even if the app misses an error.

**How to check the fix:** After the time rules are agreed, reject equal-time working shifts where a positive duration is required. A valid Night shift across midnight must still save. Rest Day and leave must follow their own rules.

**Decision needed:** Agree what equal times mean, how full-day leave works and the longest allowed shift.

**Screenshots:** [E037](evidence/E037-day-shift-no-time-feedback.jpg), [E038](evidence/E038-zero-duration-day-shift-in-list.jpg), [E064](evidence/E064-cycle-zero-duration-day.jpg)

**Test record:** RUN-034,053. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-01).

## SHIFT-02 Keep the correct shift type and date when editing

**Screen:** Draft and saved shift editors including nested cycle entry editor

**How to get there:** Saved route: Shift Manager menu → Shift Schedule → select shift → Edit. Draft route: Custom Shift draft → select entry. Cycle route: Shift Cycle → select cycle → Update Shift Cycle → select entry.

**Before you start:** Use disposable shifts with known type, date and colour. Keep a second shift to check it is unaffected.

**Steps to repeat or inspect:** 1. Open the chosen entry. 2. Check date, type and colour before changing anything. 3. Cancel and reopen. 4. In a safe test, save a note-only or time-only change. 5. Reload and compare unchanged fields and other entries.

**Route and test limits:** Recorded issue spans several editors. Exact draft-row edit affordance varies and must be checked in the build.

Shifts. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Some draft and saved shift editors lost the selected type or showed a reset date or type. Some requests and saved values were still correct even when the field looked blank.

**Flutter developer tasks:** Load the selected shift's ID, date, type and colour. Wait for the type list to load before filling the fields. Do not replace saved values with defaults or values from another row.

**Laravel developer tasks or checks:** Check that the read response includes the correct type ID and date. Update only the selected shift. A blank field on screen does not prove the stored value was lost.

**How to check the fix:** Open a shift, make no changes, cancel and reopen it. Type, date and colour must stay correct. Save a note-only or time-only change. Other fields and other shifts must stay unchanged.

**Screenshots:** [E038](evidence/E038-zero-duration-day-shift-in-list.jpg), [E039](evidence/E039-draft-edit-type-blank.jpg), [E040](evidence/E040-shift-type-required.jpg), [E041](evidence/E041-shift-type-error-dropdown.jpg), [E042](evidence/E042-shift-type-error-after-selection.jpg), [E043](evidence/E043-corrected-day-draft.jpg), [E103](evidence/E103-generated-shift-edit.jpg), [E104](evidence/E104-generated-shift-edit-options.jpg), [E131](evidence/E131-annual-leave-before-draft-submit.jpg), [E132](evidence/E132-annual-leave-draft-row.jpg), [E134](evidence/E134-annual-leave-reopened-draft-reset.jpg), [E135](evidence/E135-annual-leave-draft-after-close.jpg), [E136](evidence/E136-annual-leave-final-confirmation.jpg), [E141](evidence/E141-night-editor-missing-type-optional-defaults.jpg), [E232](evidence/E232-saved-cycle-entry-editor-type-blank.jpg)

**Test record:** RUN-035–036,088,096,118–124,129,227. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-02).

## SHIFT-03 Find missing Training Patrol and Annual Leave shifts

**Screen:** Shift save result then Shift Schedule or calendar

**How to get there:** Shift Manager → + → Custom Shift → Next → Add shift → fill details → Submit draft → parent Submit → review → Yes, Proceed → View Shift Schedule

**Before you start:** A test account. Use Training, Patrol and Annual Leave separately. Use the source-run dates/types when reviewing the historical failure.

**Steps to repeat or inspect:** 1. Create one supported type with a known date and times. 2. Save once through review. 3. Record the response and new ID if returned. 4. Look for the record in Schedule and calendar. 5. Reload before retrying. Do not create duplicates to force a result.

**Route and test limits:** Custom save route is recorded. Some original submitted values were user-reported, so use the listed source runs for exact evidence limits.

Shifts. P1. Investigation.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The app reported that these shifts were created, but the expected records did not appear in the schedule or calendar. The Annual Leave request had the right date and type. Its success response had empty data.

**Flutter developer tasks:** Show success only when the save result confirms it. Reload the schedule after saving. If a shift is rejected or skipped, explain why and keep the entered values.

**Laravel developer tasks or checks:** Compare these shift types with working Day and Night saves. Check allowed types, database save results and schedule filters. An empty response alone does not prove the database insert failed.

**How to check the fix:** Create each supported type in a safe test. It must return a clear result and appear once on the chosen date after reload and reopen. Unsupported types must show a clear failure instead of success.

**Screenshots:** [E127](evidence/E127-training-missing-after-reported-save.jpg), [E128](evidence/E128-training-absent-list-follow-up.jpg), [E129](evidence/E129-training-absent-after-list-reopen.jpg), [E131](evidence/E131-annual-leave-before-draft-submit.jpg), [E132](evidence/E132-annual-leave-draft-row.jpg), [E134](evidence/E134-annual-leave-reopened-draft-reset.jpg), [E135](evidence/E135-annual-leave-draft-after-close.jpg), [E136](evidence/E136-annual-leave-final-confirmation.jpg), [E137](evidence/E137-annual-leave-missing-after-create.jpg)

**Test record:** RUN-114–126. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-03).

## SHIFT-04 Remove saved notes and breaks when switched off

**Screen:** Edit saved shift optional note and break fields

**How to get there:** Shift Manager menu → Shift Schedule → select saved shift → Edit

**Before you start:** A disposable editable shift with a saved note and valid break. Use a date allowed by the current edit policy.

**Steps to repeat or inspect:** 1. Open Edit. 2. Switch the note or break off. 3. Save once. 4. Reload and reopen the same shift. 5. Compare the saved field with the request and response. Restore a safe baseline when needed.

**Route and test limits:** Saved-shift edit flow is recorded. Past-date rules blocked one earlier note-removal check.

Shifts. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Turning off an optional note or break did not always remove the saved content. The valid Night break was restored after the invalid-break test.

**Flutter developer tasks:** When the user switches a field off, send a clear instruction to remove its saved value. Do not keep a hidden old value in the form.

**Laravel developer tasks or checks:** Agree how a request clears a value: omitted field, null, empty value or a separate clear action. Remove the value in the same save and return the result.

**How to check the fix:** Add a note and break, save, remove them, then reload and reopen. They must stay removed. Other shift values must stay unchanged. Compare the request, response and reloaded record.

**Screenshots:** [E107](evidence/E107-edit-past-shift-date-rejected.jpg), [E110](evidence/E110-note-remains-after-login.jpg), [E111](evidence/E111-shift-details-note-still-visible.jpg), [E145](evidence/E145-night-break-removal-check.jpg), [E146](evidence/E146-night-break-still-visible.jpg), [E147](evidence/E147-outside-shift-break-saved.jpg), [E148](evidence/E148-schedule-after-break-restoration-step.jpg), [E149](evidence/E149-night-valid-break-restored.jpg)

**Test record:** RUN-093–099,134–139. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-04).

## SHIFT-05 Keep breaks inside the shift times

**Screen:** Shift break fields and saved details

**How to get there:** Shift Manager menu → Shift Schedule → choose Night shift → Edit → break fields

**Before you start:** Disposable Night shift 24 November 22:00–25 November 06:00, or an equivalent allowed test date. Never use an important user shift.

**Steps to repeat or inspect:** 1. Enter a break 12:00–12:30 outside the shift. 2. In an isolated test, submit once. 3. Check validation, response and reloaded details. 4. Restore the valid break. Also check a valid next-day break after the fix.

**Route and test limits:** Original invalid interval and acceptance are recorded. Confirm date-edit restrictions before repeating the save.

Shifts. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** A break outside the shift times was accepted and shown in saved details.

**Flutter developer tasks:** Check the break's start and end against the full shift dates and times. Handle midnight correctly. Show the date when the time alone could be confusing.

**Laravel developer tasks or checks:** Check that the break is inside the shift, that its end follows its start and that its duration meets the agreed rules. Check both create and update requests.

**How to check the fix:** Reject breaks before the shift, after the shift or outside a shift across midnight. Accept a valid overnight break. A rejected save must leave the original record unchanged.

**Screenshots:** [E147](evidence/E147-outside-shift-break-saved.jpg), [E148](evidence/E148-schedule-after-break-restoration-step.jpg), [E149](evidence/E149-night-valid-break-restored.jpg)

**Test record:** RUN-136–139. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-05).

## SHIFT-06 Agree how to handle overlapping shifts

**Screen:** Set Shift Details and schedule overlap result

**How to get there:** Shift Manager → + → Custom Shift → Next → Add shift → Set Shift Details → review and save

**Before you start:** Disposable Early shift 06:00–14:00 and candidate Day shift 12:00–16:00 on the same date. Original test date was 22 November.

**Steps to repeat or inspect:** 1. Prepare the overlapping Day entry. 2. Check for a conflict warning. 3. In an isolated test, complete the save. 4. Reload Schedule. Compare the result with the overlap rule agreed by product.

**Route and test limits:** Original overlap is recorded. Reject-versus-override policy still needs a decision.

Shifts. P1. Decision.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** On 22 November, Day 12:00–16:00 and Early 06:00–14:00 both existed. The app gave no warning about the overlap.

**Flutter developer tasks:** After the rule is agreed, show which shifts overlap. Block the save or offer an approved override. Keep the user's entered values.

**Laravel developer tasks or checks:** Check full dates and times against saved shifts and other shifts in the same batch. Use the same overlap rule when creating, editing and scheduling.

**How to check the fix:** Test an overlap, shifts that meet at the same time and shifts across midnight. Each must follow the agreed rule. An edit must not create an overlap without the required warning.

**Decision needed:** Decide whether to block overlaps or allow an explicit override. Agree whether shifts may meet at the same start/end time.

**Screenshots:** [E202](evidence/E202-overlap-form-nov22-day-1200-1600.jpg), [E203](evidence/E203-overlap-candidate-added-to-draft.jpg), [E204](evidence/E204-overlap-final-confirmation-generic-warning.jpg), [E205](evidence/E205-overlap-save-reports-success.jpg), [E206](evidence/E206-original-early-preserved-after-overlap-submit.jpg), [E207](evidence/E207-overlapping-nov22-shifts-coexist.jpg)

**Test record:** RUN-195–200. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-06).

## SHIFT-07 Delete only the selected shift

**Screen:** Selected shift details and delete confirmation

**How to get there:** Shift Manager menu → Shift Schedule → select the Day test shift → Delete Shift Schedule → confirmation

**Before you start:** Two disposable same-date shifts with distinct IDs: Day 12:00–16:00 and Early 06:00–14:00. Do not use real user records.

**Steps to repeat or inspect:** 1. Open Day and confirm its ID and times. 2. Tap Delete Shift Schedule. 3. Check Cancel first. 4. In the isolated test only, confirm deletion of Day. 5. Reload Schedule, calendar and restart. 6. Check that Early still exists.

**Route and test limits:** Delete route and loss of both same-date entries are recorded. High-risk test: do not repeat against existing records.

Shifts. P0. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Deleting one Day shift also removed the unselected Early shift on the same date. Both were still missing after restarting the app. Manually adding Early again did not fix the bug.

**Flutter developer tasks:** Send the selected shift's unique ID. Name that shift in the confirmation. Remove only that row after the server confirms success.

**Laravel developer tasks or checks:** Check the delete query, user permissions and number of deleted rows. Delete by the selected shift ID, not by date. The exact cause is still unknown.

**How to check the fix:** Use two disposable test shifts on the same date. Delete one. Check the response, reloaded list, calendar and app restart. The other must remain. Cancel must delete nothing.

**Needed first:** Use disposable test records. Do not repeat this test on existing user shifts.

**Screenshots:** [E208](evidence/E208-overlap-test-day-details-before-cleanup.jpg), [E207](evidence/E207-overlapping-nov22-shifts-coexist.jpg), [E209](evidence/E209-single-shift-delete-confirmation.jpg), [E210](evidence/E210-delete-cancel-preserves-both-shifts.jpg), [E211](evidence/E211-test-shift-delete-reports-success.jpg), [E212](evidence/E212-delete-selected-day-both-nov22-missing.jpg), [E213](evidence/E213-both-nov22-absent-after-relaunch.jpg), [E206](evidence/E206-original-early-preserved-after-overlap-submit.jpg), [E214](evidence/E214-original-early-restoration-form.jpg), [E215](evidence/E215-early-baseline-restored-schedule.jpg)

**Test record:** RUN-201–208. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-07).

## SHIFT-08 Check the dates and scope before bulk deletion

**Screen:** Delete Shift bulk scope form

**How to get there:** Shift Manager → open Delete Shift form → Delete Type → single date or date range

**Before you start:** Read-only inspection first. Use a disposable account for any actual delete.

**Steps to repeat or inspect:** 1. Select a date range. 2. Choose an end date before the start. 3. Check immediate validation without confirming deletion. 4. Switch to single-date mode and check hidden dates do not carry over. 5. Preview/commit checks must wait for a safe test setup.

**Route and test limits:** Delete form and scope controls are recorded. The exact menu item used to open the form is not confirmed here. Reversed-range deletion was not submitted.

Shifts. P1. Investigation.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Single-date and date-range controls were checked. The form allowed an end date before the start date without an immediate error. That reversed range was not submitted for deletion.

**Flutter developer tasks:** Reject an end date before the start date. Before confirmation, show the dates covered and the number of shifts to delete. Ignore hidden range fields in single-date mode.

**Laravel developer tasks or checks:** Check the dates, selected scope, allowed records and user permissions. Return an accurate preview. Delete the agreed records together, without a partial result.

**How to check the fix:** A reversed range must delete nothing. Switching between one date and a range must not carry over hidden dates. The preview and actual deleted IDs must match.

**Decision needed:** Agree whether both boundary dates are included and what the preview must show before running a delete test.

**Screenshots:** [E155](evidence/E155-delete-shift-initial-form.jpg), [E156](evidence/E156-delete-scope-options.jpg), [E157](evidence/E157-delete-single-date-default.jpg), [E158](evidence/E158-delete-date-range-defaults.jpg), [E159](evidence/E159-delete-reversed-date-range.jpg), [E160](evidence/E160-delete-range-before-scope-switch.jpg), [E161](evidence/E161-delete-single-date-retains-range-start.jpg), [E162](evidence/E162-delete-range-restored-after-scope-switch.jpg)

**Test record:** RUN-145–153. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-08).

## SHIFT-09 Use one rule for editing past shifts

**Screen:** Edit a past saved shift

**How to get there:** Shift Manager menu → Shift Schedule → select a past shift → Edit → optional note

**Before you start:** A disposable past shift. The historical blocked attempt used a 6 November shift.

**Steps to repeat or inspect:** 1. Open the past shift. 2. Switch the note off or make an allowed note-only change. 3. Submit once in the safe account. 4. Record any past-date error. 5. Compare with the agreed past-edit policy.

**Route and test limits:** Past-edit validation block is recorded. Whether the edit should be allowed remains a product decision.

Shifts. P2. Decision.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The app offered an edit screen for a past shift, but past-date validation blocked a note-removal test.

**Flutter developer tasks:** Show or disable edit actions based on the agreed rule. Explain restrictions before the user starts editing.

**Laravel developer tasks or checks:** Use the same past-date rules as the app. Separate rules for creating a shift from rules for editing one. Check which fields the user may change.

**How to check the fix:** Check past, current and future shifts. The app and server must allow or reject the same edits. An allowed note-only edit must not fail an unrelated date check.

**Decision needed:** Agree which fields can be changed on past shifts and who may change them.

**Screenshots:** [E107](evidence/E107-edit-past-shift-date-rejected.jpg)

**Test record:** RUN-095–096. [Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-09).

## CYCLE-01 Show newly created cycles first

**Screen:** Shift Cycle list after creating a cycle

**How to get there:** Shift Manager menu → Shift Cycle → create a cycle → save → return to Shift Cycle list

**Before you start:** A disposable new cycle with a distinct name. Existing cycles should be present.

**Steps to repeat or inspect:** 1. Create and save one valid cycle. 2. Return to the list. 3. Reload and reopen the list. 4. Check whether the new cycle is first. 5. Editing an older cycle must not change creation order.

**Route and test limits:** List and newly-created-last result are recorded. Exact create-button label is not confirmed here.

Shift cycles. P2. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** A new cycle appeared at the bottom. The requirement is to show the newest created cycle first.

**Flutter developer tasks:** Sort by creation time, newest first. Keep the order after search, filters and returning to the list. Use a consistent order when creation times match.

**Laravel developer tasks or checks:** Return cycles in the agreed creation order across all pages, or return the fields the app needs to sort. Do not sort by last update time instead.

**How to check the fix:** Create a disposable cycle. It must appear first after reload and reopen. Editing an older cycle must not change its creation order.

**Screenshots:** [E228](evidence/E228-new-cycle-last-in-list.jpg), [E229](evidence/E229-qa-edit-only-saved-details-editable.jpg), [E235](evidence/E235-cycle-list-after-update.jpg), [E236](evidence/E236-cycle-list-second-post-update-image.jpg), [E244](evidence/E244-cycle-renamed-list-three-days.jpg), [E243](evidence/E243-cycle-renamed-saved-details.jpg), [E242](evidence/E242-cycle-rename-prepared-editor.jpg), [E247](evidence/E247-cycle-added-late-four-day-list.jpg), [E248](evidence/E248-cycle-added-late-saved-details.jpg)

**Test record:** RUN-221,230,237,240. [Issue and pictures](BLG-Issues-and-Fixes.html#CYCLE-01).

## CYCLE-02 Use the right labels when viewing and updating cycles

**Screen:** View Shift Cycle and Update Shift Cycle

**How to get there:** Shift Manager menu → Shift Cycle → select a test cycle → Update Shift Cycle

**Before you start:** An unused disposable cycle, such as the recorded QA Edit Only fixture.

**Steps to repeat or inspect:** 1. Compare details with the editor. 2. Inspect the shift-type label. 3. Make one safe name, time or count edit. 4. Save and read the success message. 5. Reload and check there is one correct updated cycle.

**Route and test limits:** View/update screens and wrong success wording are recorded.

Shift cycles. P2. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** View and edit screens looked too similar. A shift-type field said Cycle Name. Updating a cycle showed a creation-success message.

**Flutter developer tasks:** Make view and edit screens easy to tell apart. Change the wrong field label to Shift Type. Show an update message with the saved cycle's details. Keep separate cycle saves working.

**Laravel developer tasks or checks:** Check that an update returns the updated cycle ID. The wrong success message alone does not prove a duplicate was created.

**How to check the fix:** Change the name, hours or count, and add an entry. The app must show an update message and keep one correct cycle. Cancel without changes must leave it unchanged.

**Screenshots:** [E229](evidence/E229-qa-edit-only-saved-details-editable.jpg), [E230](evidence/E230-unused-cycle-editor-initial-values.jpg), [E234](evidence/E234-cycle-update-shows-created-success.jpg), [E245](evidence/E245-cycle-add-entry-blank-sheet.jpg), [E252](evidence/E252-cycle-name-help-expanded-details.jpg)

**Test record:** RUN-223,229,238,244–245. [Issue and pictures](BLG-Issues-and-Fixes.html#CYCLE-02).

## CYCLE-03 Remove the cycle menu that does nothing

**Screen:** Update Shift Cycle three-dot menu

**How to get there:** Shift Manager menu → Shift Cycle → select a cycle → Update Shift Cycle → three-dot control

**Before you start:** Open the recorded unused test cycle. No changes are needed.

**Steps to repeat or inspect:** 1. Open Update Shift Cycle. 2. Tap the three-dot control once. 3. Check for a menu or other response. 4. Leave without saving.

**Route and test limits:** Inert control is recorded by user report. It is not the working navigation menu on the pattern list.

Shift cycles. P2. Defect.

**Assigned developer:** Flutter developer only.

**What happened:** The tester said the three-dot menu on Update Shift Cycle did nothing and asked for it to be removed.

**Flutter developer tasks:** Remove the unused menu. Keep it only if an agreed set of working actions is needed.

**Laravel developer tasks or checks:** No Laravel change is currently required for this issue. No server change is confirmed. If any menu actions are kept, support those actions with the correct permissions.

**How to check the fix:** No visible menu may do nothing when tapped. Any action kept must open the right screen. Opening it must not change data.

**Screenshots:** [E247](evidence/E247-cycle-added-late-four-day-list.jpg), [E248](evidence/E248-cycle-added-late-saved-details.jpg)

**Test record:** RUN-241. [Issue and pictures](BLG-Issues-and-Fixes.html#CYCLE-03).

## CYCLE-04 Explain zero days and why Save is unavailable

**Screen:** Cycle consecutive-day selector and Save state

**How to get there:** Shift Manager menu → Shift Cycle → select test cycle → Update Shift Cycle → entry day-count dropdown

**Before you start:** An unused test cycle with Day, Rest and Late entries. Keep all changes unsaved.

**Steps to repeat or inspect:** 1. Open the day-count selector. 2. Inspect/tap 0 day and note whether it can be selected. 3. Check positive counts in the draft. 4. In a separate safe draft, compare Save before/after adding Rest. 5. Cancel. Do not claim a server limit from a draft test.

**Route and test limits:** Zero-option and Save appearance checks are recorded. Actual Rest and maximum-count rules are not confirmed.

Shift cycles. P2. Improvement.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The zero-day option was red but could not be selected. Save changed appearance after adding Rest. We have not confirmed whether Rest is required.

**Flutter developer tasks:** Hide zero days or make it clearly unavailable. Explain the actual reason Save is blocked. Do not make zero look like a way to remove an entry.

**Laravel developer tasks or checks:** Confirm the allowed counts and cycle rules. Use the same checks on saved requests.

**How to check the fix:** The user must understand zero and any Save restriction. Positive counts must give the right total. A 30-day draft test must not be reported as a successful server save.

**Decision needed:** Confirm minimum entries, any Rest requirement and the largest allowed count.

**Screenshots:** [E066](evidence/E066-cycle-day-updated.jpg), [E067](evidence/E067-cycle-rest-day-added.jpg), [E223](evidence/E223-qa-edit-only-day-one-rest-reminder.jpg), [E224](evidence/E224-qa-edit-only-before-rest-added.jpg), [E225](evidence/E225-qa-edit-only-day-rest-save-available.jpg), [E255](evidence/E255-cycle-day-selector-zero-option.jpg), [E256](evidence/E256-cycle-day-selector-thirty-maximum.jpg), [E257](evidence/E257-cycle-late-thirty-day-draft.jpg), [E254](evidence/E254-cycle-combined-edits-relaunch-check.jpg)

**Test record:** RUN-055–056,217–218,249–253. [Issue and pictures](BLG-Issues-and-Fixes.html#CYCLE-04).

## PATTERN-01 Keep cycle days and repeat counts correct

**Screen:** Pattern review details and editor repeat values

**How to get there:** Shift Manager menu → Shift Pattern → create/review pattern; saved route: select pattern → Update Shift Pattern

**Before you start:** Use a disposable 2-day cycle and a pattern that repeats it twice. Keep the diagnostic pattern off the schedule.

**Steps to repeat or inspect:** 1. Note source cycle length 2 days. 2. Set 2 repeats during create. 3. Check review and save once. 4. Open details and editor. 5. Compare cycle days, repeats and total. 6. A safe name-only update must keep repeats.

**Route and test limits:** Recorded controlled fixture showed 2×2 during create, 1 day/4 repeats in details and 2 days/1 repeat in editor. Exact create entry shortcut is not confirmed here.

Shift patterns. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The source cycle had 2 days. Create and review showed 2 repeats. Details showed 1 day and 4 repeats. The editor showed 2 days and 1 repeat. The source cycle stayed correct.

**Flutter developer tasks:** Use separate fields for cycle days, repeat count and total days. Do not fill a missing repeat value with 1 and present it as saved data.

**Laravel developer tasks or checks:** Compare the create, read and update data for the cycle linked to the pattern. Check saved repeats and the total calculation. The current evidence does not prove database corruption.

**How to check the fix:** Create a pattern with a 2-day cycle repeated twice. Review, response, details and editor must all agree: 2 cycle days, 2 repeats, 4 total days. A name-only edit must keep the repeats. Do not apply the diagnostic pattern to a schedule yet.

**Screenshots:** [E078](evidence/E078-pattern-review.jpg), [E079](evidence/E079-pattern-success-name-mismatch.jpg), [E080](evidence/E080-saved-pattern-list.jpg), [E075](evidence/E075-pattern-two-repeats.jpg), [E081](evidence/E081-pattern-details-count-mismatch.jpg), [E082](evidence/E082-pattern-details-current.jpg), [E280](evidence/E280-unlocked-pattern-details-menu-and-summary.jpg), [E279](evidence/E279-pattern-list-navigation-menu.jpg), [E281](evidence/E281-pattern-update-prefill-cycle-repeat-mismatch.jpg), [E282](evidence/E282-pattern-nested-cycle-editor-prefill.jpg), [E283](evidence/E283-pattern-parent-after-nested-cancel.jpg), [E284](evidence/E284-pattern-repeat-text-opens-cycle-form.jpg), [E285](evidence/E285-pattern-details-after-clean-parent-cancel.jpg), [E286](evidence/E286-pattern-empty-name-inline-validation.jpg), [E287](evidence/E287-pattern-details-after-name-validation-cancel.jpg), [E288](evidence/E288-pattern-whitespace-update-cycle-duration-error.jpg), [E289](evidence/E289-pattern-details-after-technical-error-cancel.jpg), [E290](evidence/E290-pattern-list-before-isolated-creation.jpg), [E291](evidence/E291-new-pattern-method-sheet.jpg), [E292](evidence/E292-pattern-creation-method-options.jpg), [E293](evidence/E293-new-pattern-route-blank-cycle-form.jpg), [E294](evidence/E294-qa-pattern-update-cycle-save-review.jpg), [E295](evidence/E295-qa-cycle-confirmation-still-visible.jpg), [E296](evidence/E296-qa-pattern-update-cycle-created-success.jpg), [E297](evidence/E297-cycle-to-pattern-repetition-initial.jpg), [E298](evidence/E298-pattern-composition-two-day-cycle-two-repeats.jpg), [E299](evidence/E299-pattern-submit-opens-naming-sheet.jpg), [E300](evidence/E300-qa-pattern-create-review-restart-warning.jpg), [E301](evidence/E301-qa-pattern-success-wrong-name.jpg), [E302](evidence/E302-qa-pattern-saved-details-wrong-summary.jpg), [E303](evidence/E303-qa-pattern-editor-repeat-one-instead-two.jpg), [E310](evidence/E310-reuse-pattern-cycle-repetition-one.jpg), [E311](evidence/E311-reuse-pattern-name-prefilled.jpg)

**Test record:** RUN-068–071,275–300,307–308. [Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-01).

## PATTERN-02 Show the saved pattern name and correct screen wording

**Screen:** Final pattern review and create success

**How to get there:** Create cycle → save cycle → Add Cycle to Pattern → set repeats → Next → name pattern → review → final save

**Before you start:** A disposable pattern with a clear test name. Recorded name: QA Pattern Update Only.

**Steps to repeat or inspect:** 1. Set the test name. 2. Check the review wording and name. 3. Save once. 4. Compare the success name with list and details. Do not create another copy just because the message is wrong.

**Route and test limits:** Cycle-to-pattern stages and reviewed/saved names are recorded. Exact final confirmation-button wording should be checked in the build.

Shift patterns. P2. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Success showed Rotating Office Duty Schedule instead of QA Pattern Update Only. The saved name was later correct. Review wrongly referred to adding shifts to a cycle.

**Flutter developer tasks:** Show the pattern name returned by the successful save. Use Review pattern, Save pattern and a clear Back to edit label. Show start-over warnings only when work would really be lost.

**Laravel developer tasks or checks:** Return the saved pattern ID, name and result. The wrong name on screen alone does not prove a duplicate was created.

**How to check the fix:** Create a pattern with a clear test name. Review, success, list and details must show the same name and refer to a pattern.

**Screenshots:** [E078](evidence/E078-pattern-review.jpg), [E079](evidence/E079-pattern-success-name-mismatch.jpg), [E300](evidence/E300-qa-pattern-create-review-restart-warning.jpg), [E301](evidence/E301-qa-pattern-success-wrong-name.jpg), [E302](evidence/E302-qa-pattern-saved-details-wrong-summary.jpg), [E298](evidence/E298-pattern-composition-two-day-cycle-two-repeats.jpg)

**Test record:** RUN-068,297–299. [Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-02).

## PATTERN-03 Fix pattern menus and repeat editing

**Screen:** Pattern details/editor menus and blue repeat text

**How to get there:** Shift Manager menu → Shift Pattern → select pattern → three-dot control; then Update Shift Pattern → blue repeat text

**Before you start:** Use an existing pattern read-only. Do not save changes to shared cycles.

**Steps to repeat or inspect:** 1. Tap the details menu. 2. Open Update Shift Pattern and tap its menu. 3. Tap the blue repeat text on a cycle card. 4. Note whether it opens a repeat selector or Update Shift Cycle. 5. Exit without saving.

**Route and test limits:** These routes and the unexpected cycle-editor destination are recorded.

Shift patterns. P2. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The three-dot menus in pattern details and the editor did nothing. Tapping the blue repeat text opened a cycle editor instead of a repeat selector.

**Flutter developer tasks:** Remove unused menus or make agreed actions work. Give repeat editing its own clear control. Label the link to the source cycle separately.

**Laravel developer tasks or checks:** If repeat editing is added, update only the selected cycle's link within the pattern. Check permissions for the linked cycle and pattern.

**How to check the fix:** Every action must do what its label says. Changing repeats must affect only the selected pattern entry. Opening source-cycle details must keep the pattern draft.

**Screenshots:** [E082](evidence/E082-pattern-details-current.jpg), [E280](evidence/E280-unlocked-pattern-details-menu-and-summary.jpg), [E279](evidence/E279-pattern-list-navigation-menu.jpg), [E284](evidence/E284-pattern-repeat-text-opens-cycle-form.jpg), [E282](evidence/E282-pattern-nested-cycle-editor-prefill.jpg), [E281](evidence/E281-pattern-update-prefill-cycle-repeat-mismatch.jpg), [E283](evidence/E283-pattern-parent-after-nested-cancel.jpg)

**Test record:** RUN-072,276,280–281. [Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-03).

## PATTERN-04 Reject a pattern name made only of spaces

**Screen:** Update Shift Pattern name field

**How to get there:** Shift Manager menu → Shift Pattern → select a safe pattern → Update Shift Pattern → Pattern Name

**Before you start:** Disposable pattern. Record the current name and keep its cycles unchanged.

**Steps to repeat or inspect:** 1. Replace the name with spaces only. 2. Tap Update once. 3. Read the error and check its field. 4. Correct the name or cancel. 5. Reload to verify the saved name and cycles were not changed by the rejected attempt.

**Route and test limits:** Blank/spaces-only checks are recorded. Use a disposable pattern, not the shared historical fixture.

Shift patterns. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Blank-name validation appeared. A spaces-only name on update returned a technical cycle-duration error instead of a name error.

**Flutter developer tasks:** Remove leading and trailing spaces before checking the name. Show the required-name error beside the field. Keep the rest of the form.

**Laravel developer tasks or checks:** Check the trimmed name before unrelated processing. Return a clear name-field error for blank or spaces-only input.

**How to check the fix:** Blank and spaces-only names must be rejected without saving. After a valid name is entered, the old name error must clear and the cycle choices must remain.

**Screenshots:** [E286](evidence/E286-pattern-empty-name-inline-validation.jpg), [E287](evidence/E287-pattern-details-after-name-validation-cancel.jpg), [E288](evidence/E288-pattern-whitespace-update-cycle-duration-error.jpg), [E289](evidence/E289-pattern-details-after-technical-error-cancel.jpg)

**Test record:** RUN-283–286. [Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-04).

## PATTERN-05 Make pattern setup easier without losing saved cycles

**Screen:** Cycle-to-pattern naming repeats and review flow

**How to get there:** Create cycle → save → Add Cycle to Pattern → repetition sheet → Next → name pattern → review

**Before you start:** Design review first. A separately saved disposable cycle. No forced draft loss was proved.

**Steps to repeat or inspect:** 1. Walk through repetitions, naming and review. 2. Read the start-over warning. 3. Check the agreed Back-to-edit behaviour in a test build. 4. Confirm that saved cycles remain even if a pattern draft is discarded.

**Route and test limits:** Flow and confusing warning are recorded. Combining screens and resumable drafts are proposed changes, not an existing feature or confirmed data-loss bug.

Shift patterns. P2. Improvement.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The naming, repeats and review steps made the tester worry about starting again after a mistake. We did not reproduce forced loss of the draft.

**Flutter developer tasks:** For design review, propose one builder with name, cycle cards, repeat controls and total days. Keep saved cycles and saved patterns as separate steps. Back to edit should keep the draft.

**Laravel developer tasks or checks:** If the design is approved, agree how drafts and retries work. A repeated save must not create duplicates. Discarding a pattern draft must not delete saved cycles.

**How to check the fix:** After design approval, make a mistake, return to edit and continue without losing the pattern choices. Separately saved cycles must remain.

**Decision needed:** Approve the simpler screen flow and whether drafts can be resumed.

**Screenshots:** [E297](evidence/E297-cycle-to-pattern-repetition-initial.jpg), [E298](evidence/E298-pattern-composition-two-day-cycle-two-repeats.jpg), [E299](evidence/E299-pattern-submit-opens-naming-sheet.jpg), [E300](evidence/E300-qa-pattern-create-review-restart-warning.jpg)

**Test record:** RUN-294–297. [Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-05).

## NOTIF-01 Keep notification category and read filters working together

**Screen:** Full Notifications page category and Read/Unread tabs

**How to get there:** Home → notification bell → Notifications → Activity → switch Unread/Read

**Before you start:** Test notifications in more than one category and read state. Avoid changing all messages at once.

**Steps to repeat or inspect:** 1. Select Unread and Activity. 2. Switch to Read without reselecting Activity. 3. Compare row categories with the highlighted filter. 4. Reselect Activity and compare. 5. Repeat in the other direction after the fix.

**Route and test limits:** Home full Notifications route and mismatched results are recorded. Shift Manager bell opens a different sheet.

Notifications. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Switching Read and Unread kept Activity highlighted but showed shift notifications. Selecting the category again restored the right results.

**Flutter developer tasks:** Use the selected category and read status together for loading and displaying results. Keep both selections. Do not let an older response replace newer results.

**Laravel developer tasks or checks:** Check that the query and cached results use both category and read status. The exact cause is not yet confirmed.

**How to check the fix:** For every category, switch between Read and Unread. Every row must match both selections. Keep individual Mark as read and saved read state working after reopen.

**Screenshots:** [E181](evidence/E181-read-activity-shows-shift-messages.jpg), [E174](evidence/E174-home-notifications-read.jpg), [E182](evidence/E182-read-activity-empty-after-category-reselection.jpg), [E183](evidence/E183-unread-activity-after-status-switch-unfiltered.jpg), [E180](evidence/E180-unread-activity-category.jpg), [E184](evidence/E184-unread-activity-filter-restored.jpg), [E185](evidence/E185-activity-progress-removed-stay-active-unread.jpg), [E186](evidence/E186-activity-progress-confirmed-read.jpg), [E187](evidence/E187-activity-progress-read-after-relaunch.jpg)

**Test record:** RUN-170–176. [Issue and pictures](BLG-Issues-and-Fixes.html#NOTIF-01).

## NOTIF-02 Use the same blue bell icon on all screens

**Screen:** Notification bell in Sleep History and other headers

**How to get there:** Open Home; then Sleep Tracker → Sleep History; compare notification bells

**Before you start:** Read-only screen comparison. No notification state changes are needed.

**Steps to repeat or inspect:** 1. Compare bell shape, colour, size and alignment on Home, Shift Manager and Sleep History. 2. Record differences. 3. Do not treat icon colour alone as proof of unread state.

**Route and test limits:** Sleep History black/grey styling versus the blue/orange overview is recorded. Keep genuine read state separate from style.

Notifications. P2. Approved change.

**Assigned developer:** Flutter developer only.

**What happened:** Sleep History used a different notification icon style from the agreed blue bell used elsewhere.

**Flutter developer tasks:** Use the existing shared blue bell with the same shape, size and alignment. Keep unread styling consistent. An orange unread dot is a suggestion.

**Laravel developer tasks or checks:** No Laravel change is currently required for this issue. No server styling change is needed. Return the correct unread state if the shared icon needs it.

**How to check the fix:** Check Home, Shift Manager and the tested health screens. The bell must look consistent and show the correct read/unread state.

**Screenshots:** [E488](evidence/E488-sleep-filters-baseline-black-bell-consistency.jpg), [E487](evidence/E487-sleep-search-clear-restores-records.jpg), [E481](evidence/E481-sleep25nov8h85-score-confirmed.jpg)

**Test record:** RUN-494. [Issue and pictures](BLG-Issues-and-Fixes.html#NOTIF-02).

## SHARED-01 Separate no records no matches and loading errors

**Screen:** Search no-match screens in Shift Pattern Fluid and Sleep History

**How to get there:** Open the relevant history/list → search field → enter a query with no matches

**Before you start:** Known saved records must exist. Use only search and clear; do not create/delete records.

**Steps to repeat or inspect:** 1. Verify records are visible. 2. Enter a no-match query. 3. Read the empty message. 4. Open the keyboard on the pattern no-match screen and check layout. 5. Clear search and confirm records return.

**Route and test limits:** Cross-screen issue. Relevant modules and source runs are listed. Supported search fields/formats vary; confirm them before treating a no-match as a search failure.

Shared UI. P2. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Search screens sometimes said there was no data when only the search had no matches. The pattern no-match screen overflowed with the keyboard open.

**Flutter developer tasks:** Say No records match your search for an empty search result. Keep the query and a Clear action. Make loading and request errors look different. Keep content reachable with the keyboard or large text.

**Laravel developer tasks or checks:** Return an empty successful result differently from a failed request. Agree which fields and date formats search supports.

**How to check the fix:** Start with known records and search for no match. Show the no-match message. Clear must restore the records. A network error must show an error, not no records.

**Screenshots:** [E151](evidence/E151-search-no-matches-misleading-empty-state.jpg), [E193](evidence/E193-history-no-match-misaligned-empty-state.jpg), [E189](evidence/E189-schedule-history-initial-list.jpg), [E192](evidence/E192-history-rest-search-narrows-results.jpg), [E218](evidence/E218-cycle-no-match-misleading-create-state.jpg), [E216](evidence/E216-shift-cycle-list-coverage-return.jpg), [E217](evidence/E217-cycle-name-search-qa.jpg), [E276](evidence/E276-pattern-wa-no-match-keyboard-overflow.jpg), [E277](evidence/E277-pattern-qa-mixed-case-match.jpg), [E486](evidence/E486-sleep-search-iso-date-no-data-copy.jpg), [E469](evidence/E469-sleep-history25nov8h-rested.jpg)

**Test record:** RUN-141,184,211,272,492. [Issue and pictures](BLG-Issues-and-Fixes.html#SHARED-01).

## SHARED-02 Ask before discarding unsaved changes

**Screen:** Changed cycle Fluid and Sleep forms on exit

**How to get there:** Open a saved test record/cycle → Edit or Update → change a meaningful field → Cancel or Back

**Before you start:** A safe saved record. Note original values. Do not tap Save.

**Steps to repeat or inspect:** 1. Change the note or another meaningful field. 2. Tap Cancel or screen Back. 3. Check for Keep editing / Discard changes. 4. In the fixed build, check both choices. 5. Reopen and verify saved data. Test Android Back separately.

**Route and test limits:** Missing prompts on the listed tested exits are recorded. Android Back and every sheet-close route were not all verified; these are follow-up checks.

Shared UI. P2. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Cancel or Back left changed cycle, Fluid and Sleep forms without asking. Sleep Update discarded the draft correctly, but gave no warning.

**Flutter developer tasks:** Compare the form with its original values. If meaningful changes exist, offer Keep editing and Discard changes. Leave unchanged forms without a prompt.

**Laravel developer tasks or checks:** Leaving the screen must not save the draft. No server change is confirmed unless draft saving is added.

**How to check the fix:** Check screen Back, Android Back, Cancel and closing the sheet. Keep editing must keep the changes. Discard must restore the saved values. Leaving must not accidentally save.

**Screenshots:** [E422](evidence/E422-tea-volume-only-error-back-no-discard.jpg), [E421](evidence/E421-tea-name-only-update-type-error.jpg), [E456](evidence/E456-alcohol-decimal55-retained-no-banner.jpg), [E457](evidence/E457-coffee-hides-alcohol-percentage.jpg), [E462](evidence/E462-sleep-create-default-date-times-quality.jpg)

**Test record:** RUN-225–226,419,458,516,524–525. [Issue and pictures](BLG-Issues-and-Fixes.html#SHARED-02).

## SHARED-03 Use clear times and next-day labels

**Screen:** Shift/cycle time fields cards and details

**How to get there:** Shift Manager → Shift Schedule → overnight entry → details/Edit; also Shift Cycle → select cycle

**Before you start:** A known overnight 23:00–07:00 test entry, plus Rest Day/full-day entries if supported.

**Steps to repeat or inspect:** 1. Compare displayed times on list, details, review and editor. 2. Check whether the end is labelled next day. 3. Compare duration text and break dates. 4. Do not change saved data for this display check.

**Route and test limits:** Time-format differences are recorded across modules. Full timezone/daylight-saving and gross/net rules still need agreement.

Shared UI. P2. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Time and duration formats varied. Overnight shifts and breaks sometimes showed times without saying they were on the next day.

**Flutter developer tasks:** Use 24-hour HH:mm on fields, cards, review and details. Show the next-day date where needed. Use clear Rest Day and full-day labels.

**Laravel developer tasks or checks:** Agree the full date and time format, timezone and daylight-saving handling. Do not work out the date from clock text alone.

**How to check the fix:** An overnight 23:00–07:00 entry must show the right duration and next-day date. Check midnight and year changes too.

**Decision needed:** Agree timezone, daylight-saving changes, which date owns an overnight record and whether duration includes breaks.

**Screenshots:** [E140](evidence/E140-night-shift-details-after-reopen.jpg), [E245](evidence/E245-cycle-add-entry-blank-sheet.jpg)

**Test record:** RUN-126,128,238. [Issue and pictures](BLG-Issues-and-Fixes.html#SHARED-03).

## FLUID-01 Keep cancelled Fluid changes out of saved details

**Screen:** Fluid Record Details immediately after Cancel

**How to get there:** Home drawer → Fluid Intake → history → select test record → Edit → amount → Cancel

**Before you start:** A saved Water record of 250 ml. Use a safe copy. Keep the original date and time.

**Steps to repeat or inspect:** 1. Change 250 to 300 ml. 2. Tap Cancel without Save. 3. Read immediate details. 4. Return to history and reopen the same record. 5. Compare amounts.

**Route and test limits:** Details/update/Cancel path is recorded. Exact history shortcut wording should be checked in the current build. Server mutation was not proved.

Fluid intake. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** After changing 250 ml to 300 ml and tapping Cancel, details briefly showed 300 ml. History and reopened details still showed the saved 250 ml.

**Flutter developer tasks:** Keep the edit draft separate from the saved record. Cancel must not change the cached value shown in details.

**Laravel developer tasks or checks:** Check that Cancel sends no update request. A server change was not proved in this test.

**How to check the fix:** Change the volume and cancel. Details immediately after Cancel, History and reopened details must all show the original volume. A real saved update to 300 ml must still work.

**Screenshots:** [E330](evidence/E330-fluid-details300-after-guided-cancel.jpg), [E331](evidence/E331-fluid-history250-after-details300.jpg), [E332](evidence/E332-fluid-reopened-details250-cancel-confirmed.jpg)

**Test record:** RUN-328–330. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-01).

## FLUID-02 Require an Alcohol percentage entered by the user

**Screen:** Create Fluid record Alcohol percentage field

**How to get there:** Home drawer → Fluid Intake → + → choose Alcohol → percentage field

**Before you start:** Disposable test record. Leave the percentage hint untouched. Keep other required fields valid.

**Steps to repeat or inspect:** 1. Select Alcohol. 2. Leave percentage empty/untouched. 3. In an isolated account, submit once. 4. Compare create response, details and reopened percentage. 5. Do not assume hint text is entered data.

**Route and test limits:** Alcohol creation and 0-versus-4.5 mismatch are recorded. Exact create-screen title may differ.

Fluid intake. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Leaving the percentage hint untouched still allowed an Alcohol record to save. The create response said 0%, while details showed 4.5%.

**Flutter developer tasks:** Require a percentage value. Do not treat the hint as entered data. Show the confirmed saved value on success and details instead of adding a display default.

**Laravel developer tasks or checks:** Require a numeric percentage for Alcohol. Return the same saved value on create and read. Find why 0% and 4.5% differed.

**How to check the fix:** Blank or untouched percentage must not save Alcohol. An allowed entered value must stay the same after save, reload and reopen. Other fluid types must not require it.

**Screenshots:** [E448](evidence/E448-alcohol100-percentage-hint-before-validation.jpg), [E449](evidence/E449-alcohol-untouched-percentage-create-success.jpg), [E450](evidence/E450-alcohol-untouched-percentage-reopened45.jpg)

**Test record:** RUN-446–450. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-02).

## FLUID-03 Reject Alcohol percentages above 100

**Screen:** Create Fluid record Alcohol percentage validation

**How to get there:** Home drawer → Fluid Intake → + → Alcohol → percentage

**Before you start:** Disposable test account. Use 101% once only. Keep other required values valid.

**Steps to repeat or inspect:** 1. Enter 101%. 2. Submit once in the safe account. 3. Inspect response and reload details if saved. 4. Check negative requests directly on the server after agreeing bounds. 5. Treat 5.5 as input-only until its save is tested.

**Route and test limits:** 101% saved/retrieved is recorded. Negative input was blocked by the tested keyboard; decimal save was not verified.

Fluid intake. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** A 101% record saved and remained in reloaded details. The tested keyboard blocked a minus sign. A 5.5 value stayed in the form, but was not proved saved.

**Flutter developer tasks:** Check the percentage range and show an error beside the field. Keep decimal input available.

**Laravel developer tasks or checks:** Reject values above 100. Test negative requests directly too. The keyboard blocking a sign does not prove the server rejects negative values.

**How to check the fix:** Values above 100 and negative values must not save. Test the agreed minimum and whether 5.5 saves correctly.

**Decision needed:** Agree whether 0% is allowed. The user must still enter the percentage explicitly.

**Screenshots:** [E452](evidence/E452-alcohol-percentage101-before-submit.jpg), [E450](evidence/E450-alcohol-untouched-percentage-reopened45.jpg), [E453](evidence/E453-alcohol101-submission-success100ml.jpg), [E454](evidence/E454-alcohol101-reopened-details.jpg), [E455](evidence/E455-home800ml80percent-stale-banner.jpg), [E456](evidence/E456-alcohol-decimal55-retained-no-banner.jpg)

**Test record:** RUN-451–456. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-03).

## FLUID-04 Clear old Fluid validation errors and fix Dismiss

**Screen:** Fluid amount and goal-name validation errors

**How to get there:** Fluid Intake → + → amount field; also Fluid goals → add goal → Goal Name

**Before you start:** An unsaved form. For amount use 0 then 250. For name trigger the required error then enter a valid name. Avoid a valid submit that creates an extra record.

**Steps to repeat or inspect:** 1. Trigger the invalid-field error. 2. Correct the value. 3. Move focus without submitting. 4. Check whether the old error clears. 5. Tap Dismiss on any error banner and check its response.

**Route and test limits:** Amount and goal-name checks are recorded. Exact goal-menu label/entry shortcut is not confirmed here.

Fluid intake. P2. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** After correcting an amount or name, the old error remained before Save. Dismiss did not always remove the error banner.

**Flutter developer tasks:** Check the field again when it changes or loses focus. Remove errors that no longer apply. Make Dismiss work and keep each error tied to the current request.

**Laravel developer tasks or checks:** Return field errors separately from connection or server errors. Check for duplicate or late responses if they bring back old errors.

**How to check the fix:** Enter an invalid value, then correct it. The old error must clear at the agreed point. A successful save must show no old error. Dismiss must remove the banner.

**Screenshots:** [E325](evidence/E325-fluid-positive-amount-stale-error.jpg), [E436](evidence/E436-goal-valid-name-stale-required-error.jpg), [E437](evidence/E437-goal-zero-volume-rejected.jpg), [E438](evidence/E438-negative-goal-test-success-with-validation-error.jpg), [E439](evidence/E439-validation-goal1ml-dismiss-not-working.jpg)

**Test record:** RUN-323,433–436. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-04).

## FLUID-05 Fix Tea goal updates and handle server errors safely

**Screen:** Update Fluid intake goal

**How to get there:** Fluid Intake → goal list → select the Tea Daily goal → update form

**Before you start:** Safe Tea goal with saved target 200 ml. Keep other values unchanged and inspect safe request logs.

**Steps to repeat or inspect:** 1. Make a name-only change and submit once. 2. Record HTTP status/content type and app error. 3. Reload the original goal. 4. In a separate controlled attempt, change target only. 5. Do not keep retrying after a 404.

**Route and test limits:** Update form, Tea baseline and errors are recorded. Exact goal-list menu label is not confirmed in this export.

Fluid goals. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Tea goal updates returned HTTP 404 with an HTML page, then a String/int index error. Name-only and volume-only updates failed. Reload still showed the original 200 ml.

**Flutter developer tasks:** Use the verified update URL, method and selected goal ID. Check the response status and content type before reading it as JSON. Show a clear error and keep the draft.

**Laravel developer tasks or checks:** Check the deployed update route, method, login checks and goal ID. Return JSON error details. The parsing error may follow the 404. Find the cause from a request trace.

**How to check the fix:** Save a name-only change and a target-only change. Reload must show each correct result once. A test 404 HTML response must show a readable error without a crash or false success.

**Screenshots:** [E414](evidence/E414-tea-goal-editor-prefill.jpg), [E406](evidence/E406-tea200-daily-goal-details.jpg), [E415](evidence/E415-tea400-draft-name-still200.jpg), [E416](evidence/E416-tea-goal-update-type-error.jpg), [E417](evidence/E417-tea-goal-original-values-after-error.jpg), [E419](evidence/E419-tea-details400-original-name-action-unconfirmed.jpg), [E420](evidence/E420-corrected-tea200-baseline.jpg), [E421](evidence/E421-tea-name-only-update-type-error.jpg), [E422](evidence/E422-tea-volume-only-error-back-no-discard.jpg), [E423](evidence/E423-tea-original200-after-isolated-update-errors.jpg)

**Test record:** RUN-411–420. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-05).

## FLUID-06 Keep a goal switch change after reopening

**Screen:** Fluid goal active switch and reopened goal list

**How to get there:** Fluid Intake → goal list → target goal switch → leave and reopen

**Before you start:** Historical failure used Alcohol Weekly. Use a disposable eligible Daily goal for the fix check after the legacy-goal rule is agreed.

**Steps to repeat or inspect:** 1. Record the current switch state. 2. Toggle once. 3. Inspect save result. 4. Leave, reload and reopen. 5. Compare saved state with the switch.

**Route and test limits:** Weekly OFF failure is user-confirmed. Daily-only goals were approved later. Do not delete or migrate old goals during reproduction.

Fluid goals. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The tester confirmed that turning an Alcohol Weekly goal OFF did not stay saved after reopen. Daily-only goals were approved later.

**Flutter developer tasks:** Show the switch state confirmed by the server. On failure, explain it and restore the previous state. Reload saved state instead of showing an old cached value.

**Laravel developer tasks or checks:** Check the switch update and read response. Agree how to handle old Weekly goals before changing their behaviour.

**How to check the fix:** Turn an eligible Daily goal on or off, reload and reopen. The saved state must remain. A failed update must show an error. Do not delete old Weekly goals just to test this.

**Needed first:** FLUID-08 needs a rule for old Weekly and Monthly goals.

**Screenshots:** [E390](evidence/E390-goal-switches-before-alcohol-isolation.jpg), [E376](evidence/E376-fluid-three-goals-list-baseline.jpg), [E377](evidence/E377-alcohol544-weekly-goal-details.jpg), [E375](evidence/E375-alcohol200-daily-goal-revisited.jpg), [E391](evidence/E391-alcohol-weekly544-switch-off.jpg), [E392](evidence/E392-alcohol-zero-after-weekly-goal-off.jpg), [E393](evidence/E393-weekly544-on-again-after-reopen.jpg)

**Test record:** RUN-388–392. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-06).

## FLUID-07 Use the newest active Daily goal instead of adding targets

**Screen:** Tea Daily goals list and effective dashboard target

**How to get there:** Fluid Intake → goals → Tea Daily goals; then Tea dashboard/target

**Before you start:** Safe test account with Tea Daily goals 200 ml and newer 1 ml. A controlled Tea intake of 100 ml gives the historical comparison.

**Steps to repeat or inspect:** 1. Inspect which goals are ON. 2. Read API and dashboard effective target. 3. Check whether targets are added to 201. 4. Reload and compare. Use only disposable goals when creating the two-goal setup.

**Route and test limits:** Two active goals and summed 201 target are recorded. Exact goal-menu wording is not confirmed.

Fluid goals. P1. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Tea had active Daily targets of 200 ml and 1 ml. The API added them to 201 ml and calculated 100/201 as 49.75%. The agreed rule is to use the newest active Daily goal for each fluid.

**Flutter developer tasks:** Show the effective target and matching switch states. Keep per-fluid goals separate from the Home total.

**Laravel developer tasks or checks:** Use the newest active Daily goal for that fluid, based on the agreed creation order. Turn older Daily goals for the same fluid off in the same operation. Handle simultaneous saves safely.

**How to check the fix:** Create two safe Daily goals for one fluid. Only the newest target must apply. Never add the targets. Other fluids must stay unchanged. The API and reopened screens must agree.

**Screenshots:** [E441](evidence/E441-minus-disappeared-tea49-75-percent.jpg), [E443](evidence/E443-both-tea-goals-on-auto-deactivation-fails.jpg)

**Test record:** RUN-438–441. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-07).

## FLUID-08 Allow only Daily goals for new Fluid goals

**Screen:** New Fluid goal period selector

**How to get there:** Fluid Intake → add intake goal → period selector

**Before you start:** Unsaved new goal form. Keep existing Weekly/Monthly records unchanged.

**Steps to repeat or inspect:** 1. Open the period choices. 2. Compare them with the approved Daily-only requirement. 3. In the fixed build, check new goals accept Daily only. 4. Check Week and Month chart tabs still exist.

**Route and test limits:** This is an approved change. Existing legacy-goal handling is undecided. Exact goal-entry shortcut should be checked in the build.

Fluid goals. P2. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Daily-only goals are approved. Week and Month are still needed for charts. The earlier proposal for Weekly repeating goals no longer applies.

**Flutter developer tasks:** Remove Weekly and Monthly from new-goal choices. Use Daily wording. Keep Week and Month chart tabs.

**Laravel developer tasks or checks:** Accept only supported periods for new goals. Agree how to keep, convert or archive old Weekly and Monthly goals without silently losing them.

**How to check the fix:** New goals must be Daily only. Week and Month reports must still work. Old goals must follow the agreed handling rule.

**Decision needed:** Decide whether to keep, convert or archive old Weekly and Monthly goals before changing them.

**Screenshots:** [E458](evidence/E458-weekly-alcohol544-goal-details.jpg)

**Test record:** RUN-459–461. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-08).

## FLUID-09 Include saved Alcohol in Alcohol totals

**Screen:** Alcohol dashboard total and selected-fluid trends

**How to get there:** Fluid Intake → select Alcohol in the existing fluid selector → summary/chart cards → history/details for the saved record

**Before you start:** A known saved 100 ml Wine/Alcohol test record on the selected date. Keep date and category IDs in the safe trace.

**Steps to repeat or inspect:** 1. Verify the record in details/history. 2. Select its date and Alcohol. 3. Read the dashboard total and API consumed value. 4. Compare with the saved record. 5. Check category mapping without creating more duplicates.

**Route and test limits:** Saved record and zero Alcohol total are recorded. Exact mapping cause is unconfirmed.

Fluid dashboard. P1. Investigation.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** A saved 100 ml Wine/Alcohol record existed, but the Alcohol total on the dashboard and server stayed at zero. Matching names suggest a category-link problem, but do not prove the cause.

**Flutter developer tasks:** Use the saved type and category IDs. Show confirmed totals and keep the selected category when refreshing.

**Laravel developer tasks or checks:** Follow the saved drink type to its fluid category. Check category IDs, dates and total queries. Find why the saved record is excluded.

**How to check the fix:** One controlled Alcohol record must count once in the Alcohol Daily total and Alcohol charts. Other categories and the all-fluid Home total must stay correct.

**Screenshots:** [E374](evidence/E374-sleep-opening-observation-only.jpg), [E375](evidence/E375-alcohol200-daily-goal-revisited.jpg), [E376](evidence/E376-fluid-three-goals-list-baseline.jpg), [E377](evidence/E377-alcohol544-weekly-goal-details.jpg), [E378](evidence/E378-alcohol-progress-zero-baseline.jpg), [E379](evidence/E379-alcohol-add-form-percentage-cancel-clipped.jpg), [E380](evidence/E380-alcohol-controlled-values-before-submit.jpg), [E381](evidence/E381-alcohol100-create-success.jpg), [E382](evidence/E382-alcohol100-saved-details.jpg), [E383](evidence/E383-alcohol100-history-units.jpg), [E384](evidence/E384-alcohol-progress-zero-despite-today100.jpg), [E385](evidence/E385-refresh-resets-alcohol-selection-to-water.jpg), [E386](evidence/E386-alcohol-zero-after-refresh-reselection.jpg), [E387](evidence/E387-week-graph-after-alcohol100.jpg), [E388](evidence/E388-water-context-graph-category-requirement.jpg), [E389](evidence/E389-month-graph-no-visible-series.jpg), [E390](evidence/E390-goal-switches-before-alcohol-isolation.jpg), [E391](evidence/E391-alcohol-weekly544-switch-off.jpg), [E392](evidence/E392-alcohol-zero-after-weekly-goal-off.jpg), [E428](evidence/E428-home-hydration600-percent60.jpg), [E429](evidence/E429-alcohol-zero-after-confirmed-restart.jpg)

**Test record:** RUN-373–390,422–425. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-09).

## FLUID-10 Use a 2500 ml Daily target for the Home total

**Screen:** Home all-fluid Daily total and progress

**How to get there:** Home → Fluid summary card; compare Fluid Intake records for the same date

**Before you start:** Known same-date total 800 ml across allowed fluid types. The agreed Home target is 2500 ml/day.

**Steps to repeat or inspect:** 1. Confirm all-fluid consumed total for the day. 2. Read Home progress and target. 3. Compare 800/2500 = 32% with the shown 80%. 4. Include Alcohol once. Do not create data solely to match an old total.

**Route and test limits:** Home 800 ml/80% and the 2500 ml requirement are recorded. Earlier 600 ml belonged to different test data.

Fluid dashboard. P1. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The agreed Home total includes Water, Tea, Coffee and Alcohol, with a 2500 ml Daily target. The observed 800 ml at 80% still uses a 1000 ml target.

**Flutter developer tasks:** Show the total of all fluid types, a 2500 ml target and the right percentage. Keep per-fluid targets separate.

**Laravel developer tasks or checks:** Return the same all-fluid Daily total and 2500 ml target. Count Alcohol once.

**How to check the fix:** 800 ml must show 32%. The earlier 600 ml total remains valid for its earlier test data. Do not leave out Alcohol or add category-goal targets to calculate the Home target.

**Screenshots:** [E428](evidence/E428-home-hydration600-percent60.jpg), [E455](evidence/E455-home800ml80percent-stale-banner.jpg)

**Test record:** RUN-426–429,454. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-10).

## FLUID-11 Show only the selected fluid in Week and Month charts

**Screen:** Fluid dashboard chart card selected category and period

**How to get there:** Home drawer → Fluid Intake → select Coffee or Tea → swipe to existing chart card → Week/Month

**Before you start:** Known per-category records. Recorded Coffee 100 ml and Tea 100 ml were being compared with combined totals.

**Steps to repeat or inspect:** 1. Select Coffee and a period. 2. Read chart points and request category. 3. Switch to Tea. 4. Compare with each category's own records. 5. Check selector stays in sync across both carousel cards.

**Route and test limits:** Existing selector/carousel and combined Week data are recorded. Use the current layout; do not apply the withdrawn redesign.

Fluid trends. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Coffee and Tea charts showed combined totals. A Week API response returned the combined 600 ml without a category filter. Charts must show the selected fluid.

**Flutter developer tasks:** Keep the Water/Tea/Coffee/Alcohol choice in sync on both existing cards. Send it with each request and include it in cached results. Keep the current screen layout.

**Laravel developer tasks or checks:** Filter totals by the requested fluid category. Return the period, units and date range. Do not return all-fluid totals for a single-fluid request.

**How to check the fix:** With Coffee 100 ml and Tea 100 ml in the test data, each chart must show its own 100 ml, not the combined 600 ml. Changing fluid or period must update both cards consistently.

**Needed first:** Use the existing-layout-v2 design. The RUN-462 dashboard redesign is no longer the plan.

**Screenshots:** [E387](evidence/E387-week-graph-after-alcohol100.jpg), [E388](evidence/E388-water-context-graph-category-requirement.jpg), [E389](evidence/E389-month-graph-no-visible-series.jpg), [E402](evidence/E402-coffee-context-week-graph500.jpg), [E401](evidence/E401-coffee100-progress50-daily200.jpg), [E413](evidence/E413-tea-context-week-graph600.jpg), [E412](evidence/E412-tea100-progress50-daily200.jpg), [E424](evidence/E424-water300-progress30-restart-sequence.jpg), [E426](evidence/E426-tea100-progress50-restart-sequence.jpg)

**Test record:** RUN-384–387,401,410,421,463–464. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-11).

## FLUID-12 Make the existing Fluid chart easier to read

**Screen:** Existing Fluid chart exact values and Month line

**How to get there:** Home drawer → Fluid Intake → swipe to chart card → Week or Month

**Before you start:** A selected fluid/date period with known records. Keep the current carousel layout.

**Steps to repeat or inspect:** 1. Choose Week. 2. Tap a data point and check for an exact value. 3. Choose Month. 4. Check line visibility, units, dates and scale. 5. Compare with the selected fluid's records.

**Route and test limits:** No Week exact value and unclear Month series are recorded. Week/Month tab design is approved work, not a claim that the current tabs already exist.

Fluid trends. P2. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Tapping a Week point showed no exact value. The Month line was hard to see. The existing progress ring and card carousel must stay.

**Flutter developer tasks:** Improve the current chart card. Add clear Week/Month tabs, a shared fluid selector, units, dates, a scale that fits the data and exact values on selection. Show loading, no-data and error states.

**Laravel developer tasks or checks:** Return dated values with fluid category and period details. Agree how totals are calculated and whether a missing day means zero or no data.

**How to check the fix:** The selected fluid's values must be readable and show exact amounts on selection. Keep both cards' fluid choice in sync. Keep current navigation, add button and layout.

**Needed first:** FLUID-11 and outputs/designs/BLG-Fluid-Trends-Existing-Layout-Handoff-v2.md

**Screenshots:** [E387](evidence/E387-week-graph-after-alcohol100.jpg), [E388](evidence/E388-water-context-graph-category-requirement.jpg), [E389](evidence/E389-month-graph-no-visible-series.jpg), [E413](evidence/E413-tea-context-week-graph600.jpg)

**Test record:** RUN-385–387,461–464. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-12).

## FLUID-13 Filter Fluid history to the selected day only

**Screen:** Fluid history date filter

**How to get there:** Home drawer → Fluid Intake → history → filter → date section

**Before you start:** Records on the chosen date and another date, including Today where available. Clear other filters first.

**Steps to repeat or inspect:** 1. Select one date. 2. Apply once. 3. Check every result date. 4. Note whether Today is incorrectly included. 5. Reset and Apply to recover the list.

**Route and test limits:** Selected-day mismatch is recorded. Exact date-section label and history entry shortcut should be checked in the build.

Fluid history. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** A selected-day filter also returned Today. The agreed rule is to return the selected day only.

**Flutter developer tasks:** Send and restore the chosen date. Before selection, show Select a date. Keep the filter count correct.

**Laravel developer tasks or checks:** Query only the selected local day in the agreed timezone. Do not treat it as all dates since that day.

**How to check the fix:** Choose a day with known records. Only that day must appear. Records from adjacent days must be excluded. Reset and Apply must restore the full allowed history.

**Screenshots:** [E370](evidence/E370-fluid-date-picker-single-date-label-request.jpg), [E371](evidence/E371-fluid-date-filter-november-results.jpg), [E372](evidence/E372-fluid-exact-date-confirmed-nov2.jpg), [E373](evidence/E373-fluid-date-reset-restores-history.jpg)

**Test record:** RUN-369–372. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-13).

## FLUID-14 Do not silently change a negative goal to positive

**Screen:** New Fluid goal target input

**How to get there:** Fluid Intake → add intake goal → Target Volume

**Before you start:** Disposable test account. Use the original Tea setup if available. Do not submit an important goal.

**Steps to repeat or inspect:** 1. Try entering or pasting −1. 2. Check the displayed value before submit. 3. In the isolated test, inspect the outgoing target. 4. Check whether +1 is saved instead. 5. Test a direct negative server request separately.

**Route and test limits:** Recorded request sent +1. It does not prove a negative request was accepted. Exact goal-menu label is not confirmed.

Fluid goals. P2. Investigation.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Entering −1 became positive 1 and a goal was created. The POST request contained +1. This test did not send a negative value to the server.

**Flutter developer tasks:** Reject or explain negative input. Do not silently change it to a positive number. Keep the form values and the minimum-value check.

**Laravel developer tasks or checks:** Test positive-value validation directly on the server. The +1 request is not proof that negative requests are accepted.

**How to check the fix:** Typing or pasting a negative target must not create a +1 goal. A direct negative request must be rejected. Zero must still fail and a valid positive value must save.

**Screenshots:** [E438](evidence/E438-negative-goal-test-success-with-validation-error.jpg), [E439](evidence/E439-validation-goal1ml-dismiss-not-working.jpg)

**Test record:** RUN-435–437. [Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-14).

## SLEEP-01 Update the Sleep score when the goal changes

**Screen:** Sleep overview score after changing goal

**How to get there:** Sleep Tracker overview → menu → Sleep goal settings → update target → return to selected date

**Before you start:** Saved 8-hour record with quality Good and energy Rested. Compare goal 8h30 with 8h. Preserve note and record values.

**Steps to repeat or inspect:** 1. Select the record date. 2. With goal 8h30, read score 85. 3. Open the goal settings and change only target to 8h. 4. Save once. 5. Return, reload/reopen and read score. Expected 88.

**Route and test limits:** Goal editor/picker and overview are recorded. Exact menu label for entering goal settings should be checked in the build.

Sleep. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** An 8-hour record with Good quality and Rested energy correctly scored 85 with an 8-hour 30-minute goal. After changing the goal to 8 hours, target and debt changed, but the score stayed 85 instead of 88.

**Flutter developer tasks:** Refresh or recalculate the selected day's score when the active goal changes. Clear old cached score values. Keep the saved sleep record unchanged.

**Laravel developer tasks or checks:** If the server calculates the score, check which goal it uses and when it recalculates. Return matching goal, duration, score parts and final score. We have not confirmed which side owns the calculation.

**How to check the fix:** For the same 8-hour Good/Rested record, an 8-hour 30-minute goal must give rounded 85. An 8-hour goal must give rounded 88. Check again after leaving and reopening.

**Needed first:** Use the agreed formulas in Rules & coverage.

**Screenshots:** [E472](evidence/E472-sleep-overview-menu-setup-goals.jpg), [E474](evidence/E474-sleep-goal-reminder0230-actions.jpg), [E473](evidence/E473-sleep-existing-goal0830-top.jpg), [E475](evidence/E475-sleep-goal-duration-picker0830.jpg), [E476](evidence/E476-sleep-duration-picker-repeat0830.jpg), [E477](evidence/E477-sleep-goal-list-updated8h-active.jpg), [E478](evidence/E478-sleep-goal8h-debt0-score85-before-refresh.jpg), [E479](evidence/E479-sleep-heading18nov-values8h85-after-refresh-instruction.jpg), [E480](evidence/E480-sleep-heading-still18nov85.jpg), [E481](evidence/E481-sleep25nov8h85-score-confirmed.jpg)

**Test record:** RUN-477–485. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-01).

## SLEEP-02 Show Sleep duration progress separately from the score

**Screen:** Sleep overview weekday progress and debt

**How to get there:** Open Sleep Tracker overview → select the known record date

**Before you start:** Same 8-hour Good/Rested record and goals 8h30 then 8h. Use safe goal changes only.

**Steps to repeat or inspect:** 1. Read progress, debt and overall score as separate values. 2. At 8h30 goal compare progress 94.1176% and debt −30m. 3. At 8h goal compare 100% and 0 debt. 4. Check zero is not shown with a minus sign.

**Route and test limits:** Overview/progress/debt observations are recorded. Display precision and progress above 100% are still decisions.

Sleep. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Weekday progress showed 85, like the overall Sleep score, instead of duration against the goal. Zero sleep debt showed a minus sign.

**Flutter developer tasks:** Calculate Daily progress from slept hours divided by goal hours. Do not use the overall Sleep score. Show exact zero debt as 0, without a minus sign.

**Laravel developer tasks or checks:** Return or calculate progress and debt using the same active goal. Keep duration score, progress and overall score as separate values.

**How to check the fix:** 8 hours against 8 hours 30 minutes gives 94.1176% progress and −30 minutes debt. Against 8 hours it gives 100% and 0 debt. Overall Sleep scores remain 85 and 88.

**Decision needed:** Agree the displayed decimal places and whether progress may exceed 100%.

**Screenshots:** [E478](evidence/E478-sleep-goal8h-debt0-score85-before-refresh.jpg), [E479](evidence/E479-sleep-heading18nov-values8h85-after-refresh-instruction.jpg), [E480](evidence/E480-sleep-heading-still18nov85.jpg), [E481](evidence/E481-sleep25nov8h85-score-confirmed.jpg)

**Test record:** RUN-477,482–485. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-02).

## SLEEP-03 Fix the labels for one and four stars

**Screen:** Create Sleep Record star selector

**How to get there:** Sleep Tracker overview → + → Create Sleep Record → Sleep Quality

**Before you start:** Unsaved form. Leave times/energy unchanged. No save is needed to repeat the label mismatch.

**Steps to repeat or inspect:** 1. Tap 1 star and read the label. 2. Tap 2, 3, 4 and 5 in turn. 3. Compare filled count and label each time. 4. Do not save equal-time defaults. Save/reopen checks belong to the later safe retest.

**Route and test limits:** One/four-star mismatch and five-star Excellent are recorded. Five-star display is a pass.

Sleep. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** On Create Sleep Record, 1 star showed Poor instead of Very Poor. Four stars showed Average instead of Good. Two Poor, three Average and five Excellent worked.

**Flutter developer tasks:** Use one rating number from 1 to 5 for the filled stars, label and saved value. Labels must be Very Poor, Poor, Average, Good and Excellent in that order.

**Laravel developer tasks or checks:** Check that the saved rating is 1 to 5 and uses the agreed score mapping. We have not proved that stored ratings are wrong.

**How to check the fix:** Select each rating from 1 to 5. Use safe test records to save and reopen. Filled stars, label, saved number and score must agree. Keep five-star Excellent working.

**Screenshots:** [E504](evidence/E504-sleep-quality1star-poor.jpg), [E505](evidence/E505-sleep-quality2stars-poor.jpg), [E506](evidence/E506-sleep-quality3stars-average.jpg), [E507](evidence/E507-sleep-quality4stars-average.jpg), [E508](evidence/E508-sleep-quality4stars-average-repeat.jpg), [E509](evidence/E509-sleep4stars-average-energy-test-not-visible.jpg), [E510](evidence/E510-sleep5excellent-energy-rested-aligned.jpg), [E511](evidence/E511-sleep-five-stars-excellent-confirmed.jpg)

**Test record:** RUN-517–520. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-03).

## SLEEP-04 Keep Sleep filter choices and make Reset All clear them

**Screen:** Sleep History filter sheet and result list

**How to get there:** Sleep Tracker → Sleep History → filter icon → Sleep Log Date or Sleep Quality

**Before you start:** Known records inside and outside Last 7days, and a Good record. Clear the search field first.

**Steps to repeat or inspect:** 1. Choose Last 7days and Apply once. 2. Reopen and inspect selection/count. 3. Choose Good and Apply; reopen again. 4. Use Reset All then Apply and check results. 5. Note the red header X workaround separately.

**Route and test limits:** Sleep History and filter sections are recorded. Exact shortcut from overview to History should be checked in the current build.

Sleep filters. P1. Defect.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Last 7days cleared on Apply. Good filtered the results, but reopened controls were blank with Filters 0. Reset All did not remove the active filter. The red header X did.

**Flutter developer tasks:** Keep separate unsaved and applied filter values. Reopen with the applied choices and correct count. Apply with cleared choices must remove old filters. Remove the extra header X only after this works.

**Laravel developer tasks or checks:** Check that a cleared filter removes the previous query conditions and cached results.

**How to check the fix:** Apply Good and Last 7days, then reopen. Choices, count and results must agree. Reset All followed by Apply must clear choices, results filtering and count. Keep search-clear X separate.

**Screenshots:** [E489](evidence/E489-sleep-log-date-filter-options.jpg), [E490](evidence/E490-sleep-after-last7-instruction-older-records-remain.jpg), [E491](evidence/E491-sleep-quality-filter-five-options.jpg), [E492](evidence/E492-sleep-good-filter-results-red-clear-x.jpg), [E493](evidence/E493-sleep-good-filter-reopen-lost-selection-count0.jpg), [E472](evidence/E472-sleep-overview-menu-setup-goals.jpg)

**Test record:** RUN-495–502. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-04).

## SLEEP-05 Explain and check Sleep chart values

**Screen:** Sleep Pattern carousel chart

**How to get there:** Sleep Tracker overview → swipe left to Sleep Pattern → period selector → Daily/Weekly/Monthly

**Before you start:** Known 8-hour sleep record on the selected date. No new entries are needed.

**Steps to repeat or inspect:** 1. Open Daily and compare the plotted point with 8h. 2. Check units and tap for exact value. 3. Open Weekly and preserve the working 8h exact value. 4. Open Monthly and compare period/scale with source records.

**Route and test limits:** Carousel, period selector and observations are recorded. Monthly measure and aggregation are not yet agreed.

Sleep charts. P2. Investigation.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The Daily point appeared at 12 for an 8-hour record, with unclear units. Month-of-year peaks reached the top value 12, but the chart measure was unclear. Weekly exact-value display correctly showed 8 hours.

**Flutter developer tasks:** Label units, period and what is being measured. Use a scale that fits the data and exact values on selection. Do not describe a display problem as proved incorrect saved data.

**Laravel developer tasks or checks:** Agree how Daily, Weekly and Monthly points are calculated. Define date ranges and missing days. Compare returned points with saved sleep records.

**How to check the fix:** The 8-hour test record must produce the right point for the agreed measure. Monthly values must match the records and remain visible. Keep Weekly exact-value display working.

**Decision needed:** Agree the Monthly measure, date/year range and calculation before changing the maths.

**Screenshots:** [E482](evidence/E482-sleep-daily-chart-today-line12-vs8h.jpg), [E483](evidence/E483-sleep-graph-period-menu.jpg), [E484](evidence/E484-sleep-weekly-wednesday8h-exact-value.jpg), [E485](evidence/E485-sleep-monthly-month-axis-ceiling12.jpg)

**Test record:** RUN-486–491. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-05).

## SLEEP-06 Make Sleep quality and mood info buttons work

**Screen:** Sleep Quality and Wake-up Mood info buttons

**How to get there:** Sleep Tracker → open record details → Update/Edit; also inspect Sleep Quality info in details/create

**Before you start:** Existing safe sleep record. No edits or save are needed.

**Steps to repeat or inspect:** 1. Tap Sleep Quality info. 2. Check whether an explanation opens. 3. On Update, tap Wake-up Mood info. 4. Record the response and leave without saving.

**Route and test limits:** Info failures are user-confirmed. Button names may differ between details and update; no further failed tapping is needed before fixing.

Sleep UI. P2. Defect.

**Assigned developer:** Flutter developer only.

**What happened:** The Sleep Quality info button did nothing. The tester also confirmed that both Update Sleep Quality and Wake-up Mood info buttons did nothing.

**Flutter developer tasks:** Open a readable explanation when tapped. Agreed quality text: Your rating of how well you slept, from 1 star (very poor) to 5 stars (excellent). Suggested mood text: How you felt when you woke up, from exhausted to refreshed.

**Laravel developer tasks or checks:** No Laravel change is currently required for this issue. No server change is confirmed. Load text from the server only if the app already uses that approach.

**How to check the fix:** Each info button must open the right explanation. The user must be able to close it and read it with large text. This failure is already reported and does not need another test before work starts.

**Decision needed:** Approve the exact mood explanation.

**Screenshots:** The user reported this result. No screenshot is attached.

**Test record:** RUN-467,529. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-06).

## SLEEP-07 Match the note font and fix Sleep wording

**Screen:** Sleep record details note Create hint and Update Goal text

**How to get there:** Sleep Tracker → Sleep History → record details → reflection note; also overview → + and goal settings → Update Goal

**Before you start:** Saved note such as QA overnight test- updated. Read-only comparison of text sizes and labels.

**Steps to repeat or inspect:** 1. Compare the saved note font with comparable values. 2. Inspect Create note hint for activity wording. 3. Open Update Goal and read its heading/body. 4. Leave without saving.

**Route and test limits:** Note font, wrong activity hint and Create wording in Update Goal are recorded. Exact goal-settings entry label should be checked.

Sleep UI. P2. Approved change.

**Assigned developer:** Flutter developer only.

**What happened:** The reflection note text is smaller than other field values. The Create hint referred to after the activity. Update Goal said Create Sleep Goal.

**Flutter developer tasks:** Use the same text style as comparable field values for note size, font, weight, line spacing and text scaling. Keep multiline text and heading sizes. Correct the Sleep hint and Update Goal wording.

**Laravel developer tasks or checks:** No Laravel change is currently required for this issue. No server change is confirmed. Keep the note text exactly as entered and keep note-only saves working.

**How to check the fix:** Compare note text with other values at normal and large text sizes. Show the correct Create or Update wording. Saved notes and other record values must stay unchanged.

**Screenshots:** [E462](evidence/E462-sleep-create-default-date-times-quality.jpg), [E463](evidence/E463-sleep-create-default-energy-note-save.jpg), [E472](evidence/E472-sleep-overview-menu-setup-goals.jpg), [E474](evidence/E474-sleep-goal-reminder0230-actions.jpg), [E473](evidence/E473-sleep-existing-goal0830-top.jpg), [E513](evidence/E513-sleep-updated-note-typography.jpg)

**Test record:** RUN-468,478,522. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-07).

## SLEEP-08 Do not go back to a completed success screen

**Screen:** Back navigation after creating a Sleep record

**How to get there:** Sleep Tracker overview → + → Create Sleep Record → save → success → View Sleep History → Back

**Before you start:** Disposable valid sleep record. Do not resubmit from an old success screen.

**Steps to repeat or inspect:** 1. Create one safe valid record. 2. On success choose View Sleep History. 3. Tap Back once. 4. Note whether completed success appears again. 5. Check record count without another Save.

**Route and test limits:** Observed Back returned to success. The later source instruction names Sleep overview as the intended return. Android Back remains a separate check.

Sleep navigation. P2. Defect.

**Assigned developer:** Flutter developer only.

**What happened:** Back from Sleep History returned to the already completed Create Sleep Record success screen.

**Flutter developer tasks:** Remove or replace the completed creation screen in the navigation history. Back from History must go to the agreed parent screen.

**Laravel developer tasks or checks:** No Laravel change is currently required for this issue. No server change is confirmed. If the old success screen can be revisited, prevent it from submitting the same record again.

**How to check the fix:** Create a safe record, choose View list, then Back. It must reach the agreed parent without repeating success or creating another record.

**Decision needed:** Agree where Back should go after View list.

**Screenshots:** [E470](evidence/E470-sleep-history-back-returns-create-success.jpg)

**Test record:** RUN-475. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-08).

## SLEEP-09 Explain the Sleep date and agree input rules

**Screen:** Create Sleep Record date times quality and energy defaults

**How to get there:** Sleep Tracker overview → + → Create Sleep Record

**Before you start:** Fresh unsaved form. Original form defaulted equal times, one star and Exhausted.

**Steps to repeat or inspect:** 1. Inspect defaults before typing. 2. Check whether Date means sleep-start or wake-up day. 3. Enter an overnight draft and inspect next-day cues. 4. Do not submit equal-time or future values until product rules and safe tests are agreed.

**Route and test limits:** Defaults and date ambiguity are recorded. Invalid equal-time submission was not run. Date/future-entry policies are undecided.

Sleep rules. P2. Decision.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** The form started with equal sleep and wake times and selected quality and energy values. The date meaning was unclear for overnight sleep. Equal times were not submitted as an invalid test.

**Flutter developer tasks:** Explain whether the date is when sleep starts or when the user wakes. Show the next-day context. Consider asking the user to choose quality and energy instead of assuming low values.

**Laravel developer tasks or checks:** Agree date meaning, equal-time rules and future-entry rules first. Calculate duration from the full agreed dates and times.

**How to check the fix:** Test overnight, equal-time and future entries against the agreed rules. Do not report untested equal-time or future-date server failures as confirmed bugs.

**Decision needed:** Agree the record date, equal-time rule, future entries and whether ratings must be chosen explicitly.

**Screenshots:** [E462](evidence/E462-sleep-create-default-date-times-quality.jpg), [E463](evidence/E463-sleep-create-default-energy-note-save.jpg), [E464](evidence/E464-sleep-draft2300-0700-no-overnight-indicator.jpg), [E465](evidence/E465-sleep-overnight-create-success8h.jpg), [E466](evidence/E466-sleep8h-success-repeat-supplied.jpg), [E467](evidence/E467-sleep-reopened4good-rested-note.jpg), [E468](evidence/E468-sleep25nov-reopened8h2300-0700.jpg)

**Test record:** RUN-468–473. [Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-09).

## ALARM-01 Use the shared shift types for alarms

**Screen:** Create Smart Alarm Link to Shift dropdown

**How to get there:** Sleep Tracker overview → menu → Smart Alarm → + → Link to Shift dropdown

**Before you start:** Read-only new-alarm form. Existing alarms must stay unchanged.

**Steps to repeat or inspect:** 1. Open Link to Shift. 2. Read all listed options. 3. Compare with applicable Shift Manager types. 4. Close without saving.

**Route and test limits:** Smart Alarm route and Night/Day-only list are recorded. Eligible Rest/leave types need a decision.

Smart Alarms. P1. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Link to Shift offered only Night and Day. The requirement is to use the applicable shift types from Shift Manager.

**Flutter developer tasks:** Load the shared list using real IDs and names. Show loading, empty and error states. Keep the selected type when reopening.

**Laravel developer tasks or checks:** Return and check the allowed type IDs. Explain invalid or outdated types instead of silently changing the user's choice.

**How to check the fix:** Allowed shared types must appear, save and reopen correctly. Existing Night and Day alarms must still work. Do not invent a new hardcoded list.

**Decision needed:** Agree whether Rest Day and leave types can be linked to alarms.

**Screenshots:** [E496](evidence/E496-smart-alarm-shift-options-night-day-only.jpg)

**Test record:** RUN-505. [Issue and pictures](BLG-Issues-and-Fixes.html#ALARM-01).

## ALARM-02 Allow editing from active and inactive alarm rows

**Screen:** Inactive Smart Alarm row time and icon

**How to get there:** Sleep Tracker overview → menu → Smart Alarm → inactive alarm row

**Before you start:** Use a disposable OFF alarm. Historical example: 23:45 Night. Keep original active alarms unchanged.

**Steps to repeat or inspect:** 1. Tap the inactive time, icon and row away from the switch. 2. Check whether Edit opens. 3. Do not toggle or swipe-delete during this check. 4. After the fix, edit time/type and verify it stays OFF. Test active-row editing separately.

**Route and test limits:** Inactive-row taps did nothing by user report. Active-row editing is a retest requirement, not a proved original active-row failure.

Smart Alarms. P2. Approved change.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Tapping the inactive row, time or icon did nothing. Row editing with time, shared shift type, Save and Cancel is approved. Editing an OFF alarm must keep it OFF.

**Flutter developer tasks:** Open the selected alarm editor from the row. Keep switch taps and swipe-to-delete separate. Fill the saved values. Use the shared unsaved-change prompt on changed forms.

**Laravel developer tasks or checks:** Update only the selected alarm ID. Adjust only that alarm's scheduled delivery when needed. Keep its on/off state unless the user changes it.

**How to check the fix:** Open both active and inactive rows. Edit the correct alarm. An inactive alarm must stay OFF after changing time or type. Cancel must keep saved values. Other alarms must stay unchanged.

**Needed first:** ALARM-01 for shared types and SHARED-02 for unsaved changes.

**Screenshots:** [E502](evidence/E502-smart-alarm2345-swipe-delete-affordance.jpg)

**Test record:** RUN-512–514. [Issue and pictures](BLG-Issues-and-Fixes.html#ALARM-02).

## ALARM-03 Make alarm info buttons work

**Screen:** Create Smart Alarm info buttons

**How to get there:** Sleep Tracker overview → menu → Smart Alarm → + → info beside Alarm Time and Link to Shift

**Before you start:** Unsaved new-alarm form. Do not save an extra alarm.

**Steps to repeat or inspect:** 1. Tap each info button once. 2. Check for a short explanation. 3. Close the unchanged form without saving.

**Route and test limits:** Both failures are user-confirmed. Shift-type wording is approved; exact Alarm Time wording still needs approval.

Smart Alarms. P2. Defect.

**Assigned developer:** Flutter developer only.

**What happened:** Both Smart Alarm info buttons were reported as unresponsive.

**Flutter developer tasks:** Show the agreed shift-type explanation: Choose the shift type this alarm applies to. Suggested time explanation: Choose the time you want the alarm to ring.

**Laravel developer tasks or checks:** No Laravel change is currently required for this issue. No server change is confirmed.

**How to check the fix:** Both buttons must open the right explanation. It must be readable, closable and reachable above the keyboard or sheet.

**Decision needed:** Approve the exact Alarm Time explanation.

**Screenshots:** The user reported this result. No screenshot is attached.

**Test record:** RUN-506,515. [Issue and pictures](BLG-Issues-and-Fixes.html#ALARM-03).

## SEARCH-01 Make clear-filter Apply look active and explain search rules

**Screen:** Shift Pattern filter Apply Fluid volume filter and Sleep search

**How to get there:** Shift Manager → Shift Pattern → filters; Fluid Intake → history → filters → Volume Consumed; Sleep Tracker → Sleep History → search

**Before you start:** Use existing records. This item groups usability and rule checks. Pattern Reset All plus Apply already works.

**Steps to repeat or inspect:** 1. On Patterns clear choices then tap the pale Apply and confirm results return. 2. Inspect Fluid volume slider and its meaning. 3. Check agreed supported Sleep date queries. Do not label an unsupported format as a bug.

**Route and test limits:** Pattern reset failure was withdrawn. Volume predicate and supported Sleep date formats need agreement. Some history entry shortcuts are not confirmed here.

Search and filters. P2. Improvement.

**Assigned developer:** Flutter developer + Laravel developer.

**What happened:** Pattern Reset first looked broken. Reset All then the pale Apply button restored all patterns, so that failure was withdrawn. Fluid volume-filter meaning and Sleep ISO-date search support were unclear.

**Flutter developer tasks:** Make Apply look active whenever it can clear an applied filter. Explain the volume filter and accepted search/date formats.

**Laravel developer tasks or checks:** Document the supported query formats and filter rules. Do not reopen the withdrawn pattern-reset bug or label an unsupported ISO date as a confirmed bug.

**How to check the fix:** Clear choices and Apply. All allowed results must return. Test values below, at and above the volume limit against the agreed rule. Document supported date searches.

**Decision needed:** Agree the volume-filter rule and supported Sleep date-search formats.

**Screenshots:** [E265](evidence/E265-pattern-reset-zero-disabled-apply.jpg), [E266](evidence/E266-pattern-reset-leaves-unlocked-filter-active.jpg), [E267](evidence/E267-pattern-reentry-restores-all-four.jpg), [E268](evidence/E268-pattern-date-created-start-control.jpg), [E269](evidence/E269-pattern-created-date-picker-default.jpg), [E270](evidence/E270-pattern-date-flow-one-result.jpg), [E271](evidence/E271-pattern-created-date-november-first-retained.jpg), [E272](evidence/E272-pattern-clear-date-zero-pale-apply.jpg), [E273](evidence/E273-pattern-zero-filter-apply-response-report.jpg), [E274](evidence/E274-pattern-clear-date-apply-restores-four.jpg), [E275](evidence/E275-pattern-reset-all-apply-restores-four.jpg), [E365](evidence/E365-fluid-volume-filter-slider-initial.jpg), [E366](evidence/E366-fluid-volume-filter-upper-limit-results.jpg), [E367](evidence/E367-fluid-volume-retained310.jpg), [E368](evidence/E368-fluid-volume310-clear-unconfirmed.jpg), [E369](evidence/E369-fluid-volume-cleared-date-start-control.jpg), [E486](evidence/E486-sleep-search-iso-date-no-data-copy.jpg), [E469](evidence/E469-sleep-history25nov8h-rested.jpg)

**Test record:** RUN-261–271,364–368,492. [Issue and pictures](BLG-Issues-and-Fixes.html#SEARCH-01).

## Agreed rules

### Sleep goal

Use the active custom Daily sleep goal. Use 8 hours only when no custom goal exists.

Test record: RUN-477.

### Sleep duration score

Duration score = slept hours / goal hours × 100. Cap this score at 100.

Test record: RUN-477.

### Sleep composite score

Overall Sleep score = 50% of duration score + 30% of quality score + 20% of energy score. Round the final percentage.

Test record: RUN-477.

### Quality mapping

1 star = Very Poor, score 15. 2 = Poor, 35. 3 = Average, 50. 4 = Good, 75. 5 = Excellent, 100.

Test record: RUN-477,517–520.

### Energy mapping

Exhausted = 15. Tired = 35. Alright = 50. Rested = 75. Refreshed = 100.

Test record: RUN-477.

### Sleep progress and debt

Progress = slept hours / goal hours × 100. Debt = slept time minus goal time. Show 0 without a minus sign. Agree decimal places and whether progress can exceed 100%.

Test record: RUN-477,482–485.

### Sleep score colours

Red below 50. Amber from 50 to 70. Gold from 71 to 75. Green above 75. Agree rounding and how to handle values between 70 and 71 before coding.

Test record: RUN-477.

### Fluid category goals

Use the newest active Daily goal for each fluid. Turn older Daily goals for that fluid off. Never add their targets together.

Test record: RUN-440–441.

### Fluid periods

New Fluid goals are Daily only. Keep Week and Month for charts. Agree what to do with old Weekly and Monthly goals.

Test record: RUN-461.

### Home Fluid

Add all logged fluids, including Alcohol, for the Home total. Use a 2500 ml Daily target. Keep this separate from each fluid type's goal.

Test record: RUN-427–429.

### Fluid layout

Keep the existing progress ring and chart carousel. Both cards must use the same selected fluid. Follow the existing-layout-v2 design.

Test record: RUN-463–464.

### Time display

Use 24-hour HH:mm. Agree full dates, timezone, daylight-saving changes and which date owns overnight records.

Test record: RUN-126 and subsequent requirements.

### No unsaved loss

Ask Keep editing or Discard changes before leaving a form with meaningful changes. An unchanged form can close without asking.

Test record: RUN-225,458,516,524.

### Tracking scope

Live Sleep tracking is not built in this app. Leave it out of the current test scope.

Test record: RUN-534.

### Alarm correction

The user confirmed that alarm delivery and deletion work. Record them as passed within the tested scope. Do not list them as untested.

Test record: RUN-535.

## Tests already done

### Authentication

Login checks, successful login, logout, Back and session/PIN screens were checked.

We have not independently checked whether the server revokes login tokens.

### Recovery

Reset forms, invalid email handling and missing code actions were checked.

The full password reset could not be completed because the email did not arrive.

### Shifts

Shift create/edit, overnight times, notes, breaks, overlap, calendar, history and search were checked.

Deleting one shift also removed another. Use disposable test shifts for further delete tests.

### Cycles and patterns

Cycle edits, counts, rename, added entries and saved values were checked. Pattern creation, reuse and scheduling were checked within the recorded tests.

Pattern repeat values did not agree across screens. Do not apply the diagnostic pattern to a schedule.

### Notifications

Read/unread filters, category filters, marking one item read and keeping read state after reopen were checked.

We have not checked every notification delivery rule or case where a notification should be suppressed.

### Fluid

Fluid intake, edits, goals, totals, categories, search, filters and charts were checked.

Several saves and calculations failed. The original QA checklist workbook stays unchanged.

### Sleep

An 8-hour overnight record was created and updated. Notes stayed saved after closing and reopening the app. Date/time pickers and dropdowns passed.

Score, progress, star labels, filters, info buttons and note font still need work. Live tracking is excluded.

### Smart Alarms

Alarm creation, keeping OFF after reopen, delivery and deletion passed within the recorded tests.

Editing, shared shift types and info buttons still need work. This does not cover every Android state or timing case.

## Next test areas

Nutrition and Activity, Settings, FAQ, Wellbeing Resources, Daily Journal and other remaining features will be tested later. They are not marked as tested by this report.
