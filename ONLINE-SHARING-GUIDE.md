# Put the files online and track the work

Updated 26 November 2026.

## Share one Excel file

1. Extract the whole ZIP.
2. Upload BLG-Fixes-Tracker.xlsx to the team's OneDrive or SharePoint.
3. Choose Share and give the developers editing access.
4. Send the team this one workbook link. Avoid sending separate copies to each person.
5. Assign owners and keep Status up to date: Open, Ongoing or Fixed.
6. Mark Fixed only after the test checks pass and the build and evidence are recorded.

Open is red. Ongoing is amber. Fixed is green. If an item needs a decision or cannot proceed, explain why in Notes. Keep it Open or Ongoing as appropriate.

Microsoft instructions: https://support.microsoft.com/en-us/excel/get-started/collaborate-on-excel-workbooks-at-the-same-time-with-co-authoring

## Put the report and pictures on a website

Ask the web administrator to upload these together, keeping the names and folders unchanged:

- index.html
- BLG-Issues-and-Fixes.html
- BLG-Image-References.html
- evidence folder
- Excel workbook and Word document

Use the company's website with a login where possible. An alternative is Cloudflare Pages Direct Upload. Upload the extracted files, not local build scripts or raw QA logs. Add access protection for the report, pictures and downloads before sharing them. A hard-to-guess website address does not make it private.

Upload instructions: https://developers.cloudflare.com/pages/get-started/direct-upload/
Access protection: https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/

## Make Excel links work online

The local workbook has clickable links. Implementation opens the matching HTML issue. Image references opens each picture. For local use, extract everything and open the workbook in desktop Excel. Keep the evidence folder beside it.

If the workbook is opened in a browser or stored away from the report, its links need full website addresses. After publishing, give the real report address to the workbook maintainer. They must update links in both sheets to use that address.

Example only: https://YOUR-HOST/BLG-Issues-and-Fixes.html#SLEEP-01. Replace YOUR-HOST with the actual website. Picture links must use the real evidence filename. No website has been published by this package update. A OneDrive folder link is not the report's website address.

## Keep the team record current

The HTML page shows the status when it was generated. Changing Excel does not change HTML automatically. Use the shared Excel file for ongoing updates. Publish a new HTML copy when needed.

Keep the same issue IDs in tickets and discussions. Record the owner, code location, build, change made, test result and evidence. Add a new Retest log row for every test attempt. Keep earlier failed attempts.

For automatic updates, team comments or notifications, move these issue IDs into the team's existing issue tracker or build that extra functionality. This package does not include a live tracking service.

DEVELOPER ASSIGNMENTS
Flutter developer handles the frontend app. Laravel developer handles backend APIs, server and database. Each issue now names the assigned work. In Excel, Implementation column C is Flutter and column D is Laravel. Fix tracker has separate developer-name and work-status columns. Six Flutter-only items mark Laravel Not required. Read BLG-Flutter-Developer-Tasks.md or BLG-Laravel-Developer-Tasks.md for the separate lists.

MISSING COLUMNS ADD-ON
BLG-Missing-Reproduction-Columns.xlsx has the screen, route, setup, repeat steps, actual result, expected checks, route limits and source runs for all 54 IDs. Use Fix ID to match rows in the live sheet. Do not replace live owner, status or retest fields. Read How to add in the workbook. The TSV copy can also be imported. The full local tracker has the same new fields in Implementation columns K–R. Unconfirmed routes are labelled.
