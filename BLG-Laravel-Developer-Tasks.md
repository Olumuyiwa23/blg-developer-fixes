# Laravel developer tasks

Updated 26 November 2026. All items are Open.

These tasks belong to the Laravel developer. They cover API requests, validation, database records, queries, calculations and email jobs. A check or investigation is not a claim that Laravel caused the bug. Change server code only where the check shows it is needed.

## AUTH-01 Clear old login errors and fix Dismiss

**Screen:** Login then Home and menu

**How to get there:** Login screen → sign in → Home → open menu

**Before you start:** A test account with a known password. Start logged out.

**Steps to repeat or inspect:** 1. Enter a wrong password and submit. 2. Enter the correct password and sign in. 3. Check Home and the menu for the old error. 4. Tap Dismiss if the error is visible.

**Route and test limits:** Login-to-Home and menu behaviour is recorded. Exact login button label is not recorded here.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check whether old or delayed login responses cause the message to return. These screenshots do not show whether a login token is invalid.

**How to check the result:** Enter a wrong password, then log in correctly. Home and the menu must show no old error. Dismiss an error and return to the screen. It must stay hidden. Check that logout and the PIN-expiry Dismiss button still work.

[Issue and pictures](BLG-Issues-and-Fixes.html#AUTH-01)

## AUTH-02 Reject an invalid reset email address

**Screen:** Password reset email form and code screen

**How to get there:** Login → password recovery → email form → code screen

**Before you start:** A safe invalid email address. Do not use private credentials.

**Steps to repeat or inspect:** 1. Open password recovery. 2. Enter an incorrectly written email address. 3. Submit once. 4. Check whether the app opens code entry and says a code was sent.

**Route and test limits:** Recovery screens are recorded. The exact link/button wording on Login is not confirmed in this export.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check the email format on the server too. Return a clear field error. Do not try to send mail to an invalid address.

**How to check the result:** Try a blank address, an invalid address and a corrected valid address. Invalid addresses must not open the code screen or start an email send. Do not reveal whether an account exists.

[Issue and pictures](BLG-Issues-and-Fixes.html#AUTH-02)

## AUTH-03 Show Verify and Resend on the code screen

**Screen:** Password reset code screen

**How to get there:** Login → password recovery → enter registered test email → code screen

**Before you start:** A registered test account. Email delivery may still be blocked by AUTH-04.

**Steps to repeat or inspect:** 1. Submit the test email. 2. Look for Verify and Resend. 3. Scroll. 4. Check with the keyboard open and closed. 5. Return to the code screen and check again.

**Route and test limits:** Code screen and missing controls are recorded. Exact Login recovery-link wording is not confirmed.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return clear results for code checks, expired codes and resend requests. If a resend waiting period exists, return the real waiting time.

**How to check the result:** Check the screen when first opened and reopened, with the keyboard open and closed, and with a blank or entered code. The user must have a clear next step. Test a real valid code after AUTH-04 is resolved.

[Issue and pictures](BLG-Issues-and-Fixes.html#AUTH-03)

## AUTH-04 Find why reset emails do not arrive

**Screen:** Password reset email request and inbox

**How to get there:** Login → password recovery → enter registered test email → submit → check test inbox and mail provider

**Before you start:** Access to a registered test inbox. Laravel developer also needs safe server and mail-provider logs.

**Steps to repeat or inspect:** 1. Submit one reset request. 2. Record the request time and safe request ID. 3. Check inbox and spam. 4. Follow the request through server and provider logs. The recorded attempt still had no mail after 11 minutes.

**Route and test limits:** Missing email is user-reported and provider context is recorded. Do not send repeated requests or share reset codes.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Follow one test request from the app through server checks, the email job and the email provider. Check the environment, recipient and mail settings. Find where it stops before choosing a fix.

**How to check the result:** Use one registered test account. Confirm the request reaches the provider and the email arrives. Complete the reset privately. Do not put passwords, tokens or reset codes in the report.

[Issue and pictures](BLG-Issues-and-Fixes.html#AUTH-04)

## SHIFT-01 Check shift start and end times

**Screen:** Set Shift Details in custom shift and cycle setup

**How to get there:** Shift Manager → + → Custom Shift → Next → Add shift → Set Shift Details; also inspect the cycle entry form

**Before you start:** Use an unsaved working-shift draft. Agree equal-time rules first.

**Steps to repeat or inspect:** 1. Choose Day. 2. Set start and end to 00:00. 3. Submit the entry to the draft list. 4. Check for an error and whether the entry is added. Do not report a server save from this draft-only check.

**Route and test limits:** Custom Shift route is recorded. The separate cycle entry shortcut should be checked in the current build. Final invalid save was not proved.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check duration and dates when creating or updating a shift, including each shift in a batch. Use the agreed rules even if the app misses an error.

**How to check the result:** After the time rules are agreed, reject equal-time working shifts where a positive duration is required. A valid Night shift across midnight must still save. Rest Day and leave must follow their own rules.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-01)

## SHIFT-02 Keep the correct shift type and date when editing

**Screen:** Draft and saved shift editors including nested cycle entry editor

**How to get there:** Saved route: Shift Manager menu → Shift Schedule → select shift → Edit. Draft route: Custom Shift draft → select entry. Cycle route: Shift Cycle → select cycle → Update Shift Cycle → select entry.

**Before you start:** Use disposable shifts with known type, date and colour. Keep a second shift to check it is unaffected.

**Steps to repeat or inspect:** 1. Open the chosen entry. 2. Check date, type and colour before changing anything. 3. Cancel and reopen. 4. In a safe test, save a note-only or time-only change. 5. Reload and compare unchanged fields and other entries.

**Route and test limits:** Recorded issue spans several editors. Exact draft-row edit affordance varies and must be checked in the build.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check that the read response includes the correct type ID and date. Update only the selected shift. A blank field on screen does not prove the stored value was lost.

**How to check the result:** Open a shift, make no changes, cancel and reopen it. Type, date and colour must stay correct. Save a note-only or time-only change. Other fields and other shifts must stay unchanged.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-02)

## SHIFT-03 Find missing Training Patrol and Annual Leave shifts

**Screen:** Shift save result then Shift Schedule or calendar

**How to get there:** Shift Manager → + → Custom Shift → Next → Add shift → fill details → Submit draft → parent Submit → review → Yes, Proceed → View Shift Schedule

**Before you start:** A test account. Use Training, Patrol and Annual Leave separately. Use the source-run dates/types when reviewing the historical failure.

**Steps to repeat or inspect:** 1. Create one supported type with a known date and times. 2. Save once through review. 3. Record the response and new ID if returned. 4. Look for the record in Schedule and calendar. 5. Reload before retrying. Do not create duplicates to force a result.

**Route and test limits:** Custom save route is recorded. Some original submitted values were user-reported, so use the listed source runs for exact evidence limits.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Compare these shift types with working Day and Night saves. Check allowed types, database save results and schedule filters. An empty response alone does not prove the database insert failed.

**How to check the result:** Create each supported type in a safe test. It must return a clear result and appear once on the chosen date after reload and reopen. Unsupported types must show a clear failure instead of success.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-03)

## SHIFT-04 Remove saved notes and breaks when switched off

**Screen:** Edit saved shift optional note and break fields

**How to get there:** Shift Manager menu → Shift Schedule → select saved shift → Edit

**Before you start:** A disposable editable shift with a saved note and valid break. Use a date allowed by the current edit policy.

**Steps to repeat or inspect:** 1. Open Edit. 2. Switch the note or break off. 3. Save once. 4. Reload and reopen the same shift. 5. Compare the saved field with the request and response. Restore a safe baseline when needed.

**Route and test limits:** Saved-shift edit flow is recorded. Past-date rules blocked one earlier note-removal check.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Agree how a request clears a value: omitted field, null, empty value or a separate clear action. Remove the value in the same save and return the result.

**How to check the result:** Add a note and break, save, remove them, then reload and reopen. They must stay removed. Other shift values must stay unchanged. Compare the request, response and reloaded record.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-04)

