---
name: judge-opinion-harvest
description: Builds a comprehensive corpus of a judge's opinions by combining the PACER Court Search case-caption list (offline ground truth, filtered by the judge's three-letter caption code, e.g. ART = Anne R. Traum) with Lexis+ judge-filtered searches of the judge's published rulings. Produces a structured Markdown report with every Lexis-indexed opinion, the standards the judge invokes, dispositions, and pattern observations — feeds create-ai-judge or supports advocacy strategy. MANDATORY TRIGGERS — use this skill whenever the user asks to harvest, collect, compile, or pull all of a judge's opinions; names a judge and wants a record, profile, corpus, or dataset of their rulings ("find every order Judge X has written," "build a corpus of Judge Y," "what has Judge Z decided on Topic"); wants to identify cases by judge case-caption initials; or references PACER Court Search or Lexis judge() searches. Pair with create-ai-judge.
---

# Judge Opinion Harvest

## Purpose

Compile a comprehensive corpus of a single judge's opinions and orders. The skill bridges two complementary sources:

- **PACER Court Search PDF** — the authoritative case list for any U.S. federal court, filterable by date range. Used to identify every case the judge has presided over, by recognizing the judge's three-letter case-caption code in the captions (e.g., `3:24-cv-01234-ART-CLB` ⇒ Anne R. Traum). This is the offline ground truth and catches reassignments and non-magistrate-paired captions.
- **Lexis+ Legal Research** — the searchable text database. Used to pull the full record of opinions the judge has authored, optionally filtered by topic (e.g., reconsideration, summary judgment, qualified immunity).

Neither source alone is complete: PACER tells you *which* cases the judge has touched but not what the orders say; Lexis tells you what the orders say but only for the subset Lexis has indexed. Combined, they produce a defensible, cited corpus.

## When to use

Use this skill when the user wants to gather, profile, or analyze the opinions of a specific judge — whether for advocacy preparation, judicial profiling, building a custom AI-judge skill via `create-ai-judge`, or any task that requires a comprehensive cross-section of one judge's record. If the user just needs to look up one or two cases, use `research-assistant` instead.

The skill is modal — at the start of a run, ask the user whether they want a **full harvest** (every Lexis-indexed opinion the judge has authored) or a **topic-scoped harvest** (orders matching a specific motion type, doctrine, or keyword). Both modes share the same workflow; the only difference is the Lexis query and the report's framing.

## Critical structural finding (read before starting)

Most district CM/ECF systems (including D. Nev.) **do not expose a judge filter** anywhere in their reports — not Written Opinions, not Civil Cases, not Docket Activity, not iquery. Do not waste time clicking through CM/ECF reports looking for one. The judge-filterable tools are:

1. **PACER Court Search at `pcl.uscourts.gov`** — case-list level, judge-filterable, exports a PDF.
2. **Lexis+ Legal Research** — opinion-text level, searchable with `judge(<lastname>)`.

That's it. Plan the workflow accordingly.

## Workflow

### Step 1 — Identify the judge and the three-letter code

Confirm with the user:

1. The judge's full name and court (e.g., "U.S. District Judge Anne R. Traum, D. Nev.").
2. The judge's three-letter case-caption initials (e.g., `ART`). These are the initials federal courts use in case captions to identify the assigned district judge. They are typically the judge's initials but verify by examining one case caption — captions look like `3:24-cv-01234-ART-CLB` where `ART` is the district judge and `CLB` is the magistrate.
3. The date the judge took the bench. This becomes the start of the date range. If the user doesn't know it, search publicly.
4. Whether the user wants a **full harvest** or a **topic-scoped harvest**. If topic-scoped, capture the topic phrase the user wants to filter on (e.g., "motions for reconsideration and motions to reopen discovery").

### Step 2 — Build the case list from PACER Court Search

PACER Court Search is the only judge-filterable case list. The user runs the export; the skill reads the PDF.

Detailed steps are in `references/pacer-court-search.md`. Summary:

1. Have the user log into `pcl.uscourts.gov` and run a Court Search filtered by court, judge, and date range (appointment date to today).
2. Have the user export the result list to PDF.
3. Read the PDF (use the `pdf` skill if needed) and extract every case caption.
4. Filter for captions containing the judge's three-letter code. This is the master case list.
5. Note that PACER Court Search may not capture every reassignment edge case; flag that limitation in the final report.

If the user already has a current case list from a prior run, ask whether to refresh or use the existing list.

### Step 3 — Run the Lexis judge-filtered search

Detailed steps and extraction recipe are in `references/lexis-search-protocol.md`. Summary:

