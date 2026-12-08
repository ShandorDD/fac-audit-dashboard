# Federal Audit Clearinghouse — Department of State Audit Review

**Live page:** <https://shandordd.github.io/fac-audit-dashboard/>

An independent review of the audits the U.S. Department of State (and its
grantees) files with the Federal Audit Clearinghouse (FAC), fiscal years
2025–2026. This is **not an official Department of State product**.

---

## 1. What this site is

This is an **independent analytical review** of publicly filed federal Single
Audit reports. It answers a narrow, verifiable question:

> *For every Single Audit that the Department of State (or a State Department
> grantee) filed with the Federal Audit Clearinghouse, what did the auditors
> actually report — and in which of those audits does the Department itself
> owe a management decision?*

Everything on the page is derived from the Clearinghouse's own public API and
bulk exports. Every finding is shown with the **auditors' verbatim language**
and the **auditee's own corrective action plan**, side by side with an
independent severity and relevance assessment. No finding is summarised,
rewritten, or paraphrased away.

### Scale of the current corpus

| Measure | Count |
|---|---|
| Audits reviewed | 548 |
| Fiscal years | 2025 (540 audits), 2026 (8 audits) |
| Distinct findings | 924 (de-duplicated from 38,359 raw API rows) |
| Auditees with State-line findings | 35 distinct organisations |
| Audits carrying State-line findings | 36 |
| Distinct DoS assistance listings | 73 (1,097 award rows) |

The auditee footprint is concentrated where one would expect: **DC (74
audits), New York (64), California (38), Virginia (30), Massachusetts (26)**,
followed by Pennsylvania, Ohio and Illinois.

---

## 2. How the site works

### 2.1 The data pipeline

The site is **generated, never hand-edited**. A local pipeline assembles it in
six stages, and a verifier independently recomputes every number that appears
on the page from the source JSON. If any figure disagrees, the build fails and
nothing is published.

```
discover → download → extract → local-LLM review → enrich → rebuild → verify → publish
```

1. **Discover.** Query the FAC API for every audit whose awarding agency prefix
   is `19` (Department of State) that is not yet in the reviewed set.
2. **Download.** Fetch each new audit's PDF from `app.fac.gov` and check the
   magic bytes before trusting it.
3. **Extract.** Pull the Schedule of Findings and Questioned Costs out of the
   PDF, section-aware, so a finding is never split across a page boundary.
4. **Review.** A **local language model** scores each finding for severity and
   State-award relevance. Nothing leaves the machine; no cloud provider sees a
   single document.
5. **Enrich.** Pull the verbatim finding text and the corrective action plans
   from the API, plus the full federal award table for every report.
6. **Rebuild, verify, publish.** Regenerate the page, recompute every number
   against the source, then push.

### 2.2 Why the numbers are computed, not asserted

Three design decisions do most of the work here:

**The State line is computed from the award table, never inferred.** A finding
is a "State-line finding" when the award it references carries a Department of
State assistance listing (prefix `19`). It is never guessed from a program
name or from a model's reading of the text.

**Findings are de-duplicated before counting.** The FAC API returns one row
per *(finding, award)* pair — a single finding touching 40 awards arrives as 40
rows. The 924 distinct findings behind the page are the de-duplicated
population; the 38,359 raw rows are what the API actually hands over.

**Direct versus pass-through is decided per finding, not per award row.** This
is the subtle one. A State's obligation depends on whether the Department was
the *direct* awarding agency for the award the finding sits on. The
`is_direct` flag on an award row is **not** a reliable proxy — measured on the
Department's own audits, 19.9% of direct rows carry a Federal award number
and only 0.1% of non-direct rows do, so the flag and the identifier agree
far too closely to be used as the deciding evidence. The classification is
therefore made against a hand-verified ground truth of all 57 State-line
findings, and it is reconciled against the award rows rather than inferred
from them.

### 2.3 The management-decision toggle

Under **2 CFR 200.521**, a management decision letter is owed for certain
findings — but only by the entity that was the *direct* awarding agency for
the underlying award. A finding sitting on a subaward-only line is the
pass-through entity's decision, not the Department's.

The **"DoS owes MDL (direct)"** filter therefore applies that test strictly, and
is deliberately *stricter* than the general "State-award findings" filter:

| Population | Orgs | Audits | Findings |
|---|---|---|---|
| Any State-line finding | 35 | 36 | 57 |
| **Direct award only (MDL owed)** | **24** | **24** | **38** |