## SHIFT-05 Keep breaks inside the shift times

**Screen:** Shift break fields and saved details

**How to get there:** Shift Manager menu → Shift Schedule → choose Night shift → Edit → break fields

**Before you start:** Disposable Night shift 24 November 22:00–25 November 06:00, or an equivalent allowed test date. Never use an important user shift.

**Steps to repeat or inspect:** 1. Enter a break 12:00–12:30 outside the shift. 2. In an isolated test, submit once. 3. Check validation, response and reloaded details. 4. Restore the valid break. Also check a valid next-day break after the fix.

**Route and test limits:** Original invalid interval and acceptance are recorded. Confirm date-edit restrictions before repeating the save.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check that the break is inside the shift, that its end follows its start and that its duration meets the agreed rules. Check both create and update requests.

**How to check the result:** Reject breaks before the shift, after the shift or outside a shift across midnight. Accept a valid overnight break. A rejected save must leave the original record unchanged.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-05)

## SHIFT-06 Agree how to handle overlapping shifts

**Screen:** Set Shift Details and schedule overlap result

**How to get there:** Shift Manager → + → Custom Shift → Next → Add shift → Set Shift Details → review and save

**Before you start:** Disposable Early shift 06:00–14:00 and candidate Day shift 12:00–16:00 on the same date. Original test date was 22 November.

**Steps to repeat or inspect:** 1. Prepare the overlapping Day entry. 2. Check for a conflict warning. 3. In an isolated test, complete the save. 4. Reload Schedule. Compare the result with the overlap rule agreed by product.

**Route and test limits:** Original overlap is recorded. Reject-versus-override policy still needs a decision.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check full dates and times against saved shifts and other shifts in the same batch. Use the same overlap rule when creating, editing and scheduling.

**How to check the result:** Test an overlap, shifts that meet at the same time and shifts across midnight. Each must follow the agreed rule. An edit must not create an overlap without the required warning.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-06)

## SHIFT-07 Delete only the selected shift

**Screen:** Selected shift details and delete confirmation

**How to get there:** Shift Manager menu → Shift Schedule → select the Day test shift → Delete Shift Schedule → confirmation

**Before you start:** Two disposable same-date shifts with distinct IDs: Day 12:00–16:00 and Early 06:00–14:00. Do not use real user records.

**Steps to repeat or inspect:** 1. Open Day and confirm its ID and times. 2. Tap Delete Shift Schedule. 3. Check Cancel first. 4. In the isolated test only, confirm deletion of Day. 5. Reload Schedule, calendar and restart. 6. Check that Early still exists.

**Route and test limits:** Delete route and loss of both same-date entries are recorded. High-risk test: do not repeat against existing records.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check the delete query, user permissions and number of deleted rows. Delete by the selected shift ID, not by date. The exact cause is still unknown.

**How to check the result:** Use two disposable test shifts on the same date. Delete one. Check the response, reloaded list, calendar and app restart. The other must remain. Cancel must delete nothing.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-07)

## SHIFT-08 Check the dates and scope before bulk deletion

**Screen:** Delete Shift bulk scope form

**How to get there:** Shift Manager → open Delete Shift form → Delete Type → single date or date range

**Before you start:** Read-only inspection first. Use a disposable account for any actual delete.

**Steps to repeat or inspect:** 1. Select a date range. 2. Choose an end date before the start. 3. Check immediate validation without confirming deletion. 4. Switch to single-date mode and check hidden dates do not carry over. 5. Preview/commit checks must wait for a safe test setup.

**Route and test limits:** Delete form and scope controls are recorded. The exact menu item used to open the form is not confirmed here. Reversed-range deletion was not submitted.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check the dates, selected scope, allowed records and user permissions. Return an accurate preview. Delete the agreed records together, without a partial result.

