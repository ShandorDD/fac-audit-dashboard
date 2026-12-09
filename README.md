# Federal Audit Clearinghouse — Department of State Audit Review

**Live page:** <https://shandordd.github.io/fac-audit-dashboard/>

An independent review of the audits the Department of State and USAID (and
their grantees) file with the Federal Audit Clearinghouse (FAC), fiscal years
2025–2026. This is **not an official Department of State product**.

---

## What is on the page

| Tile | Meaning |
|---|---|
| Audits in corpus | Every FY25/26 Single Audit with a Department of State (ALN 19) or USAID (ALN 98) award line — 688 |
| Audits reviewed | The 687 of those whose PDF the Clearinghouse publishes and which were read and reviewed locally |
| Distinct findings | De-duplicated findings (the raw API expands one finding into one row per award) |
| State-line findings | Findings whose award line is a Department of State award (`federal_agency_prefix = 19`) |
| Orgs w/ State findings | Distinct auditees carrying at least one State-line finding |
| Audits w/ State findings | Reports carrying at least one State-line finding |
| Direct vs pass-through | Whether the State is the direct awarding agency or the money passed through another entity |
| Orgs owed an MDL (direct) | Distinct auditees carrying at least one finding on a **direct** State award line — the audits where the Department, not the pass-through entity, owes a management decision (2 CFR 200.521) |
| USAID / ALN 98.001 | Assistance listing **98.001** (USAID Development Assistance) award lines found in the same corpus, and which management decision each agency owes |

Every card carries the **verbatim finding language** and the auditee's **own
corrective action plan**, pulled from the FAC API — not summarised or rewritten.

#
## Scope: what "the corpus" means here

The corpus is **every FY25/26 Single Audit carrying at least one Department of
State (ALN `19`) or USAID (ALN `98`) award line** — **688** audits, verified
by set equality against the live API in both directions (549 carry a State
award line, 330 a USAID line, 191 both).

An earlier build queried the award table for prefix `19` only. That is the
*DoS* population, and it silently omitted **139 USAID-only audits**. The
corpus is now the union, and the page renders **all 688** audits as cards — the
verifier fails the build if one goes missing.

**687 of the 688 are reviewed. One is not.** That audit is filed by a tribal
entity and the Clearinghouse marks it `is_public = false`, so no PDF is
published and there is no document to read. It appears as a **NOT RATED** card
carrying the structured API record only. It is not given a severity (that
would invent a judgement) and not dropped (that would shrink the corpus
silently).

## USAID and the 98.001 population

USAID money is in the corpus, and for many audits it is the *only* money there:
assistance listing **98.001** (USAID Development Assistance) is prefix `98`,
and **330** of the **688** audits carry at least one prefix-`98` award line —
**139** of them have no Department of State award line at all. The page tracks
that money separately from State money, because the two agencies can owe a
management decision on **the same finding**.

The four USAID buttons in the toolbar are:

| Button | Meaning |
|---|---|
| **USAID owes MDL (direct)** | Audits where USAID itself owes a decision — at least one finding sits on a **direct** 98.001 award line |
| **Both agencies owe MDL** | Audits where DoS *and* USAID each owe a decision on the same audit |
| **USAID-only MDL** | Audits where USAID owes the decision and the Department has no direct line — the decision is genuinely USAID's alone |
| **USAID award lines** | Any audit with a finding touching a 98.001 award line, including pass-through-only lines where the decision belongs to the subrecipient |

The counts are stated at three units — **findings**, **orgs** (distinct auditee
UEI) and **audits** (distinct report) — and the unit is always named, because
they differ: 34 findings across 18 orgs and 18 audits is not the same
population as the 38 DoS-direct findings across 24 orgs and 24 audits.

Two rules make the cross-agency numbers honest:

- **A finding is direct for an agency only if it touches that agency's own
  direct award line.** Money that passed onward is the pass-through entity's
  decision, so a subaward-only line does *not* create an agency obligation.
- **The two populations overlap and the page says so.** A finding sitting on
  both a direct State line and a direct 98.001 line is counted **once** in
  each agency's total and shown as **both**. The "both" row means one finding
  with two obligations — not two findings. DoS-direct + USAID-direct =
  union + both, and that identity is verified on every build.

The buttons filter **audits**; the tiles count **findings**, and the two are
not the same unit. "USAID-only" is 23 findings across 14 audits, but the
USAID-only MDL button shows **12** audits — the other two hold USAID-only
findings *and* separate DoS-direct findings, so DoS owes a decision there too
and the audit is not USAID's alone.

Per-finding badges name the same thing at the finding level: `direct ALN
98.001`, `direct State + 98.001` (both agencies), `no direct 98.001 line`,
and `98.001 pass-through`.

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
State *or* USAID audits filed since this page was built, and shows anything
that is not yet in the reviewed set.

How it behaves:

- **4 API calls per check** (discovery, metadata, federal award lines, finding
  flags). The full finding text and the corrective action plan load **only when
  you expand a card**.
- Results are **cached in your browser**, so a second check costs nothing and
  a re-expanded card never re-fetches.
- It uses the public `DEMO_KEY`, which the Clearinghouse rate-limits to about
  **10 requests per hour per IP address**. If you hit that ceiling the page
  says so plainly and tries nothing further.
- A new audit is shown with a **"New"** badge and the note *pending local
  review* — it has API facts but no language-model review yet. The weekly
  refresh folds it into the reviewed set.

## Data sources

Everything comes from the public FAC API (`api.fac.gov`):

| Endpoint | What it provides |
|---|---|
| `federal_awards` | Which audits exist, their fiscal year, acceptance date, the awarding agency (prefix `19` = Department of State, `98` = USAID), and each award's number as filed, assistance listing number and program name |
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

A scheduled job runs **weekly, on Mondays**, and:

1. asks the FAC API for Department of State or USAID audits that are not yet
   reviewed;
2. downloads each new audit's PDF (checking the magic bytes);
3. reviews it with the local model;
4. pulls the verbatim finding text and corrective action plans from the API;
5. rebuilds the dashboard and **verifies every number**;
6. pushes the result to this repository.

If nothing new was filed, nothing is published and the live page is untouched.

## Files

```
index.html              the page (generated - do not edit)
data/*.csv              the downloadable full dataset (generated - do not edit)
assets/fonts.css        self-hosted EB Garamond + Open Sans
assets/fac-check.css    styling for the check button and the new-audit cards
assets/fac-check.js     the client-side "check for new audits" logic
```

## Source

Federal Audit Clearinghouse — <https://fac.gov>
Brand reference: <https://brand.state.gov/document/558258#/-/visual-styles>
