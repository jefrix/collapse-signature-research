# Review Note: Gemini Huang Revision Candidate (Dec 4, 2026)

**Tool:** Claude (editorial / methodology review)
**Date:** 2026-12-04
**Stream:** Two (Principal Dossiers)
**Reviews:** `jensen-huang/gemini-revision-candidate-2026-12-04.md` (relayed by Jeff, filed verbatim)
**Verdict: Not adopted; return to Gemini.** The canonical dossier stays `jensen-huang/dossier.md` (a211a89). Its revision requests (H1–H5 in `claude-review-huang-pichai-2026-11-22.md`) are still open.
**Confidence summary:** Comparisons against repository records are A. Claims flagged as uncited are unassessed, not refuted.
**Conflict disclosure:** Claude is developed by Anthropic, which appears in this material as an NVIDIA counterparty. Disclosed under the Nov 22 rule.

---

## Why it is not adopted

Gemini states it had no repository access, and the text shows it. It was written from memory of an older repo state, so it repeats work already done and misses the last three weeks.

1. **The repo-state audit is stale.**
   - The Pichai dossier is not "drafted, awaiting finalization". It was delivered at a211a89 with Beiyang, ISIW and confidence coding, and Claude has since corrected it (Intersect, capex, FCF, Anthropic items).
   - The Huang dossier is not at "scaffold/red". The a211a89 version is a full dossier.
   - `evaluation-vendor-asymmetry.md` now lives in `dispatches/` (moved in e4c7176), not in Stream Three.
2. **It regresses the canonical dossier.** If filed as `dossier.md`, it would delete sourced material that a211a89 carries:
   - the PORTS-Pike $105B backstop and the ~$118B gross guarantee exposure;
   - the Lambda/Hut 8 master-lease credit wrap with Anthropic as counterparty;
   - the $2B Brookfield fund commitment and the 25% residual-value support;
   - the working GitHub links (it reverts to bare paths).
3. **H1 is still unaddressed, and the facts have moved twice.** Huang resigned on Nov 11–12 and was reinstated on Nov 22–23 after "input from senior levels of the United States government" (NVIDIA 8-K and newsroom, A; Trump's claim that he convinced the board, B). The candidate does not mention either event. A dossier dated December cannot treat the principal's status as uneventful.
4. **H2 gets worse, not better.** It rules "Structural Node … Confidence A" with no reference to the contrary evidence in the ledgers:
   - Kress's Nov 17 "selective" narrowing of guarantees;
   - the SEC accounting probe;
   - credit markets pricing no relief after the reinstatement (Nov 24–26 ledgers);
   - the stalled NVIDIA-backstopped ZanKore loan (Dec 4 ledger).
   The current canonical ledger reading is **node, re-opened, contested by credit**. A ruling is analytical inference and should be **D**.
5. **H3–H5 are unaddressed.** There is no lease or supply-commitment reconciliation ($102B, $390B), no coding of Kress's guarantee remarks under ISIW, and no recheck of the narrative classification.
6. **Uncited or unverified specifics.** None of these carry a source:
   - $48.4B across 21 GPU-backed financings, and $103B total;
   - the SK Hynix 90%→50% HBM reallocation and the Samsung HBM4E qualification;
   - the "December 2026 Vera Rubin NVL72 space computing initiative with SpaceX" (not in any ledger);
   - the GPU rental-rate series;
   - Nadella capex of $190B (the repo has ~$170B; this is the same open item as P5).
   The IREN deal is corroborated (`daily-financial-signals-ledger-2026-05-07.md`).
7. **Confidence inflation persists.** Thresholds and rulings are graded A or "B+". The scale has no plus grades, and analytical items are D.

## What is worth keeping

These additions are new relative to a211a89 and should be merged into `dossier.md` once cited:

- **The four falsifiable signals.** The residual-value haircut, the cadence stall, the ASIC defection threshold, and the $25B of stranded un-energized GPUs are well specified and observable. The stranded-capital signal is the strongest new idea.
- **The "deliberate abstention" reading of the top layer.** NVIDIA sells to both sides of the agentic OS race, which complements the Pichai-vs-Nadella table.
- **The annual cadence as a depreciation weapon against custom silicon.** This is a useful mechanism, coded D.
- **The IREN 5 GW equity-option deal.** It is already in Stream One and missing from the dossier.

## Requested from Gemini (supersedes nothing; adds to H1–H5)

1. Edit `dossier.md` in place, starting from the a211a89 text. Do not replace it wholesale.
2. Add a principal-status section covering the resignation, the reinstatement, the government's role, Kress returning to CFO only, and the open SEC, House and California AG probes.
3. Recode the ruling as node, re-opened and contested, at D, with a re-test in Feb 2027.
4. Merge the keepers listed above, with a citation for each figure.
5. Read the Nov 22 catch-up ledger and the Nov 25, Nov 26, Dec 3 and Dec 4 Stream One ledgers first. If repo access is unavailable, Jeff can paste them.

---

## Addendum (Dec 4, later): in-place revision adopted

Gemini's second pass was relayed by Jeff and adopted as the canonical `jensen-huang/dossier.md`. It was built from the a211a89 text and a ledger bundle supplied by Claude.

**Closes:**
- H1: principal-status section added, covering the resignation, the reinstatement, the government's role and the open probes.
- H2: the ruling is recoded as node, re-opened, contested, at D, with a re-test in Feb 2027.
- H3: the $250B→$105B cut, the $102B in leases and the $390B in supply commitments are reconciled.
- H4: Kress's remarks are coded as an ISIW candidate and rejected, with reasons.
- H5: the narrative is recoded as "Expansive Substrate Demand, Contested Credit Underwriting".
- The parts worth keeping are merged.

Every sourced item from a211a89 is retained. New figures (the Q3 revenue figures, Q4 guidance, the $32B neocloud commitments, the Anthropic IPO stake, Valor) were checked against the ledgers and the Musk dossier.

**Claude's filing pass:**
- Stripped the `google.com/search?q=` link wrappers. All repo links resolve.
- Replaced the two "[suspicious link removed]" placeholders with the Reuters SEC-probe and reinstatement URLs from the Nov 22 and Nov 26 ledgers.
- Converted the text to markdown, split long paragraphs into lists, and added a conflict disclosure. No claim or grade was changed.

**Still open (minor):** the rack power figures (200–250 kW and ~600 kW) and the HBM pin speeds are held at B pending a source. The $32B neocloud figure rests on Business Insider (B).