**How to check the result:** A reversed range must delete nothing. Switching between one date and a range must not carry over hidden dates. The preview and actual deleted IDs must match.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-08)

## SHIFT-09 Use one rule for editing past shifts

**Screen:** Edit a past saved shift

**How to get there:** Shift Manager menu → Shift Schedule → select a past shift → Edit → optional note

**Before you start:** A disposable past shift. The historical blocked attempt used a 6 November shift.

**Steps to repeat or inspect:** 1. Open the past shift. 2. Switch the note off or make an allowed note-only change. 3. Submit once in the safe account. 4. Record any past-date error. 5. Compare with the agreed past-edit policy.

**Route and test limits:** Past-edit validation block is recorded. Whether the edit should be allowed remains a product decision.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Use the same past-date rules as the app. Separate rules for creating a shift from rules for editing one. Check which fields the user may change.

**How to check the result:** Check past, current and future shifts. The app and server must allow or reject the same edits. An allowed note-only edit must not fail an unrelated date check.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHIFT-09)

## CYCLE-01 Show newly created cycles first

**Screen:** Shift Cycle list after creating a cycle

**How to get there:** Shift Manager menu → Shift Cycle → create a cycle → save → return to Shift Cycle list

**Before you start:** A disposable new cycle with a distinct name. Existing cycles should be present.

**Steps to repeat or inspect:** 1. Create and save one valid cycle. 2. Return to the list. 3. Reload and reopen the list. 4. Check whether the new cycle is first. 5. Editing an older cycle must not change creation order.

**Route and test limits:** List and newly-created-last result are recorded. Exact create-button label is not confirmed here.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return cycles in the agreed creation order across all pages, or return the fields the app needs to sort. Do not sort by last update time instead.

**How to check the result:** Create a disposable cycle. It must appear first after reload and reopen. Editing an older cycle must not change its creation order.

