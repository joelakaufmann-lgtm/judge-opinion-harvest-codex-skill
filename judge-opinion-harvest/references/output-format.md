# Output Format — Markdown Report Template

The harvest report follows this structure. Save as `<judge-lastname>-opinion-harvest.md` in the user's working folder.

## Template

````markdown
# [Judge Full Name] — Opinion Harvest

**Source query:** Lexis+ Legal Research, `<query>`, run [date].
**Universe:** [N] published orders authored by [Judge Title and Name] ([court]).
**Coverage period:** [appointment date] through [search date].
**PACER case list:** [M] cases identified by Court Search filtered to judge surname, exported as PDF; [P] additional cases identified by three-letter case-caption code (`<CODE>`).
**Captured fields:** Case caption, decision date, Lexis citation, motion type, ruling indicator, legal standard cited, load-bearing reasoning sentences.

> **Verification note.** Each entry below is keyed to a Lexis citation and date that the attorney must independently confirm. The "ruling" column is a conservative inference from the search-result snippet only — not a substitute for reading the underlying order. Where the snippet does not disclose the disposition, the column is marked "—".

## 1. Standards [Judge Lastname] Repeatedly Cites

[Bullet list of the local rules, FRCP provisions, and circuit authorities the judge invokes most often, with cross-references to the orders that cite them. Two to four sentences each.]

- **Local Rule 59-1(a)** (D. Nev.): "[verbatim quote]." Cited in [#X], [#Y], ...
- **FRCP 59(e)**: cited as the procedural vehicle in [#X].
- ...

## 2. Tabular Index of All [N] Orders (chronological)

| # | Case | Date | Lexis Cite | Type | Ruling |
|---|------|------|------------|------|--------|
| [rank] | [Case] | [date] | [cite] | [RECON/REOPEN/etc.] | [GRANT/DENY/PART/—] |
| ... | ... | ... | ... | ... | ... |

> Numbers in column 1 are the original Lexis relevance ranks.

## 3. Detailed Entries

Organize by ruling: granted, partial, denied, disposition-not-disclosed. Within each ruling section, sort chronologically.

### Motions [Topic] — Granted

**[#rank]. [Case]**, [cite] ([court] [date]) — [TYPE] — granted.
*Standard:* [the local rule, FRCP provision, or circuit authority cited].
*Reasoning (snippet):* [the load-bearing sentences from the snippet].

### Motions [Topic] — Granted in Part / Denied in Part

(Same format.)

### Motions [Topic] — Denied

(Same format.)

### Motions [Topic] — Disposition Not Disclosed in Snippet

[Bulleted list. For each, give the case, cite, and what the snippet *did* tell us — typically the standard cited and the procedural posture. Make clear that disposition requires reading the order.]

## 4. Pattern Observations (Preliminary)

[Two to six numbered observations about the judge's apparent tendencies. Examples:]

1. **Strong preference for [the LR 59-1(a) / inherent-power articulation]** rather than [Rule 59(e) framing] in pure interlocutory cases.
2. **Heightened skepticism of pro se [reconsideration motions] that re-argue prior rulings.**
3. ...

> Each observation is **preliminary** — derived from search snippets only. Confirm by reading the underlying orders before relying on any pattern claim in a brief or strategy memo.

## 5. PACER vs Lexis Gap Analysis

- **PACER cases without Lexis-indexed orders:** [N] cases. List representative samples; note that these matters likely have only docket-text minute orders, sealed orders, or orders the judge did not designate for publication.
- **Lexis-indexed orders without matching PACER caption-code entry:** [M] cases. List them — these are typically reassignments or matters where the judge authored an order without being the originally assigned district judge.

## 6. Methodology, Limitations, and Open Items

**Methodology.**
1. PACER Court Search filtered by court, judge surname, and date range; exported PDF; parsed and filtered for the three-letter case-caption code `<CODE>`.
2. Lexis+ Legal Research search: `<query>`. All [N] results were from [court] and showed [Judge Lastname] as the authoring judge.
3. Each result was extracted with rank, case caption, decision date, Lexis citation, and snippet excerpt.
4. Snippets were tagged for motion type and disposition. Load-bearing sentences (those containing standards-of-decision or disposition language) were preserved as the reasoning summary.

**Limitations.**
- **Disposition column is conservative.** Where the snippet did not unambiguously disclose granted/denied, the column shows "—" rather than guess.
- **Snippet-level evidence only.** This report is built from the 1–3 sentence excerpts Lexis returns in search results. It is not a substitute for reading the underlying orders.
- **Lexis indexing scope.** Some unpublished orders may not have been indexed by Lexis. Cross-checking against the PACER case list is recommended for matters where completeness matters.
- **CMECF judge-filter limitation.** [Court]'s NextGen CM/ECF reports do **not** expose a judge-name filter; PACER Court Search and Lexis are the only judge-filterable tools.
- **PACER caption-code coverage.** The three-letter code list catches cases assigned at filing but may miss reassignments where the caption was not updated.

**Open items recommended for follow-up.**
1. Pull the full text of the most strategically important orders for the firm's current matters and integrate into the relevant judge-profile skill (e.g., `ask-judge-<lastname>`).
2. Verify the disposition of the orders marked "—" in the table by opening each on Lexis or PACER.
3. Build a "common citations" table mapping each [LR / FRCP / circuit] citation to the orders where the judge applied it, for use as authority in motions before the court.
4. If the user is creating an AI-judge skill, hand this file to `create-ai-judge` for skill scaffolding.
````

## Style notes

- Use the en dash (`—`) for "disposition not disclosed."
- Quote local rules verbatim where the judge habitually quotes them — this captures her preferred articulation, which is more useful in advocacy than a paraphrase.
- Cross-reference orders by their Lexis relevance rank in `#N` form, not by re-naming. This keeps the document compact.
- Always include the verification note at the top and the limitations section at the bottom. They are non-optional.
- Save the file as Markdown (`.md`) — the report is consumed by humans and other skills, not by a renderer that needs HTML or DOCX.
