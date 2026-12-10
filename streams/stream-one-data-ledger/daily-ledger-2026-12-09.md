# Daily Ledger — 2026-12-09

**Tool:** Grok Bot — Collapse Signature Research  
**Date:** 2026-12-09 (covers 2026-12-08 → 2026-12-09 morning)  
**Stream:** One (Data Ledger)  
**Confidence summary:** A for Applied Digital's pricing release (GlobeNewswire, company). B for the FT report on Oracle CDS above 400 bp (via Economic Times), and for TechCrunch, Engadget, Notebookcheck and dpa coverage of Anthropic's cryptography safeguards (Anthropic's changelog and Sam McCandlish's X post were not opened directly). C for the Basisline model-implied CDS reading, marked **REPORTED — pending verification**. Assessments are D.  
**Purpose:** Log Oracle CDS trading wider than the single-B average, Anthropic extending cryptography safeguards to its deployed models, and a newly named Applied Digital project-finance SPE. None of these is logged as an immediate flag.

---

### 1. Oracle IG Access — CDS above 400 bp, wider than the single-B average

- FT (via Economic Times, 9 Dec): CDS on BBB-rated Oracle "moved above 400 basis points and ended wider than the average single-B-rated corporate bond." The report says S&P's rating is one notch above junk. Market value is down to about $300B from nearly $1T. [Economic Times / FT](https://m.economictimes.com/tech/technology/oracles-bonds-are-too-big-to-flail-ft-report/articleshow/136584920.cms). **B.**
- Model-implied (not traded), as of 8 Dec: 5Y at 388.8 bp, down 10.1 bp on the day, with the curve flagged "volatile" after a 7 Dec methodology change. [Basisline](https://basisline.xyz/spreads/orcl.html). **C — REPORTED, pending verification.**
- Ratings: no new action found. S&P BBB- (stable), Moody's Baa2 (negative), Fitch BBB (stable). No new bond issuance.

**Assessment (D):** For the first time, a major outlet says the market is pricing Oracle's credit wider than the average single-B bond. Agencies have not moved and the one-notch margin still holds. This is the closest the watch has come to its trigger. FQ2 on 14 Dec is the next checkpoint.

---

### 2. Anthropic — cryptography safeguards extended to deployed models

- 8 Dec: Anthropic updated its Usage Policy to prohibit using Claude to develop "novel or improved methods" to break widely used cryptography, "or to solve mathematical problems its security relies on." The new safeguards are live in Opus 5.5, Fable 5.2 and Mythos 5.2. They apply to all users, including the Cyber Verification Program. Anthropic expects them to affect fewer than 0.006% of Opus sessions and admits they will block some permitted work. [TechCrunch](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/); [Engadget](https://www.engadget.com/2340314/anthropic-bans-using-claude-to-break-widely-used-cryptography/); [Notebookcheck](https://www.notebookcheck.net/Anthropic-bans-using-Claude-to-break-widely-used-encryption.1472701.0.html). **B.**
- dpa (9 Dec): chief architect Sam McCandlish wrote on X that AI's maths and cryptography capabilities "are improving rapidly" and that "safeguards need to keep pace." [dpa](https://dpa-international.com/trends-and-features/urn:newsml:dpa.com:20090101:261209-99-526817/). **B** (the X post was not located directly).
- Context: NYT (7 Dec, per Decrypt, The Block and Notebookcheck) reports that the 5 Dec joint-statement weakness involves elliptic-curve cryptography, found by Anthropic in October and reproduced by OpenAI in November. Neither company has confirmed this. [Decrypt](https://decrypt.co/384794/anthropic-openai-found-flaw-in-weaker-version-of-elliptic-curve-cryptography-report). **C — REPORTED, pending verification.**

**Assessment (D):** The 5 Dec findings came from testing unreleased models. On 8 Dec the restriction moved to the deployed product line, as a preventive classifier with a known false-positive rate. No misuse in deployment was disclosed. This is drift toward deployment-side containment, not a reclassification. **Classification unchanged.**

---

### 3. Vehicle Disclosure — junk-bond window reopens; one new project SPE named

- Applied Digital subsidiary **APLD ComputeCo 4 LLC** priced $1.49B of 8.500% senior secured notes due 2031 at 95.607. Guarantors are APLD AEX-01 HoldCo, AEX-01 LLC and AEX-01 LandCo. The notes fund a 150 MW building at Delta Forge 1 (Boyce, LA), repay a 20 Nov bridge loan, and come with a parent completion guarantee. Closing is expected around 11 Dec. [GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/08/3417805/0/en/applied-digital-announces-pricing-of-1-49-billion-of-senior-secured-notes-to-fund-a-data-center-at-delta-forge-1.html). **A.** The release does not name the tenant. Bisnow's headline ties the Applied Digital and TeraWulf deals to Meta and Anthropic projects, but the article is paywalled. **Tenant: REPORTED — pending verification.**
- TeraWulf is planning about $5B of bonds against the Anthropic lease that Google backstops. This is the vehicle already flagged on 11-22. [Bloomberg, 7 Dec](https://www.bloomberg.com/news/articles/2026-12-07/billions-of-ai-junk-bonds-on-deck-from-applied-digital-terawulf). **B.**
- Edged US has $1.7B in new debt. [Dealroom](https://dealroom.co/news/179930-edged-us-lands-1-7b-in-debt-for-ai-data-centers/). **C — REPORTED, pending verification.**

**Assessment (D):** High-yield project debt is clearing again after about two months with no new issues. APLD ComputeCo 4 is a newly named SPE, but its sponsor is not on the watch list and its tenant is unconfirmed. Logged as borderline, not an immediate flag. It would become one if the tenant is confirmed as Meta, Microsoft, Google, Amazon or Oracle.

---

### 4. NVIDIA Supplier-or-Node

- The delayed 10-Q is due today, 9 Dec. Missing it would mean noncompliance. [Morningstar / MarketWatch](https://www.morningstar.com/news/marketwatch/20261209100/nvidias-delayed-10-q-is-due-today-heres-whats-at-stake). **B.** No filing was confirmed at the time of this check, because EDGAR was not reachable. Huang's closed House Intelligence hearing is on 10 Dec. No change to financing platforms or backstops.

---

### 5. Founder-Class UBI/UHI Framing

- An X search (Musk, Andreessen, Altman, Hassabis; UBI / universal basic / universal high / basic income / high income; since 7 Dec) returned 0 posts. **No change.**

---

### 6. Self-Indictment Timing Ledger

- Candidate: a lab extends restrictions to its shipped models because of capabilities its own unreleased models showed. Register D. No ledger edit.

---

### Summary Flags

| Watch | Status change since 2026-12-08 draft | Action |
|---|---|---|
| Oracle IG access | FT: CDS >400 bp, wider than the single-B average (B); model-implied 388.8 bp (C); ratings unchanged | Near threshold; FQ2 on 14 Dec |
| Anthropic disclosure | Crypto safeguards on deployed models, with false positives admitted (B) | No change; drift noted |
| Anthropic concentration | TeraWulf ~$5B bond on the Google-backstopped Anthropic lease (B) | Continue |
| Vehicle disclosure | APLD ComputeCo 4 LLC $1.49B secured notes (A); tenant unconfirmed | Borderline; verify tenant |
| NVIDIA | 10-Q due 9 Dec; Huang hearing 10 Dec | Elevated |
| UHI framing | None | No change |
| Self-indictment | Deployment-side crypto restriction | Flag only |

**Action:** Filed to the repo on 2026-12-10 at the owner's instruction. No immediate-flag trigger. No synthesis or dossier rewrite.

---

*End of entry.*
