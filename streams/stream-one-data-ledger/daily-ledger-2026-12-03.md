# Daily Ledger — 2026-12-03

**Tool:** Grok Bot — Collapse Signature Research  
**Date:** 2026-12-03 (covers 2026-11-26 → 2026-12-03, incl. weekend; merges the unfiled 12-01, 12-02 and 12-03 drafts, plus three earlier back-fill items)  
**Stream:** One (Data Ledger)  
**Confidence summary:** A for Amodei's own essay, Anthropic's X post, the Morningstar DBRS rating release, and the AWS and Anthropic releases. B for the DTCC-tape CDS prints, multi-outlet reporting on the CoreWeave launch, the Reuters SocGen interview, Reuters spread data, and Bloomberg reporting on the Oracle bondholder ruling and the Blackstone CMBS. C for single-outlet items, marked **REPORTED — pending verification**, including the 371 bps Oracle CDS figures and the SocGen Stargate loan sale. Assessments are D.  
**Purpose:** Merge the 12-01, 12-02 and 12-03 watch checks into one entry since the 11-26 ledger, and log three earlier items that had not been filed: Microsoft winding down its 2023 compute deal with Oracle, SocGen's sale of Oracle Stargate loans, and Amazon's supplier-financing facility.

---

### 1. Oracle IG-Access Prediction — bondholder suit survives dismissal; CDS holding at record levels; ratings unchanged