[Issue and pictures](BLG-Issues-and-Fixes.html#CYCLE-01)

## CYCLE-02 Use the right labels when viewing and updating cycles

**Screen:** View Shift Cycle and Update Shift Cycle

**How to get there:** Shift Manager menu → Shift Cycle → select a test cycle → Update Shift Cycle

**Before you start:** An unused disposable cycle, such as the recorded QA Edit Only fixture.

**Steps to repeat or inspect:** 1. Compare details with the editor. 2. Inspect the shift-type label. 3. Make one safe name, time or count edit. 4. Save and read the success message. 5. Reload and check there is one correct updated cycle.

**Route and test limits:** View/update screens and wrong success wording are recorded.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check that an update returns the updated cycle ID. The wrong success message alone does not prove a duplicate was created.

**How to check the result:** Change the name, hours or count, and add an entry. The app must show an update message and keep one correct cycle. Cancel without changes must leave it unchanged.

[Issue and pictures](BLG-Issues-and-Fixes.html#CYCLE-02)

## CYCLE-04 Explain zero days and why Save is unavailable

**Screen:** Cycle consecutive-day selector and Save state

**How to get there:** Shift Manager menu → Shift Cycle → select test cycle → Update Shift Cycle → entry day-count dropdown

**Before you start:** An unused test cycle with Day, Rest and Late entries. Keep all changes unsaved.

**Steps to repeat or inspect:** 1. Open the day-count selector. 2. Inspect/tap 0 day and note whether it can be selected. 3. Check positive counts in the draft. 4. In a separate safe draft, compare Save before/after adding Rest. 5. Cancel. Do not claim a server limit from a draft test.

**Route and test limits:** Zero-option and Save appearance checks are recorded. Actual Rest and maximum-count rules are not confirmed.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Confirm the allowed counts and cycle rules. Use the same checks on saved requests.

**How to check the result:** The user must understand zero and any Save restriction. Positive counts must give the right total. A 30-day draft test must not be reported as a successful server save.

[Issue and pictures](BLG-Issues-and-Fixes.html#CYCLE-04)

## PATTERN-01 Keep cycle days and repeat counts correct

**Screen:** Pattern review details and editor repeat values

**How to get there:** Shift Manager menu → Shift Pattern → create/review pattern; saved route: select pattern → Update Shift Pattern

**Before you start:** Use a disposable 2-day cycle and a pattern that repeats it twice. Keep the diagnostic pattern off the schedule.

**Steps to repeat or inspect:** 1. Note source cycle length 2 days. 2. Set 2 repeats during create. 3. Check review and save once. 4. Open details and editor. 5. Compare cycle days, repeats and total. 6. A safe name-only update must keep repeats.

**Route and test limits:** Recorded controlled fixture showed 2×2 during create, 1 day/4 repeats in details and 2 days/1 repeat in editor. Exact create entry shortcut is not confirmed here.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Compare the create, read and update data for the cycle linked to the pattern. Check saved repeats and the total calculation. The current evidence does not prove database corruption.

**How to check the result:** Create a pattern with a 2-day cycle repeated twice. Review, response, details and editor must all agree: 2 cycle days, 2 repeats, 4 total days. A name-only edit must keep the repeats. Do not apply the diagnostic pattern to a schedule yet.

[Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-01)

## PATTERN-02 Show the saved pattern name and correct screen wording

**Screen:** Final pattern review and create success

**How to get there:** Create cycle → save cycle → Add Cycle to Pattern → set repeats → Next → name pattern → review → final save

**Before you start:** A disposable pattern with a clear test name. Recorded name: QA Pattern Update Only.

**Steps to repeat or inspect:** 1. Set the test name. 2. Check the review wording and name. 3. Save once. 4. Compare the success name with list and details. Do not create another copy just because the message is wrong.

**Route and test limits:** Cycle-to-pattern stages and reviewed/saved names are recorded. Exact final confirmation-button wording should be checked in the build.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return the saved pattern ID, name and result. The wrong name on screen alone does not prove a duplicate was created.

**How to check the result:** Create a pattern with a clear test name. Review, success, list and details must show the same name and refer to a pattern.

[Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-02)

## PATTERN-03 Fix pattern menus and repeat editing

**Screen:** Pattern details/editor menus and blue repeat text

**How to get there:** Shift Manager menu → Shift Pattern → select pattern → three-dot control; then Update Shift Pattern → blue repeat text

**Before you start:** Use an existing pattern read-only. Do not save changes to shared cycles.

**Steps to repeat or inspect:** 1. Tap the details menu. 2. Open Update Shift Pattern and tap its menu. 3. Tap the blue repeat text on a cycle card. 4. Note whether it opens a repeat selector or Update Shift Cycle. 5. Exit without saving.

**Route and test limits:** These routes and the unexpected cycle-editor destination are recorded.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** If repeat editing is added, update only the selected cycle's link within the pattern. Check permissions for the linked cycle and pattern.

**How to check the result:** Every action must do what its label says. Changing repeats must affect only the selected pattern entry. Opening source-cycle details must keep the pattern draft.

[Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-03)

## PATTERN-04 Reject a pattern name made only of spaces

**Screen:** Update Shift Pattern name field

**How to get there:** Shift Manager menu → Shift Pattern → select a safe pattern → Update Shift Pattern → Pattern Name

**Before you start:** Disposable pattern. Record the current name and keep its cycles unchanged.

**Steps to repeat or inspect:** 1. Replace the name with spaces only. 2. Tap Update once. 3. Read the error and check its field. 4. Correct the name or cancel. 5. Reload to verify the saved name and cycles were not changed by the rejected attempt.

**Route and test limits:** Blank/spaces-only checks are recorded. Use a disposable pattern, not the shared historical fixture.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check the trimmed name before unrelated processing. Return a clear name-field error for blank or spaces-only input.

**How to check the result:** Blank and spaces-only names must be rejected without saving. After a valid name is entered, the old name error must clear and the cycle choices must remain.

[Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-04)

## PATTERN-05 Make pattern setup easier without losing saved cycles

**Screen:** Cycle-to-pattern naming repeats and review flow

**How to get there:** Create cycle → save → Add Cycle to Pattern → repetition sheet → Next → name pattern → review

**Before you start:** Design review first. A separately saved disposable cycle. No forced draft loss was proved.

**Steps to repeat or inspect:** 1. Walk through repetitions, naming and review. 2. Read the start-over warning. 3. Check the agreed Back-to-edit behaviour in a test build. 4. Confirm that saved cycles remain even if a pattern draft is discarded.

**Route and test limits:** Flow and confusing warning are recorded. Combining screens and resumable drafts are proposed changes, not an existing feature or confirmed data-loss bug.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** If the design is approved, agree how drafts and retries work. A repeated save must not create duplicates. Discarding a pattern draft must not delete saved cycles.

**How to check the result:** After design approval, make a mistake, return to edit and continue without losing the pattern choices. Separately saved cycles must remain.

[Issue and pictures](BLG-Issues-and-Fixes.html#PATTERN-05)

## NOTIF-01 Keep notification category and read filters working together

**Screen:** Full Notifications page category and Read/Unread tabs

**How to get there:** Home → notification bell → Notifications → Activity → switch Unread/Read

**Before you start:** Test notifications in more than one category and read state. Avoid changing all messages at once.

**Steps to repeat or inspect:** 1. Select Unread and Activity. 2. Switch to Read without reselecting Activity. 3. Compare row categories with the highlighted filter. 4. Reselect Activity and compare. 5. Repeat in the other direction after the fix.

**Route and test limits:** Home full Notifications route and mismatched results are recorded. Shift Manager bell opens a different sheet.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check that the query and cached results use both category and read status. The exact cause is not yet confirmed.

**How to check the result:** For every category, switch between Read and Unread. Every row must match both selections. Keep individual Mark as read and saved read state working after reopen.

[Issue and pictures](BLG-Issues-and-Fixes.html#NOTIF-01)

## SHARED-01 Separate no records no matches and loading errors

**Screen:** Search no-match screens in Shift Pattern Fluid and Sleep History

**How to get there:** Open the relevant history/list → search field → enter a query with no matches

**Before you start:** Known saved records must exist. Use only search and clear; do not create/delete records.

**Steps to repeat or inspect:** 1. Verify records are visible. 2. Enter a no-match query. 3. Read the empty message. 4. Open the keyboard on the pattern no-match screen and check layout. 5. Clear search and confirm records return.

**Route and test limits:** Cross-screen issue. Relevant modules and source runs are listed. Supported search fields/formats vary; confirm them before treating a no-match as a search failure.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return an empty successful result differently from a failed request. Agree which fields and date formats search supports.

**How to check the result:** Start with known records and search for no match. Show the no-match message. Clear must restore the records. A network error must show an error, not no records.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHARED-01)

## SHARED-02 Ask before discarding unsaved changes

**Screen:** Changed cycle Fluid and Sleep forms on exit

**How to get there:** Open a saved test record/cycle → Edit or Update → change a meaningful field → Cancel or Back

**Before you start:** A safe saved record. Note original values. Do not tap Save.

**Steps to repeat or inspect:** 1. Change the note or another meaningful field. 2. Tap Cancel or screen Back. 3. Check for Keep editing / Discard changes. 4. In the fixed build, check both choices. 5. Reopen and verify saved data. Test Android Back separately.

**Route and test limits:** Missing prompts on the listed tested exits are recorded. Android Back and every sheet-close route were not all verified; these are follow-up checks.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Leaving the screen must not save the draft. No server change is confirmed unless draft saving is added.

**How to check the result:** Check screen Back, Android Back, Cancel and closing the sheet. Keep editing must keep the changes. Discard must restore the saved values. Leaving must not accidentally save.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHARED-02)

## SHARED-03 Use clear times and next-day labels

**Screen:** Shift/cycle time fields cards and details

**How to get there:** Shift Manager → Shift Schedule → overnight entry → details/Edit; also Shift Cycle → select cycle

**Before you start:** A known overnight 23:00–07:00 test entry, plus Rest Day/full-day entries if supported.

**Steps to repeat or inspect:** 1. Compare displayed times on list, details, review and editor. 2. Check whether the end is labelled next day. 3. Compare duration text and break dates. 4. Do not change saved data for this display check.

**Route and test limits:** Time-format differences are recorded across modules. Full timezone/daylight-saving and gross/net rules still need agreement.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Agree the full date and time format, timezone and daylight-saving handling. Do not work out the date from clock text alone.

**How to check the result:** An overnight 23:00–07:00 entry must show the right duration and next-day date. Check midnight and year changes too.

[Issue and pictures](BLG-Issues-and-Fixes.html#SHARED-03)

## FLUID-01 Keep cancelled Fluid changes out of saved details

**Screen:** Fluid Record Details immediately after Cancel

**How to get there:** Home drawer → Fluid Intake → history → select test record → Edit → amount → Cancel

**Before you start:** A saved Water record of 250 ml. Use a safe copy. Keep the original date and time.

**Steps to repeat or inspect:** 1. Change 250 to 300 ml. 2. Tap Cancel without Save. 3. Read immediate details. 4. Return to history and reopen the same record. 5. Compare amounts.

**Route and test limits:** Details/update/Cancel path is recorded. Exact history shortcut wording should be checked in the current build. Server mutation was not proved.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check that Cancel sends no update request. A server change was not proved in this test.

**How to check the result:** Change the volume and cancel. Details immediately after Cancel, History and reopened details must all show the original volume. A real saved update to 300 ml must still work.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-01)

## FLUID-02 Require an Alcohol percentage entered by the user

**Screen:** Create Fluid record Alcohol percentage field

**How to get there:** Home drawer → Fluid Intake → + → choose Alcohol → percentage field

**Before you start:** Disposable test record. Leave the percentage hint untouched. Keep other required fields valid.

**Steps to repeat or inspect:** 1. Select Alcohol. 2. Leave percentage empty/untouched. 3. In an isolated account, submit once. 4. Compare create response, details and reopened percentage. 5. Do not assume hint text is entered data.

**Route and test limits:** Alcohol creation and 0-versus-4.5 mismatch are recorded. Exact create-screen title may differ.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Require a numeric percentage for Alcohol. Return the same saved value on create and read. Find why 0% and 4.5% differed.

**How to check the result:** Blank or untouched percentage must not save Alcohol. An allowed entered value must stay the same after save, reload and reopen. Other fluid types must not require it.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-02)

## FLUID-03 Reject Alcohol percentages above 100

**Screen:** Create Fluid record Alcohol percentage validation

**How to get there:** Home drawer → Fluid Intake → + → Alcohol → percentage

**Before you start:** Disposable test account. Use 101% once only. Keep other required values valid.

**Steps to repeat or inspect:** 1. Enter 101%. 2. Submit once in the safe account. 3. Inspect response and reload details if saved. 4. Check negative requests directly on the server after agreeing bounds. 5. Treat 5.5 as input-only until its save is tested.

**Route and test limits:** 101% saved/retrieved is recorded. Negative input was blocked by the tested keyboard; decimal save was not verified.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Reject values above 100. Test negative requests directly too. The keyboard blocking a sign does not prove the server rejects negative values.

**How to check the result:** Values above 100 and negative values must not save. Test the agreed minimum and whether 5.5 saves correctly.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-03)

## FLUID-04 Clear old Fluid validation errors and fix Dismiss

**Screen:** Fluid amount and goal-name validation errors

**How to get there:** Fluid Intake → + → amount field; also Fluid goals → add goal → Goal Name

**Before you start:** An unsaved form. For amount use 0 then 250. For name trigger the required error then enter a valid name. Avoid a valid submit that creates an extra record.

**Steps to repeat or inspect:** 1. Trigger the invalid-field error. 2. Correct the value. 3. Move focus without submitting. 4. Check whether the old error clears. 5. Tap Dismiss on any error banner and check its response.

**Route and test limits:** Amount and goal-name checks are recorded. Exact goal-menu label/entry shortcut is not confirmed here.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return field errors separately from connection or server errors. Check for duplicate or late responses if they bring back old errors.

**How to check the result:** Enter an invalid value, then correct it. The old error must clear at the agreed point. A successful save must show no old error. Dismiss must remove the banner.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-04)

