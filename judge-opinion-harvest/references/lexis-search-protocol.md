# Lexis+ Search Protocol for Judge Opinion Harvesting

## Search syntax

Lexis+ supports a `judge(<lastname>)` field operator that filters case results to opinions where the named judge appears in the judge field. Combine with topic terms using `AND`, `OR`, and standard Lexis connectors.

**Examples**

- Full harvest: `judge(traum)`
- Topic-scoped (motions for reconsideration and motions to reopen discovery): `judge(traum) AND (reconsider OR "reopen discovery")`
- Topic-scoped (summary judgment): `judge(traum) AND ("summary judgment" /s grant OR den!)`
- Topic-scoped (qualified immunity): `judge(traum) AND "qualified immunity"`

A "Did you mean" line for `judge(trauma)` may appear in results — Lexis offers it as a typo correction. Ignore it; the actual search runs against `traum`. Verify each result returned actually shows the judge's name in the snippet.

## Workflow in Chrome

Use the `research-assistant` skill's prerequisites: the user must already be logged into Lexis+ in Chrome.

### 1. Open Legal Research

Navigate to the Lexis+ Legal Research page. From Protege, click **Switch product** in the bottom-left sidebar, then click **Legal Research**.

If the URL `https://plus.lexis.com/zhome/` (or similar) does not load directly, use the Lexis homepage and navigate to Legal Research from the top-level product picker.

### 2. Enter the search

In the search bar, type the query (e.g., `judge(traum) AND (reconsider OR "reopen discovery")`) and press the red search button.

If results appear under the wrong content type, set the **All Content** dropdown to **Cases** and the **All Jurisdictions** dropdown to the relevant federal district court.

### 3. Maximize page size

Lexis defaults to 10 results per page. Click the **50 results per page** button in the pagination toolbar. This makes the rest of the workflow far faster.

### 4. Extract structured data per page (Chrome JS recipe)

Run this JavaScript via the browser tools to build a structured array on `window.__detail`:

```javascript
const t = document.body.innerText;
const re = /Quick View\s*\n(\d+)\s*\n([^\n]+?)\nUnited States District Court for the District of [^\s]+\s+(\d{1,2}\s+\w{3}\s+\d{4})\s+(\d{4}\s+U\.S\.\s+Dist\.\s+LEXIS\s+\d+)\s+U\.S\.\s+Federal\s*([\s\S]*?)(?=Quick View|\bSign Out|\bCookie|$)/g;
window.__detail = [];
let m;
while ((m = re.exec(t)) !== null) {
  window.__detail.push({
    rank: m[1],
    name: m[2].trim(),
    date: m[3],
    cite: m[4],
    excerpt: m[5].trim().slice(0, 1500)
  });
}
window.__detail.length;
```

Adapt the `District of [^\s]+` portion of the regex to the relevant district (e.g., `District of Nevada`, `Southern District of California`).

### 5. Categorize each result

Run a second pass to tag motion type and ruling indicator:

```javascript
window.__cat = window.__detail.map(d => {
  const e = d.excerpt.toLowerCase();
  const recon  = /reconsider|59-1|59\(e\)|60\(b\)/.test(e);
  const reopen = /reopen discovery|reopen.{0,5}discov/.test(e);
  const granted = /\bgrants? \b|\bgranted\b/.test(e);
  const denied  = /\bdenies\b|\bdenied\b/.test(e);
  return {
    rank: d.rank, name: d.name, date: d.date, cite: d.cite,
    type: (recon && reopen) ? 'BOTH' : (recon ? 'RECON' : (reopen ? 'REOPEN' : 'OTHER')),
    ruling: granted && denied ? 'PART' : (granted ? 'GRANT' : (denied ? 'DENY' : '?'))
  };
});
window.__cat.length;
```

Adapt the type and ruling regexes to whatever motion/topic the user requested.

### 6. Extract load-bearing sentences

The full excerpt from each result can be 1,000–1,500 characters. Trim to the sentences containing the standard or the disposition:

```javascript
window.__loadbearing = window.__detail.map(d => {
  const sentences = d.excerpt.split(/(?<=[.!?])\s+|\.\.\.\s*/).filter(s => s.length > 10);
  const keep = sentences
    .filter(s => /grants?|grant\s|denies?|denied|deny|granted|reconsider|reopen|59-1|59\(e\)|60\(b\)|6\(b\)|16\(b\)|good cause|standard|new evidence|clear error|manifest/.test(s))
    .slice(0, 3);
  return { ...d, summary: keep.join(' | ').slice(0, 400) };
});
```

### 7. Paginate

Click **Go to page 2** in the pagination toolbar (button label `Go to page N`). Repeat steps 4–6 for each page. Save each page's data to a numbered global (`window.__cat1`, `window.__cat2`, etc.) and combine at the end.

### 8. Console output limit

Each Chrome JS tool call returns at most ~1,100 characters of output. Plan extractions accordingly:

- Per call, request 2–3 entries' worth of pipe-delimited data (rank|name|date|cite|type|ruling|summary).
- For full datasets larger than ~30 entries, use `browser_batch` to stack 3 JS calls into a single round trip and walk through the array in slices.
- The full data structure remains in browser memory; the limit only affects what comes back per call.

### 9. Optional: download a JSON dump

To get a complete dump in one shot, trigger a download:

```javascript
const blob = new Blob([JSON.stringify(window.__final, null, 2)], { type: 'application/json' });
const url = URL.createObjectURL(blob);
const a = document.createElement('a');
a.href = url;
a.download = 'judge-opinion-harvest.json';
document.body.appendChild(a);
a.click();
document.body.removeChild(a);
URL.revokeObjectURL(url);
```

The file lands in the user's macOS Downloads folder. Note that Cowork's Linux sandbox does not see Downloads; the user can move the file into the working folder if needed.

## Categorization heuristic notes

The regex-based categorization is intentionally conservative. It tags by visible keywords in the search snippet, so:

- A snippet that quotes a standard but does not disclose the disposition will be flagged with the type but with `ruling: '?'`. Do not promote `'?'` to a granted/denied label; mark it as `—` in the report.
- A snippet that says "the Court grants in part and denies in part" will be flagged `PART`.
- A snippet that contains both `grants` and `denies` for unrelated reasons (e.g., "the Court grants the motion to seal but denies the motion to reconsider") may be over-tagged as `PART` — verify by reading the order before relying on the tag.

The categorization is meant to be a triage tool, not a substitute for reading the order.

## Cost note

Lexis+ usage falls under the firm's subscription. Unlike PACER, there is no per-search charge. Run as many refining searches as needed.