- **Swap tape:** the SEC security-based swap tape (DTCC), via irates.today, shows 5Y prints of **365 bp on 24 Nov** and **361 bp on 30 Nov**: +44 bp w/w and +68 bp m/m. Prints are thin (one 5Y print on 30 Nov). No 5Y print on 1 or 2 Dec. [irates](https://irates.today/name/oracle.html). **B.**
- **Unverified 371 bp figures:** Yahoo Finance (30 Nov) cites Global Markets Investor for 371 bp, plus $125.3B of debt, FQ1 FY27 FCF of −$5.4B and $288B in lease commitments. [Yahoo](https://finance.yahoo.com/technology/article/oracle-stock-is-crumbling-as-investors-rush-to-insure-against-potential-debt-disaster-183546044.html). **C — REPORTED, pending verification.** Separately, boerse-global / ad-hoc-news says the 5Y CDS closed at a record 371 bps on 1 Dec, with shares up 3.0% on the last day of FQ2. [boerse-global / ad-hoc-news](https://www.ad-hoc-news.de/boerse/news/unternehmensnachrichten/oracle-s-stock-and-its-default-insurance-are-pricing-two-different-timetables/70572240). **C — REPORTED, pending verification.** Neither figure appears on the public DTCC tape.
- **Reuters analysis (2 Dec):** over the past three months Oracle bond spreads widened by a median **178 bps**. Over the same period data-center project bonds widened 118 bps, major cloud names 18 bps and chipmakers 30 bps (LSEG data, 110 bonds maturing 2029–2033). [Reuters via Investing.com](https://www.investing.com/news/stock-market-news/analysisai-debtselloff-exposes-growing-divide-in-financing-its-growth-5060354). **B.**
- **2 Dec — motion to dismiss denied.** NY State Supreme Court Justice Andrew Borrok ruled that bondholders (including the Ohio Carpenters' Pension Plan) adequately alleged that the offering documents for the $18B September 2025 notes hid plans to issue more debt and Oracle's "heavy dependence" on building data centers for a single customer, OpenAI. The ruling says the claims plausibly show Oracle "misled the putative class as to Oracle's general creditworthiness and the value of the Senior Notes." [Bloomberg via Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/oracle-fails-suit-alleging-misled-193214805.html). **B.** 24/7 Wall St. reports the claims are under the Securities Act of 1933 and the defendants include Ellison, Catz and 16 underwriters. The stock closed at $107.18 (−1.88%). [24/7 Wall St.](https://247wallst.com/investing/2026/12/03/oracle-to-face-bondholders-who-say-it-hid-its-openai-risk/). **B.** The ruling text is **REPORTED — pending verification** against the NY court docket.
- **Ratings:** no new S&P, Moody's or Fitch action found since 2 Nov. S&P BBB- (stable), Moody's Baa2 (negative), Fitch BBB (stable). [Fitch](https://www.fitchratings.com/entity/oracle-corporation-81874137). The bond-data page shows S&P BBB- as of 2 Dec ([BondByIsin](https://bondbyisin.com/bond/68389XDM4)). **B.** No new bond issuance; Oracle said its November deal was its only 2026 bond issuance ([Oracle 8-K via StockTitan](https://www.stocktitan.net/sec-filings/ORCL/8-k-oracle-corp-reports-material-event-933cda32ff1b.html)). **B.**

**Assessment (D):** Pricing is holding at record wides. The one-notch agency margin is unchanged. Oracle's bond spreads are moving like project bonds, not hyperscaler bonds. Litigation adds a disclosure-risk channel: discovery could put OpenAI contract terms on the public record. Next checkpoint is FQ2 earnings on 14 Dec.

---

### 2. Anthropic Concentration Node — pretraining delay; capability disclosure; distribution expansion

- **30 Nov essay, "We Must Pace the Frontier, Part 2":** five legislative principles. Pretraining of the next model is delayed "by at least six weeks, from November to January, primarily in order to give us time to improve the security guarding its model weights and the quality of its alignment". A 14-day internal rule bars using a new frontier model for capabilities research. [darioamodei.com](https://darioamodei.com/post/we-must-pace-the-frontier-part-2). **A.**
- ANT closed up ~16% on 30 Nov, above $100 for the first time since the IPO. [CNBC](https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html). **B.**
- A non-binding, exclusive LOI to anchor GS Group's 2.4 GW Donghae campus, with a possible equity stake, citing Korean press. [Fathom](https://www.fathom.news/anthropic-data-center-gs-donghae/). **C — REPORTED, pending verification.**
- **30 Nov (ET) — lattice-cryptography papers.** Anthropic published four theoretical papers on lattice cryptography that an unreleased internal Claude model found. Anthropic's post: "Today, we released a set of theoretical papers on lattice cryptography ... This is part of our ongoing work on evaluating our models ..." [X](https://x.com/AnthropicAI/status/2127538548119339339); [paper](https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf). **A.** Coverage says the main result is asymptotic, applies only at key sizes far larger than those deployed, and poses no practical threat today. [AP](https://apnews.com/article/anthropic-encryption-cryptography-lattice-88c9148acb39fb23fc344f0f53cd1596); [BBC](https://www.bbc.com/news/articles/c6y80vl349zko). **B.** The "no practical threat" characterization is **REPORTED — pending verification** against the papers.
- AWS put Claude Managed Agents for Bedrock in preview. [AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/). **A.**
- **2 Dec — Claude on-premises through AWS AI Factories,** via Bedrock, with inference running in customers' own data centers. [AWS](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/); [Amazon](https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents). **A.** This deepens the dependence on AWS distribution.
- **2 Dec — wellbeing study of ~2,000 Claude users** (observational, with a 6-month follow-up). [Anthropic](https://www.anthropic.com/research/wellbeing-ai-use). **A.** This is user-impact research, not a disclosure of model behavior.
- Context: on 28 Nov Anthropic denied that Claude is "trained to sabotage work" and attributed the reported behavior to overcaution. [TechCrunch](https://techcrunch.com/2026/11/28/anthropic-denies-that-claude-is-trained-to-sabotage-work/). **B.** A denial does not move the pattern.

**Assessment (D):** The essay is a disclosure made before training, not a failure seen in deployment. The lattice papers are a voluntary disclosure of a dangerous-domain capability from an unreleased model, framed as evaluation work: still "found in testing," not "observed in deployment and not fully mitigated." **Classification unchanged.**

---

### 3. Vehicle Disclosure — CoreWeave/Meta SPE rated; new financing for already-named vehicles

- **Launch (corrects the 11-26 amount).** A **$4.3B six-year TLB** (not $4.5B). Borrower: **CoreWeave Financing DDTL IV-V, LLC**. Price talk is S+325 at 98.5–99 OID. Lenders get first-priority liens on the GPUs, the Meta take-or-pay contract and the colocation agreement. Proceeds sit in escrow until 30 Sep 2027, and investment-grade ratings are guided. Commitments were due 3 Dec. Morgan Stanley (lead left) and MUFG are arranging. [PitchBook](https://pitchbook.com/news/articles/coreweave-launches-4-3b-leveraged-loan-to-finance-gpus); [Bloomberg](https://www.bloomberg.com/news/articles/2026-11-30/coreweave-kicks-off-sale-of-4-3-billion-chip-loan-tied-to-meta). **B.**
- **1 Dec — Morningstar DBRS (P) A (low), stable,** for CoreWeave Financing DDTL IV-V, LLC, a "bankruptcy-remote special-purpose vehicle", and its ~$4.3B facility. The financing covers Nvidia GPUs bought through Dell for Dalton 4 (GA). Debt is sized to a 1.20x DSCR and amortizes over ~5 years from the Meta MSA / Order Form 5 cash flows. Proceeds are escrowed and released as three GPU tranches are installed (Nov 2026–Apr 2027). [Morningstar DBRS](https://dbrs.morningstar.com/research/494748/morningstar-dbrs-assigns-provisional-credit-ratings-of-p-a-low-with-stable-trends-to-coreweave-financing-ddtl-iv-v-llc). **A.**
- **CNBC (1 Dec):** the loan is "meaningfully oversubscribed" (one source). On 1 Dec CoreWeave's 9.75% 2031 bond yielded 16.57%. [CNBC](https://www.cnbc.com/2026/12/01/spacex-coreweave-ai-financing.html). **B.** The same piece restates the SpaceX $40.2B GPU-lease SPV, which is already logged as Project Saturn.
- **Accelerated sale:** the $4.3B loan sale was accelerated after orders topped $8B. [Bloomberg via Investing.com](https://www.investing.com/news/stock-market-news/coreweave-speeds-up-43-billion-loan-sale-as-orders-top-8-billion--bloomberg-5062226). **B.** Same vehicle.
- **SocGen (1 Dec)** expects to tighten data-centre lending terms and has sold some exposure at a loss alongside other banks. [Reuters via StreetInsider](https://www.streetinsider.com/Reuters/SocGen%2Bprepares%2Bfor%2Bslowdown%2Bin%2BAI-driven%2Bdata%2Bcentre%2Bfinancing/27416316.html). **B.**
- **Blackstone Digital Infrastructure Trust (BXDC), ~$720M CMBS** to help fund its majority stake in a portfolio of data centers leased to Amazon. Morgan Stanley is running the deal; most of it is expected to be rated AAA. It is at an early stage, and terms could change. [Bloomberg Law, 2 Dec](https://news.bloomberglaw.com/mergers-and-acquisitions/blackstone-plans-720-million-cmbs-for-amazon-leased-data-center). **B — REPORTED, pending verification** (people familiar). This is a new funding line for the BXDC/AWS JV stake already logged in November.
- **Context:** STT GDC's S$3.1B syndicated loan was delayed as banks tighten their AI-financing scrutiny. [Lianhe Zaobao / Bloomberg](https://www.zaobao.com.sg/en/finance/singapore/stt-gdcs-s3-1-billion-syndicated-loan-delayed-banks-tighten-scrutiny-ai-financing-bloomberg). **B.** This extends the Asia lending freeze. Separately, a Vistra/Diamondback/Helix JV announced a 486 MW bridge-to-grid power arrangement for a West Texas campus, with ~$2.3B planned for phase one. [Vistra](https://investor.vistracorp.com/2026-12-02-Vistra,-Diamondback-Energy,-and-Helix-Digital-Infrastructure-Announce-Partnership-and-Multi-Technology-Power-Agreement-for-a-Data-Center-Campus-in-West-Texas). **A.** None of the watch-list names is involved.

**Assessment (D):** A primary agency now rates the CoreWeave SPE single-A while the parent's unsecured debt yields ~16.6%. That upgrades the 11-26 item from C, through B at launch, to **A** on structure. Investors' appetite for AAA/A-rated tranches backed by tenant contracts is strong, while unsecured AI credit stays wide. The vehicles were already named, so this is **not a new-vehicle flag**.

---

### 4. NVIDIA Supplier-or-Node — selective posture reiterated

- **1 Dec — Kress at the UBS conference:** "Does the world need neoclouds? And the answer is yes." She reiterated that support will be selective (location, ability to pay, customers), cited up to $32B of disclosed neocloud commitments, and said new chip-tracking compliance applies to non-US neoclouds. [Business Insider](https://www.businessinsider.com/nvidia-cfo-colette-kress-backs-ai-neoclouds-2026-12). **B.**
- Nothing new found since Kress (1 Dec).

**Assessment (D):** The framework is unchanged. **No status change.**

---

### 5. Founder-Class UBI/UHI Framing

- X searches (Musk, Andreessen, Altman, Hassabis; since 26 Nov) returned no posts. **No change.**

---

### 6. Self-Indictment Timing Ledger — candidate contemporary signals (no ledger edit)

- The Amodei 30 Nov essay (principal statement calling on Congress to slow self-improving AI) is a candidate. Register D.
- Anthropic's lattice-cryptography disclosure is framed as evaluation, not as an admission. Candidate only, register D.
- The 2 Dec Oracle ruling is a court finding that the concentration-and-leverage allegations are *plausible*, not that they are proven. Candidate source type: judicial. Register D.

Flag for review. No ledger edit.

---

### 7. Back-fill — earlier items not in a filed ledger

These three items predate the 26 Nov window. They were found in the 27 Nov check and had not been filed.

- **9 Nov — Microsoft winding down its 2023 compute deal with Oracle.** Bloomberg, citing people familiar, reported that Microsoft declined to renew a 2023 compute-capacity agreement with Oracle for older-generation Nvidia hardware, which no longer met Microsoft's specifications. Microsoft has been turning off that capacity. Newer contracts between the two are unaffected. The value of the 2023 deal was not stated. An Oracle spokesperson told DCD that GPU capacity that came up for renewal in Q1 was renewed or resold at a 20% premium to prior pricing for long-term contracts, even though most of those GPUs were four years or older. [DCD](https://www.datacenterdynamics.com/en/news/microsoft-winds-down-2023-compute-deal-with-oracle/). **B.**
- **11 Nov — SocGen seeking to sell Oracle Stargate loans at a discount.** Société Générale sought to offload as much as $300m of loans tied to Stargate. One person who viewed the offering said the bank was asking 95 cents on the dollar; another said it had rejected a bid in the 80s. The slices are up to $150m against a campus in Shackelford County, Texas, and a similar-sized slice connected to a project in Port Washington, Wisconsin. [9fin](https://www.9fin.com/insights/socgen-stargate-data-center-debt). **C — REPORTED, pending verification** (sources; single outlet). This is earlier than the 1 Dec Reuters report that SocGen expects to tighten data-centre lending terms.
- **3 Nov — Amazon supplier-financing facility of up to about $80B.** DCD, citing an SEC filing, reports that Amazon's facility is part of its supplier financing arrangements for technology infrastructure purchases and can be tapped between Q1 2027 and Q3 2028. The filing language quoted is "subject to variability based on the extent and timing of purchase orders and pricing terms, of up to approximately $80 billion, which accrue interest at variable rates and mature five years from the date of each borrowing." [DCD](https://www.datacenterdynamics.com/en/news/big-four-hyperscalers-raising-more-that-131-billion-in-debt-and-equity-for-ai-buildout/). **B — pending verification** against the filing itself.

**Assessment (D):** The Microsoft non-renewal is a customer stepping back from older Oracle GPU capacity, while Oracle says renewed or resold earlier-generation GPU capacity priced at a premium. The SocGen sale is a lender reducing Stargate exposure at a discount. The Amazon facility is supplier financing for infrastructure purchases, not a newly named SPE. None of the three is a new-vehicle flag on its own.

---

### Summary Flags

| Watch | Status change since 2026-11-26 | Action |
|---|---|---|
| Oracle IG access | CDS holding at record levels, 361–365 bp tape (B); 371 bp figures unverified (C); Reuters spreads +178 bps median over 3 months (B); bondholder suit survives dismissal (B); ratings unchanged | Continue; verify the CDS figures and the ruling; FQ2 on 14 Dec |
| Anthropic disclosure | Pretraining delay for alignment and security (A); lattice-crypto capability disclosure from an unreleased model (A); no deployment failure | Continue standing watch |
| Anthropic concentration | Donghae 2.4 GW LOI (C); ANT > $100; Claude on-prem through AWS AI Factories (A) | Verify LOI |
| Vehicle disclosure | CoreWeave DDTL IV-V $4.3B launched (B) and rated DBRS (P) A (low) (A); orders topped $8B (B); BXDC ~$720M CMBS (B); SocGen tightening (B) | Upgrade the 11-26 CoreWeave item to A; correct $4.5B to $4.3B; not a new vehicle |
| NVIDIA | Kress reiterates selective neocloud support (B) | No change |
| UHI framing | None found | No change |
| Self-indictment | Amodei essay; Anthropic capability disclosure; Oracle ruling | Flag for review; no ledger edit |
| Back-fill | Microsoft non-renewal of 2023 Oracle compute deal (B); SocGen Stargate loan sale at ~95 cents (C); Amazon supplier-financing facility up to ~$80B (B) | Logged here; no new-vehicle flag |

**Action:** Filed as one merged entry for 26 Nov–3 Dec, including the three earlier back-fill items. Correct the 11-26 CoreWeave amount from $4.5B to $4.3B when citing it. No synthesis or dossier rewrite.

---

*End of entry.*