## FLUID-05 Fix Tea goal updates and handle server errors safely

**Screen:** Update Fluid intake goal

**How to get there:** Fluid Intake → goal list → select the Tea Daily goal → update form

**Before you start:** Safe Tea goal with saved target 200 ml. Keep other values unchanged and inspect safe request logs.

**Steps to repeat or inspect:** 1. Make a name-only change and submit once. 2. Record HTTP status/content type and app error. 3. Reload the original goal. 4. In a separate controlled attempt, change target only. 5. Do not keep retrying after a 404.

**Route and test limits:** Update form, Tea baseline and errors are recorded. Exact goal-list menu label is not confirmed in this export.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check the deployed update route, method, login checks and goal ID. Return JSON error details. The parsing error may follow the 404. Find the cause from a request trace.

**How to check the result:** Save a name-only change and a target-only change. Reload must show each correct result once. A test 404 HTML response must show a readable error without a crash or false success.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-05)

## FLUID-06 Keep a goal switch change after reopening

**Screen:** Fluid goal active switch and reopened goal list

**How to get there:** Fluid Intake → goal list → target goal switch → leave and reopen

**Before you start:** Historical failure used Alcohol Weekly. Use a disposable eligible Daily goal for the fix check after the legacy-goal rule is agreed.

**Steps to repeat or inspect:** 1. Record the current switch state. 2. Toggle once. 3. Inspect save result. 4. Leave, reload and reopen. 5. Compare saved state with the switch.