1. Open Lexis+ Legal Research in Chrome (use the `research-assistant` skill's prerequisites — user must already be logged in).
2. Run the search:
   - **Full harvest:** `judge(<lastname>)` filtered to the relevant jurisdiction and date range.
   - **Topic-scoped:** `judge(<lastname>) AND (<topic terms>)` — for example, `judge(traum) AND (reconsider OR "reopen discovery")`.
3. Set the page size to 50 results per page (the highest available).
4. For each page of results, run the extraction JavaScript described in the references. It returns rank, case name, decision date, Lexis citation, and a snippet excerpt for each result.
5. Categorize each result by motion type / topic and ruling indicator (granted, denied, granted-in-part, or "—" if the snippet doesn't disclose the disposition). Be conservative: if the snippet does not unambiguously show the ruling, mark it "—" rather than guess.
6. Iterate through all pages until the entire result set is captured.

The Chrome JS console output is capped at roughly 1,100 characters per call. Use the chunked-extraction recipe in the references to work around this.

### Step 4 — Cross-reference and gap analysis

Compare the PACER case list with the Lexis result list:

- **Cases present in PACER but not in Lexis** are matters where Lexis has not indexed any written orders. Note these as "PACER-only" — they may have only docket-text minute orders, sealed orders, or orders the judge did not designate for publication. Counsel may need PACER docket review for substantive treatment.
- **Cases present in Lexis but not in PACER's caption-code list** are typically reassignments or matters where the judge authored an order without being the originally assigned district judge. Flag these.

This gap analysis is one of the highest-value parts of the report — it tells the user where the dataset is incomplete and what to verify on PACER directly if a particular case matters.

### Step 5 — Produce the Markdown report

Use the format in `references/output-format.md`. The required sections are:

1. **Header** — judge name, court, date range, source query, run date, total result counts.
2. **Standards repeatedly cited** — the local rules, FRCP provisions, and circuit authorities the judge invokes most often, each with cross-references to the orders that cite them.
3. **Tabular index** — chronological table of every order with case name, date, Lexis citation, motion type, and ruling indicator.
4. **Detailed entries** — one entry per order, organized by ruling (granted / partial / denied / disposition unclear), with the legal standard cited and the load-bearing reasoning sentences from the snippet.
5. **Pattern observations (preliminary)** — the judge's apparent tendencies, framed as preliminary because they are snippet-derived.
6. **Methodology, limitations, and open items** — query syntax, coverage caveats, the CM/ECF-judge-filter limitation, the PACER-Lexis gap analysis, and recommended follow-ups.

Save the report to the working folder as `<judge-lastname>-opinion-harvest.md`.

## Verification and ethical guardrails

- Every case caption, citation, date, and Lexis identifier must come from a source the user or the skill actually retrieved. Never fabricate a citation, ECF number, or holding. If a fact is not in the snippet, the PDF, or a confirmed open document, omit it or mark it "verify."
- The "ruling" column is conservative by design. If the snippet does not disclose the disposition, mark it "—" and let the user confirm by reading the order.
- Pattern observations are explicitly preliminary. Cue the user that any pattern claim derived from snippets needs full-text verification before being relied on in a brief.
- Remind the user at the end: "Each entry below remains subject to attorney verification of the underlying order." This is non-negotiable for a deliverable that may inform a court filing.

## Output handoff

If the user plans to feed this into `create-ai-judge`, save the file in a location create-ai-judge can read. The two skills are designed to be paired: this one produces the corpus, create-ai-judge converts it into an installable judicial-profile skill (e.g., `ask-judge-<lastname>`).

## Limitations

- **Lexis coverage is incomplete.** Some unpublished orders, sealed matters, and minute orders never make it into Lexis. The PACER case list catches them in name only; their substance requires direct PACER docket review.
- **CM/ECF cannot filter by judge.** Confirmed across D. Nev.'s Written Opinions, Civil Cases, Docket Activity, and iquery reports. PACER Court Search is the only judge-filterable case-list tool at the public level.
- **PACER fees apply if you go beyond the case list.** The Court Search export PDF is inexpensive (capped at $3 per report). Pulling individual dockets to fill in Lexis gaps is $0.10 per page (capped at $3 per docket). Always discuss the cost envelope with the user before pulling many dockets.
- **Three-letter codes are not always unique.** Two judges in the same court can share initials (rare but possible). Verify the code by sampling a known case caption.

## Reference files

- `references/pacer-court-search.md` — Step-by-step PACER Court Search procedure and PDF parsing.
- `references/lexis-search-protocol.md` — Lexis search syntax, pagination, the Chrome-JS extraction recipe with the 50-per-page workaround, the snippet-output character limit, and the categorization heuristic.
- `references/output-format.md` — The Markdown report template, including the chronological table format, the detailed-entry format, and the methodology section.
