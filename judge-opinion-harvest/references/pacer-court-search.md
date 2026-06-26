# PACER Court Search — Procedure for Building a Judge-Filtered Case List

## Why PACER Court Search and not the district CM/ECF

District CM/ECF systems (e.g., D. Nev. at `ecf.nvd.uscourts.gov`) generally **do not expose a judge-name filter** in any of their reports. Fields verified absent across D. Nev.'s reports as of April 2026:

- Written Opinions Report — fields are case number, party name, office, nature of suit, cause, case flags, date range. No judge field.
- Civil Cases Report — same fields, no judge field.
- Docket Activity Report — case number, office, case type, event category, case flags, date range. No judge field. Carries the ominous warning: "This report is not subject to the 30-page billing cap." Avoid for multi-year sweeps.
- iquery — case number, status, dates, nature of suit, cause, party name. No judge field.

**Do not** spend time clicking through district CM/ECF reports looking for a judge filter. It is not there. Go directly to PACER Court Search.

## Procedure

### 1. Confirm the user is logged into PACER

Have the user navigate to `https://pcl.uscourts.gov/` and sign in with their PACER credentials. The skill must not enter PACER credentials.

### 2. Run the Court Search

On `pcl.uscourts.gov`:

1. Click **Search**.
2. Set **Court Type** to U.S. District Courts (and U.S. Bankruptcy Courts if relevant).
3. Set **Court(s)** to the specific court(s) where the judge sits (e.g., "Nevada District Court").
4. Set **Judge Last Name** to the judge's surname.
5. Set **Date Filed From** to the date the judge took the bench (or the user's preferred start date).
6. Set **Date Filed To** to today.
7. Run the search.

PACER returns a paginated list of cases. PDF export is available from the results-page toolbar. Caps apply per the PACER fee schedule — typically $3 per report.

### 3. Export to PDF

Click the **PDF** export button on the results page. Save the file. Per-page charges apply for the export but most exports are inexpensive.

### 4. Read and parse the PDF

Once the user provides the exported PDF (in their working folder or Downloads), use the `pdf` skill to extract the text. The export typically lists each case as a row with the case number, caption, court, filing date, and assigned judge.

Extract every line containing the judge's three-letter case-caption code.

**Why the three-letter code matters.** Even after a Court Search by judge name, the captions in the PDF will show the judge's three-letter code in the case number string (e.g., `3:24-cv-01234-ART-CLB`). Filtering on the three-letter code is the most reliable second pass — it catches cases that may have been missed by a name-only filter (e.g., reassignments where the judge's name appeared in the docket only after a later entry).

Common code conventions:

- The first three letters after the case number are the assigned **district judge**.
- The next three letters (after another hyphen) are the assigned **magistrate judge**.
- E.g., `ART-CLB` = Anne R. Traum (district) + Carla L. Baldwin (magistrate). `ART-DJA` = Traum + Daniel J. Albregts. `ART-MDC` = Traum + Maximiliano D. Couvillier III.

The full case list is the union of every caption containing the judge's three-letter code, regardless of magistrate pairing.

### 5. Document gaps in the report

Note in the methodology section of the final report:

- The total case count from PACER.
- The breakdown by magistrate pairing (e.g., "Of 700 ART cases, 693 are ART-CLB Reno-docket cases and 7 are ART-DJA Las Vegas-docket cases").
- Any case the user knows the judge handled that does not appear (a reassignment that PACER's Court Search may have missed).

## Cost notes

- PACER Court Search results are billed at $0.10 per page (capped at $3.00 per single search).
- PDF export of the results is similarly billed.
- Pulling individual dockets to fill in Lexis gaps is $0.10/page capped at $3/docket. Discuss the budget with the user before pulling more than a handful of dockets.

## Limitations of PACER Court Search

- Sealed cases are excluded from public Court Search results.
- Some courts' older cases predate the electronic-filing era and may not appear.
- Reassignments documented only by docket text (rather than caption update) can be missed if the caption was never updated.
- The **assigned-judge** field reflects the current assignment as of the search; historical assignments may not be reflected if the case has since been reassigned.

These are real but typically modest gaps. A reasonable Court Search captures the overwhelming majority of any sitting judge's caseload.
