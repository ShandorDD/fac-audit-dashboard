# Federal Audit Clearinghouse — Department of State Audit Review

**Live page:** <https://shandordd.github.io/fac-audit-dashboard/>

An independent review of the audits the Department of State (and its grantees)
files with the Federal Audit Clearinghouse (FAC), fiscal years 2025–2026.
This is **not an official Department of State product**.

---

## What is on the page

| Tile | Meaning |
|---|---|
| Audits reviewed | Department-of-State Single Audits pulled from the FAC API and reviewed locally |
| Distinct findings | De-duplicated findings (the raw API expands one finding into one row per award) |
| State-line findings | Findings whose award line is a Department of State award (`federal_agency_prefix = 19`) |
| Orgs w/ State findings | Distinct auditees carrying at least one State-line finding |
| Audits w/ State findings | Reports carrying at least one State-line finding |
| Direct vs pass-through | Whether the State is the direct awarding agency or the money passed through another entity |
| Orgs owed an MDL (direct) | Distinct auditees carrying at least one finding on a **direct** State award line — the audits where the Department, not the pass-through entity, owes a management decision (2 CFR 200.521) |

Every card carries the **verbatim finding language** and the auditee's **own
corrective action plan**, pulled from the FAC API — not summarised or rewritten.

### "DoS owes MDL (direct)" toggle

The toolbar has a **DoS owes MDL (direct)** button that filters the audits down
to that management-decision population. It is deliberately **stricter** than
the "State-award findings" button: a finding on a subaward-only line is the
pass-through entity's decision, not the Department's, so those audits are
excluded.

The tile and the button count the **obligation**, not the outcome. This page
does not track whether a management decision letter was actually issued — it
identifies the audits where the Department owes a decision.

### Award numbers in the drill-downs

Each finding's **Federal awards referenced** list shows, for every award:

```
FAIN 84.063P · 84.063 Federal Pell Grant Program
FAIN State · bureau LMAQM · FY2019 · grant · #002 · 19.501 Public Diplomacy Programs
subaward id HOME-ARP-TBRA-UVUCARE-2023 · 14.239 COVID-19 Home Investment Partnerships Program
award number DRI · 19.501 Public Diplomacy Programs
```

Each line states **what the identifier actually is**, and the label is
*proven* rather than guessed:

- **`FAIN`** — the value matches a Federal Award Number grammar. For State
  awards that grammar is `S | bureau-or-post-code | 2-digit fiscal year |
  GR-or-CA | counter` (for example `SLMAQM19GR0002`); generic Federal awards
  are assistance-listing-shaped (`84.063P`, `97.049`). A Federal award
  number written without its dot (`84063P`) counts only when it agrees with
  the assistance listing number on the same award row (`84.063`), so an
  internal code that merely resembles a FAIN is not promoted to one.
- **`FAIN State · …`** — a State FAIN that carries structure we can state
  plainly: which bureau, which fiscal year, grant or cooperative agreement,
  and which counter. E.g. `SLMAQM19GR0002` renders as
  `State · bureau LMAQM · FY2019 · grant · #002`. The hyphens are optional at
  every separator, so `SLMAQM19GR0002`, `SLMAQM19GR002` and
  `S-LMAQM-19-GR-0002` are the same award. A State FAIN we cannot decode
  keeps the plain `FAIN` label with the identifier as filed.
- **`subaward id`** — the value equals the auditee's *own* subaward
  identifier, joined from the Clearinghouse's pass-through table. It is a
  pass-through reference, not a Federal award number.
- **`award number`** — the value is neither of the above. It may be an
  internal code, a procurement number, or free text, so the page does not
  claim it is a Federal award number.
- **`award number: none reported`** — the auditee filed no identifier at all.

The assistance listing number is the agency prefix plus the award extension
(`19.501`); the program name comes from the award record. Lists longer than 12
awards collapse behind a **show all** toggle, and identical awards are grouped
with a count so a list of 1,187 awards stays readable without hiding the
total.

## "Check for new audits" button

The Clearinghouse is updated weekly, so the page can drift behind the source.
The button asks the FAC API — **from your own browser** — for Department of
State audits filed since this page was built, and shows anything that is not
yet in the reviewed set.

How it behaves:

- **4 API calls per check** (discovery, metadata, State award lines, finding
  flags). The full finding text and the corrective action plan load **only when
  you expand a card**.
- Results are **cached in your browser**, so a second check costs nothing and
  a re-expanded card never re-fetches.
- It uses the public `DEMO_KEY`, which the Clearinghouse rate-limits to about
  **10 requests per hour per IP address**. If you hit that ceiling the page
  says so plainly and tries nothing further.
- A new audit is shown with a **"New"** badge and the note *pending local
  review* — it has API facts but no language-model review yet. The nightly
  refresh folds it into the reviewed set.

## Data sources

Everything comes from the public FAC API (`api.fac.gov`):

| Endpoint | What it provides |
|---|---|
| `federal_awards` | Which audits exist, their fiscal year, acceptance date, the awarding agency (prefix `19` = Department of State), and each award's number as filed, assistance listing number and program name |
| `general` | Auditee name, state, fiscal year, amounts, opinion |
| `findings` | Per-finding flags: material weakness, questioned cost, repeat finding |
| `findings_text` | The finding language exactly as the auditors wrote it |
| `corrective_action_plans` | The auditee's own response and planned action |

The **State line is computed from the API's award table**, never inferred from a
program name or a language model's guess.

## How the review works

The score for each finding is assigned by a **local language model** running on
this machine — no document leaves the ship, and nothing is sent to a cloud
provider. The model's judgement is always shown next to the verbatim source
text, so every score can be checked against the original.

The page is regenerated from the JSON corpus by a builder script; it is never
hand-edited. A verifier recomputes every number on the page from the source
JSON and fails the build if anything disagrees.

## Nightly refresh

A scheduled job runs at **04:00** and:

1. asks the FAC API for Department-of-State audits that are not yet reviewed;
2. downloads each new audit's PDF (checking the magic bytes);
3. reviews it with the local model;
4. pulls the verbatim finding text and corrective action plans from the API;
5. rebuilds the dashboard and **verifies every number**;
6. pushes the result to this repository.

If nothing new was filed, nothing is published and the live page is untouched.

## Files

```
index.html              the page (generated - do not edit)
assets/fonts.css        self-hosted EB Garamond + Open Sans
assets/fac-check.css    styling for the check button and the new-audit cards
assets/fac-check.js     the client-side "check for new audits" logic
```

## Source

Federal Audit Clearinghouse — <https://fac.gov>
Brand reference: <https://brand.state.gov/document/558258#/-/visual-styles>