**Route and test limits:** Weekly OFF failure is user-confirmed. Daily-only goals were approved later. Do not delete or migrate old goals during reproduction.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check the switch update and read response. Agree how to handle old Weekly goals before changing their behaviour.

**How to check the result:** Turn an eligible Daily goal on or off, reload and reopen. The saved state must remain. A failed update must show an error. Do not delete old Weekly goals just to test this.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-06)

## FLUID-07 Use the newest active Daily goal instead of adding targets

**Screen:** Tea Daily goals list and effective dashboard target

**How to get there:** Fluid Intake → goals → Tea Daily goals; then Tea dashboard/target

**Before you start:** Safe test account with Tea Daily goals 200 ml and newer 1 ml. A controlled Tea intake of 100 ml gives the historical comparison.

**Steps to repeat or inspect:** 1. Inspect which goals are ON. 2. Read API and dashboard effective target. 3. Check whether targets are added to 201. 4. Reload and compare. Use only disposable goals when creating the two-goal setup.

**Route and test limits:** Two active goals and summed 201 target are recorded. Exact goal-menu wording is not confirmed.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Use the newest active Daily goal for that fluid, based on the agreed creation order. Turn older Daily goals for the same fluid off in the same operation. Handle simultaneous saves safely.

**How to check the result:** Create two safe Daily goals for one fluid. Only the newest target must apply. Never add the targets. Other fluids must stay unchanged. The API and reopened screens must agree.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-07)

## FLUID-08 Allow only Daily goals for new Fluid goals

**Screen:** New Fluid goal period selector

**How to get there:** Fluid Intake → add intake goal → period selector

**Before you start:** Unsaved new goal form. Keep existing Weekly/Monthly records unchanged.

**Steps to repeat or inspect:** 1. Open the period choices. 2. Compare them with the approved Daily-only requirement. 3. In the fixed build, check new goals accept Daily only. 4. Check Week and Month chart tabs still exist.

**Route and test limits:** This is an approved change. Existing legacy-goal handling is undecided. Exact goal-entry shortcut should be checked in the build.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Accept only supported periods for new goals. Agree how to keep, convert or archive old Weekly and Monthly goals without silently losing them.

**How to check the result:** New goals must be Daily only. Week and Month reports must still work. Old goals must follow the agreed handling rule.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-08)

## FLUID-09 Include saved Alcohol in Alcohol totals

**Screen:** Alcohol dashboard total and selected-fluid trends

**How to get there:** Fluid Intake → select Alcohol in the existing fluid selector → summary/chart cards → history/details for the saved record

**Before you start:** A known saved 100 ml Wine/Alcohol test record on the selected date. Keep date and category IDs in the safe trace.

**Steps to repeat or inspect:** 1. Verify the record in details/history. 2. Select its date and Alcohol. 3. Read the dashboard total and API consumed value. 4. Compare with the saved record. 5. Check category mapping without creating more duplicates.

**Route and test limits:** Saved record and zero Alcohol total are recorded. Exact mapping cause is unconfirmed.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Follow the saved drink type to its fluid category. Check category IDs, dates and total queries. Find why the saved record is excluded.

**How to check the result:** One controlled Alcohol record must count once in the Alcohol Daily total and Alcohol charts. Other categories and the all-fluid Home total must stay correct.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-09)

## FLUID-10 Use a 2500 ml Daily target for the Home total

**Screen:** Home all-fluid Daily total and progress

**How to get there:** Home → Fluid summary card; compare Fluid Intake records for the same date

**Before you start:** Known same-date total 800 ml across allowed fluid types. The agreed Home target is 2500 ml/day.

**Steps to repeat or inspect:** 1. Confirm all-fluid consumed total for the day. 2. Read Home progress and target. 3. Compare 800/2500 = 32% with the shown 80%. 4. Include Alcohol once. Do not create data solely to match an old total.

**Route and test limits:** Home 800 ml/80% and the 2500 ml requirement are recorded. Earlier 600 ml belonged to different test data.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return the same all-fluid Daily total and 2500 ml target. Count Alcohol once.

**How to check the result:** 800 ml must show 32%. The earlier 600 ml total remains valid for its earlier test data. Do not leave out Alcohol or add category-goal targets to calculate the Home target.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-10)

## FLUID-11 Show only the selected fluid in Week and Month charts

**Screen:** Fluid dashboard chart card selected category and period

**How to get there:** Home drawer → Fluid Intake → select Coffee or Tea → swipe to existing chart card → Week/Month

**Before you start:** Known per-category records. Recorded Coffee 100 ml and Tea 100 ml were being compared with combined totals.

**Steps to repeat or inspect:** 1. Select Coffee and a period. 2. Read chart points and request category. 3. Switch to Tea. 4. Compare with each category's own records. 5. Check selector stays in sync across both carousel cards.

**Route and test limits:** Existing selector/carousel and combined Week data are recorded. Use the current layout; do not apply the withdrawn redesign.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Filter totals by the requested fluid category. Return the period, units and date range. Do not return all-fluid totals for a single-fluid request.

**How to check the result:** With Coffee 100 ml and Tea 100 ml in the test data, each chart must show its own 100 ml, not the combined 600 ml. Changing fluid or period must update both cards consistently.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-11)

## FLUID-12 Make the existing Fluid chart easier to read

**Screen:** Existing Fluid chart exact values and Month line

**How to get there:** Home drawer → Fluid Intake → swipe to chart card → Week or Month

**Before you start:** A selected fluid/date period with known records. Keep the current carousel layout.

**Steps to repeat or inspect:** 1. Choose Week. 2. Tap a data point and check for an exact value. 3. Choose Month. 4. Check line visibility, units, dates and scale. 5. Compare with the selected fluid's records.