Of the 57 State-line findings: **29** sit on direct awards only, **19** on
subaward lines only, and **9** touch both.

**A note on what this count is.** It names the *obligation* population — the
audits where the Department owes a decision. It does **not** track whether a
decision letter was actually issued. The site says so on its face, in a scope
note beneath the tiles.

### 2.3a USAID and assistance listing 98.001

The corpus is a State audit corpus, but USAID money is inside it. Assistance
listing **98.001** (USAID Development Assistance) carries agency prefix `98`,
and **191** of the 548 audits hold at least one prefix-`98` award line
(**181** of them with a 98.001 line specifically).

Because a single audit can hold both State and USAID money, the site computes
the two management-decision populations **separately and then crosses them**,
rather than merging them into one number:

| Population | Orgs | Audits | Findings |
|---|---|---|---|
| DoS-direct (State owes MDL) | 24 | 24 | 38 |
| USAID-direct (USAID owes MDL) | 14 | 14 | 29 |
| **Both agencies, same finding** | 6 | 6 | 11 |
| DoS-only | 19 | 19 | 27 |
| USAID-only | 10 | 10 | 18 |
| **Union** | 32 | 32 | 56 |

Two rules keep the cross-tab honest:

1. **Directness is per agency.** A finding is direct for DoS only if it
   touches a direct *State* line, and direct for USAID only if it touches a
   direct *98.001* line. A pass-through-only line creates no agency
   obligation for that agency.
2. **The populations overlap and the page discloses it.** The "both" row is
   *one finding carrying two obligations*, not two findings. DoS-direct +
   USAID-direct = union + both, checked on every build at all three units.

Of the 36 findings touching a 98.001 award line, **13** sit on direct 98.001
lines only, **7** on subaward lines only, and **16** touch both.

**One label, two units.** The "USAID-only" figure above is a **finding-level**
class: 18 findings, sitting in 10 audits. The **USAID-only MDL button** is
**audit-level** and shows **8** audits. They differ by exactly two audits
(`2025-06-GSAFAC-0000407156`, `2025-06-GSAFAC-0000410163`), which each hold
USAID-only findings *and* separate DoS-direct findings — so USAID owes a
decision there, but DoS owes one too, and the audit is not USAID's alone.
The page keeps the two units apart rather than reconciling them into one
number.

### 2.4 The award drill-down

Every finding lists the federal awards it references, with the assistance
listing number and program name from the award record. The identifying value
is labelled according to **what it provably is**:

- **`FAIN`** — matches a Federal Award Number grammar. State awards follow
  `S | bureau-or-post-code | fiscal year | GR-or-CA | counter` (e.g.
  `SLMAQM19GR0002`); generic Federal awards are assistance-listing-shaped
  (`84.063P`, `97.049`).
- **`FAIN State · bureau LMAQM · FY2019 · grant · #002`** — a State FAIN that
  *decodes*. The hyphens are optional at every separator, so
  `SLMAQM19GR0002`, `S-AQM-14-GR-067` and `S-LMAQM-19-GR-0002` all decode.
  A value that does not decode is never forced into this shape; it keeps
  the plain `FAIN` label below.
- **`subaward id`** — equals the auditee's *own* subaward identifier, joined
  from the Clearinghouse's pass-through table.
- **`award number`** — neither of the above; an internal code, a procurement
  number, or free text. The page does not claim it is a Federal award number.
- **`award number: none reported`** — nothing was filed.

This distinction matters: labelling a pass-through reference as a "Federal
award number" would misrepresent the audit record to every reader. The
Clearinghouse's `federal_awards` table carries **no dedicated FAIN column at
all** — its single identifier field mixes Federal award numbers, agency codes
and free text, sometimes several at once — so the label is established by
joining the pass-through table and applying the grammar, never assumed.