**Route and test limits:** No Week exact value and unclear Month series are recorded. Week/Month tab design is approved work, not a claim that the current tabs already exist.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return dated values with fluid category and period details. Agree how totals are calculated and whether a missing day means zero or no data.

**How to check the result:** The selected fluid's values must be readable and show exact amounts on selection. Keep both cards' fluid choice in sync. Keep current navigation, add button and layout.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-12)

## FLUID-13 Filter Fluid history to the selected day only

**Screen:** Fluid history date filter

**How to get there:** Home drawer → Fluid Intake → history → filter → date section

**Before you start:** Records on the chosen date and another date, including Today where available. Clear other filters first.

**Steps to repeat or inspect:** 1. Select one date. 2. Apply once. 3. Check every result date. 4. Note whether Today is incorrectly included. 5. Reset and Apply to recover the list.

**Route and test limits:** Selected-day mismatch is recorded. Exact date-section label and history entry shortcut should be checked in the build.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Query only the selected local day in the agreed timezone. Do not treat it as all dates since that day.

**How to check the result:** Choose a day with known records. Only that day must appear. Records from adjacent days must be excluded. Reset and Apply must restore the full allowed history.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-13)

## FLUID-14 Do not silently change a negative goal to positive

**Screen:** New Fluid goal target input

**How to get there:** Fluid Intake → add intake goal → Target Volume

**Before you start:** Disposable test account. Use the original Tea setup if available. Do not submit an important goal.

**Steps to repeat or inspect:** 1. Try entering or pasting −1. 2. Check the displayed value before submit. 3. In the isolated test, inspect the outgoing target. 4. Check whether +1 is saved instead. 5. Test a direct negative server request separately.

**Route and test limits:** Recorded request sent +1. It does not prove a negative request was accepted. Exact goal-menu label is not confirmed.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Test positive-value validation directly on the server. The +1 request is not proof that negative requests are accepted.

**How to check the result:** Typing or pasting a negative target must not create a +1 goal. A direct negative request must be rejected. Zero must still fail and a valid positive value must save.

[Issue and pictures](BLG-Issues-and-Fixes.html#FLUID-14)

## SLEEP-01 Update the Sleep score when the goal changes

**Screen:** Sleep overview score after changing goal

**How to get there:** Sleep Tracker overview → menu → Sleep goal settings → update target → return to selected date

**Before you start:** Saved 8-hour record with quality Good and energy Rested. Compare goal 8h30 with 8h. Preserve note and record values.

**Steps to repeat or inspect:** 1. Select the record date. 2. With goal 8h30, read score 85. 3. Open the goal settings and change only target to 8h. 4. Save once. 5. Return, reload/reopen and read score. Expected 88.

**Route and test limits:** Goal editor/picker and overview are recorded. Exact menu label for entering goal settings should be checked in the build.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** If the server calculates the score, check which goal it uses and when it recalculates. Return matching goal, duration, score parts and final score. We have not confirmed which side owns the calculation.

**How to check the result:** For the same 8-hour Good/Rested record, an 8-hour 30-minute goal must give rounded 85. An 8-hour goal must give rounded 88. Check again after leaving and reopening.

[Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-01)

## SLEEP-02 Show Sleep duration progress separately from the score

**Screen:** Sleep overview weekday progress and debt

**How to get there:** Open Sleep Tracker overview → select the known record date

**Before you start:** Same 8-hour Good/Rested record and goals 8h30 then 8h. Use safe goal changes only.

**Steps to repeat or inspect:** 1. Read progress, debt and overall score as separate values. 2. At 8h30 goal compare progress 94.1176% and debt −30m. 3. At 8h goal compare 100% and 0 debt. 4. Check zero is not shown with a minus sign.

**Route and test limits:** Overview/progress/debt observations are recorded. Display precision and progress above 100% are still decisions.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return or calculate progress and debt using the same active goal. Keep duration score, progress and overall score as separate values.

**How to check the result:** 8 hours against 8 hours 30 minutes gives 94.1176% progress and −30 minutes debt. Against 8 hours it gives 100% and 0 debt. Overall Sleep scores remain 85 and 88.

[Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-02)

## SLEEP-03 Fix the labels for one and four stars

**Screen:** Create Sleep Record star selector

**How to get there:** Sleep Tracker overview → + → Create Sleep Record → Sleep Quality

**Before you start:** Unsaved form. Leave times/energy unchanged. No save is needed to repeat the label mismatch.

**Steps to repeat or inspect:** 1. Tap 1 star and read the label. 2. Tap 2, 3, 4 and 5 in turn. 3. Compare filled count and label each time. 4. Do not save equal-time defaults. Save/reopen checks belong to the later safe retest.

**Route and test limits:** One/four-star mismatch and five-star Excellent are recorded. Five-star display is a pass.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check that the saved rating is 1 to 5 and uses the agreed score mapping. We have not proved that stored ratings are wrong.

**How to check the result:** Select each rating from 1 to 5. Use safe test records to save and reopen. Filled stars, label, saved number and score must agree. Keep five-star Excellent working.

[Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-03)

## SLEEP-04 Keep Sleep filter choices and make Reset All clear them

**Screen:** Sleep History filter sheet and result list

**How to get there:** Sleep Tracker → Sleep History → filter icon → Sleep Log Date or Sleep Quality

**Before you start:** Known records inside and outside Last 7days, and a Good record. Clear the search field first.

**Steps to repeat or inspect:** 1. Choose Last 7days and Apply once. 2. Reopen and inspect selection/count. 3. Choose Good and Apply; reopen again. 4. Use Reset All then Apply and check results. 5. Note the red header X workaround separately.

**Route and test limits:** Sleep History and filter sections are recorded. Exact shortcut from overview to History should be checked in the current build.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Check that a cleared filter removes the previous query conditions and cached results.

**How to check the result:** Apply Good and Last 7days, then reopen. Choices, count and results must agree. Reset All followed by Apply must clear choices, results filtering and count. Keep search-clear X separate.

[Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-04)

## SLEEP-05 Explain and check Sleep chart values

**Screen:** Sleep Pattern carousel chart

**How to get there:** Sleep Tracker overview → swipe left to Sleep Pattern → period selector → Daily/Weekly/Monthly

**Before you start:** Known 8-hour sleep record on the selected date. No new entries are needed.

**Steps to repeat or inspect:** 1. Open Daily and compare the plotted point with 8h. 2. Check units and tap for exact value. 3. Open Weekly and preserve the working 8h exact value. 4. Open Monthly and compare period/scale with source records.

**Route and test limits:** Carousel, period selector and observations are recorded. Monthly measure and aggregation are not yet agreed.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Agree how Daily, Weekly and Monthly points are calculated. Define date ranges and missing days. Compare returned points with saved sleep records.

**How to check the result:** The 8-hour test record must produce the right point for the agreed measure. Monthly values must match the records and remain visible. Keep Weekly exact-value display working.

[Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-05)

## SLEEP-09 Explain the Sleep date and agree input rules

**Screen:** Create Sleep Record date times quality and energy defaults

**How to get there:** Sleep Tracker overview → + → Create Sleep Record

**Before you start:** Fresh unsaved form. Original form defaulted equal times, one star and Exhausted.

**Steps to repeat or inspect:** 1. Inspect defaults before typing. 2. Check whether Date means sleep-start or wake-up day. 3. Enter an overnight draft and inspect next-day cues. 4. Do not submit equal-time or future values until product rules and safe tests are agreed.

**Route and test limits:** Defaults and date ambiguity are recorded. Invalid equal-time submission was not run. Date/future-entry policies are undecided.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Agree date meaning, equal-time rules and future-entry rules first. Calculate duration from the full agreed dates and times.

**How to check the result:** Test overnight, equal-time and future entries against the agreed rules. Do not report untested equal-time or future-date server failures as confirmed bugs.

[Issue and pictures](BLG-Issues-and-Fixes.html#SLEEP-09)

## ALARM-01 Use the shared shift types for alarms

**Screen:** Create Smart Alarm Link to Shift dropdown

**How to get there:** Sleep Tracker overview → menu → Smart Alarm → + → Link to Shift dropdown

**Before you start:** Read-only new-alarm form. Existing alarms must stay unchanged.

**Steps to repeat or inspect:** 1. Open Link to Shift. 2. Read all listed options. 3. Compare with applicable Shift Manager types. 4. Close without saving.

**Route and test limits:** Smart Alarm route and Night/Day-only list are recorded. Eligible Rest/leave types need a decision.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Return and check the allowed type IDs. Explain invalid or outdated types instead of silently changing the user's choice.

**How to check the result:** Allowed shared types must appear, save and reopen correctly. Existing Night and Day alarms must still work. Do not invent a new hardcoded list.

[Issue and pictures](BLG-Issues-and-Fixes.html#ALARM-01)

## ALARM-02 Allow editing from active and inactive alarm rows

**Screen:** Inactive Smart Alarm row time and icon

**How to get there:** Sleep Tracker overview → menu → Smart Alarm → inactive alarm row

**Before you start:** Use a disposable OFF alarm. Historical example: 23:45 Night. Keep original active alarms unchanged.

**Steps to repeat or inspect:** 1. Tap the inactive time, icon and row away from the switch. 2. Check whether Edit opens. 3. Do not toggle or swipe-delete during this check. 4. After the fix, edit time/type and verify it stays OFF. Test active-row editing separately.

**Route and test limits:** Inactive-row taps did nothing by user report. Active-row editing is a retest requirement, not a proved original active-row failure.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Update only the selected alarm ID. Adjust only that alarm's scheduled delivery when needed. Keep its on/off state unless the user changes it.

**How to check the result:** Open both active and inactive rows. Edit the correct alarm. An inactive alarm must stay OFF after changing time or type. Cancel must keep saved values. Other alarms must stay unchanged.

[Issue and pictures](BLG-Issues-and-Fixes.html#ALARM-02)

## SEARCH-01 Make clear-filter Apply look active and explain search rules

**Screen:** Shift Pattern filter Apply Fluid volume filter and Sleep search

**How to get there:** Shift Manager → Shift Pattern → filters; Fluid Intake → history → filters → Volume Consumed; Sleep Tracker → Sleep History → search

**Before you start:** Use existing records. This item groups usability and rule checks. Pattern Reset All plus Apply already works.

**Steps to repeat or inspect:** 1. On Patterns clear choices then tap the pale Apply and confirm results return. 2. Inspect Fluid volume slider and its meaning. 3. Check agreed supported Sleep date queries. Do not label an unsupported format as a bug.

**Route and test limits:** Pattern reset failure was withdrawn. Volume predicate and supported Sleep date formats need agreement. Some history entry shortcuts are not confirmed here.

**Assigned developer:** Flutter developer + Laravel developer.

**Your task:** Document the supported query formats and filter rules. Do not reopen the withdrawn pattern-reset bug or label an unsupported ISO date as a confirmed bug.

**How to check the result:** Clear choices and Apply. All allowed results must return. Test values below, at and above the volume limit against the agreed rule. Document supported date searches.

[Issue and pictures](BLG-Issues-and-Fixes.html#SEARCH-01)

## No Laravel change currently required

- CYCLE-03: Remove the cycle menu that does nothing. Assigned to Flutter.
- NOTIF-02: Use the same blue bell icon on all screens. Assigned to Flutter.
- SLEEP-06: Make Sleep quality and mood info buttons work. Assigned to Flutter.
- SLEEP-07: Match the note font and fix Sleep wording. Assigned to Flutter.
- SLEEP-08: Do not go back to a completed success screen. Assigned to Flutter.
- ALARM-03: Make alarm info buttons work. Assigned to Flutter.