Because that identifier field is mixed, the grammar alone is not enough to
call something a FAIN. A Federal award number written without its dot
(`84063P`) is accepted only when it **agrees with the assistance listing
number recorded on the same award row** (`84.063`). Numbers that merely
resemble a FAIN but belong to something else — an internal award number, a
procurement reference, another agency's award number — are labelled `award
number`, which is what they are. On the Department's own audits this test
removes the large majority of what a shape-only rule would have called a
FAIN.

### 2.5 What the reader can do

- **Filter** by severity, by finding type, by material weakness, by State-line
  exposure, and by the management-decision population — eight filter buttons
  plus three dropdowns (fiscal year, State, sort order) and a free-text
  search box, twelve controls in all.
- **Expand** any card to the full finding: the auditors' verbatim language,
  the corrective action plan, and every referenced award.
- **Check for new audits** straight from the browser. The button queries the
  FAC API from the visitor's own connection, using the public demo key, and
  badges anything filed since the page was built. It costs four requests per
  check; the full text loads only when a card is expanded, and results are
  cached locally. The Clearinghouse rate-limits the demo key to roughly ten
  requests per hour per IP address, and the page says so plainly rather than
  failing silently.
- **Read the audit PDF itself.** The site ships zero documents — 548 links go
  out to `app.fac.gov` — so nothing is duplicated and the reader always sees
  the authoritative copy.

---

## 3. Data provenance

**Public FAC data, and nothing else.** No document on this page came from a
local disk, a network share, or a private repository.

| Endpoint | What it provides |
|---|---|
| `federal_awards` | Which audits exist; fiscal year; acceptance date; awarding agency (prefix `19` = Department of State); each award's identifier as filed, assistance listing number and program name |
| `general` | Auditee name, state, fiscal year, amounts, opinion |
| `findings` | Per-finding flags: material weakness, significant deficiency, questioned cost, repeat finding, modified opinion |
| `findings_text` | The finding language exactly as the auditors wrote it |
| `corrective_action_plans` | The auditee's own response and planned action |
| `passthrough` | The auditee's own subaward identifiers — used to prove which references are pass-through IDs rather than Federal award numbers |

The direct-versus-pass-through ground truth was built from **official FAC bulk
exports** (general, federal awards, findings, passthrough) via a separate
fetch route. Both routes reconcile exactly: 924 findings, 57 State-line, 35
organisations, zero divergence.

**One honest caveat on the award labels.** The pass-through join is
authoritative but it does not apply to every row: 57,574 of the 120,588
award rows carry a joined subaward identifier, and on 15,173 of them that
identifier matches the filed value exactly — which is what proves the
reference is a subaward id rather than a Federal award number. The rest
are labelled `award number`, the honest fallback, rather than being
promoted to `FAIN` on a guess. `is_direct` is deliberately *not* used to
label anything.

Note that the Clearinghouse's own `is_passthrough_award` flag does **not**
mark the rows that carry subaward identifiers — the two barely overlap, and
the flag was not used to decide any label.

---

## 4. Verification and failure behaviour

The build is gated by a verifier that recomputes every published number from
the source JSON and compares it against what the page says. It currently
checks, among other things: the header counts; the MDL population's
subset relationship to the State-line population; that the MDL findings equal
direct-only plus both; that every award reference resolves to a real award
row; that no award is mislabelled; that the page carries its scope note; and
that no document or private API key is embedded.

**Failures are meant to be loud.** The nightly refresh refuses to publish if
the verifier fails or if the classification ground truth is unreadable. It
distinguishes *"nothing new was filed"* (a successful no-op) from *"I could
not check"* — the latter exits non-zero and says so, because a run that could
not reach the API must never be reported as a clean bill of health.

---

## 5. Nightly refresh

A scheduled job runs at **04:00** and performs the full pipeline above,
publishing only when something changed and only after the verifier passes. The
FAC API allows 1,000 requests per hour; the pipeline waits out the quota
window rather than aborting, and a partial run never overwrites good data with
nothing.

---

## 6. Files

```
index.html               the page (generated — do not edit)
assets/fonts.css         self-hosted EB Garamond + Open Sans
assets/fac-check.css     styling for the check button and new-audit cards
assets/fac-check.js      the client-side "check for new audits" logic
assets/dos-seal.png      the Department of State seal
assets/dos-seal-flat.png flat variant of the seal
assets/dos-lockup.png    horizontal seal + wordmark lockup
assets/us-flag.png       the US flag
assets/dos-magnifier.png the seal under a magnifying glass — independent review
```

The page ships **no documents** and **no API key**. The "check for new audits"
button uses a public demo key held in the client-side script; the private key
never leaves the build machine.

---

## 7. Source

Federal Audit Clearinghouse — <https://fac.gov>
Brand reference — <https://brand.state.gov/document/558258#/-/visual-styles>
