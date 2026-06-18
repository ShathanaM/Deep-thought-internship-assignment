# Proposal: 1000 ICP-Qualified Companies in One Month
### Business Analytics Internship — DeepThought

---

## Goal and constraint

Build a list of 1000 companies that genuinely pass DeepThought's Federer test — promoter-driven, differentiated, Rs.50Cr-Rs.500Cr, technical decision-maker, active growth signals — across India, in 30 days, with quality as the binding constraint rather than volume.

The Part A exercise (25 companies, one city, mixed Basket A/B/C) is the calibration run for this proposal. Two things came out of that exercise that shape the plan below. First, city and segment combinations vary enormously in candidate density — Coimbatore's real strength turned out to be precision engineering and agri-biotech rather than the specialty chemicals the brief calls the "strongest fit," which means a national 1000-company push needs to let the data tell it where the companies actually are rather than assuming even distribution across cities and segments. Second, verification is the expensive step, not discovery — finding company names is comparatively easy; confirming that a company's HQ, founder, and revenue actually clear DT's gates took the majority of research time in Part A. Any automation plan has to put its money on the verification step, not just the sourcing step.

## Yield assumption

Based on the Part A experience and the assignment's own 30% estimate, reaching 1000 passes requires a starting universe of roughly 3,500-4,000 candidate companies before any filtering.

## The funnel

```
Universe (3,500-4,000 companies, all target cities/segments)
    |  Hard pre-filters (string-match auto-disqualify: trader/distributor keywords,
    |  no website, revenue >Rs.500Cr where known)
    v
Screened pool (~2,200-2,600)
    |  Automated scraping + AI scoring on all 6 criteria
    v
First-pass qualified (~1,300-1,500, scores 40+)
    v
Human QA on borderline (40-59) and low-confidence flags
    v
Final verified list (1,000)
```

## Sourcing the universe (Week 1)

Rather than treating all 11 target cities and 14 segments as equally promising, Week 1 starts with a fast triage pass — pulling DSIR registry counts and BSE/NSE SME listings by city and segment before committing scraping effort — so research time concentrates where density actually exists, the way Part A's pivot from "Coimbatore Basket A" to "Coimbatore mixed-basket" had to happen manually but should happen automatically and early at scale.

Seven sources feed the universe, drawn directly from what worked (and what I now know the limitations of) during Part A:

**DSIR In-House R&D Units Directory** (dsir.gov.in) — public PDF/Excel, ~2,500+ companies nationally with recognized R&D units. Directly evidences C3 and C4. The Part A experience showed this list's location field needs careful parsing — it often lists registered office and plant address separately, and the two can be in different cities (this is exactly the trap that disqualified Arjuna Natural for Coimbatore). Expected yield after filtering to target cities/segments: 700-900 companies.

**BSE SME / NSE Emerge listed companies** — public financials make C5/C6 evidence collection dramatically faster than for private companies, since revenue band and growth trajectory are in the filed annual report rather than inferred from a website. Expected yield: 350-450 companies in target segments and revenue band.

**State industrial promotion board allotment records** (SIPCOT for Tamil Nadu, MIDC for Maharashtra, GIDC for Gujarat, TSIIC for Telangana, etc.) — recent land allotments are a clean, hard-to-fake C6 signal (a company doesn't buy industrial land it isn't planning to use). This wasn't in my Part A toolkit but should have been — it would have surfaced expansion-stage companies faster than generic web search. Expected yield: 300-400 companies.

**Industry association and expo exhibitor directories** (CODISSIA, IMTEX, BioAsia, CPHI India, Aero India, ELECRAMA, Seed Association of India, plus city-specific chambers like the Coimbatore District Small Industries Association) — exhibiting and joining cost money, which self-selects for active, growth-minded companies. Expected yield: 500-650 companies across 8-10 events/associations after deduplication.

**MCA company filings via Tofler/Zauba Corp** — searchable by NIC code, city, and paid-up capital. Useful as a backstop for companies the other six sources miss, and for the ownership-structure verification that caught both the Amalgamations Group situation with T. Stanes and the PE-control pattern the assignment's worked examples warn about. Expected yield: 800-1,000 companies, with heavy noise requiring filtering.

**Engineering college alumni networks** (PSG Tech, regional IITs, NITs) — two of the strongest founder profiles found in Part A (Craftsman Automation, Precitronic) trace back to a single Coimbatore engineering college. Alumni association "notable alumni" and startup-founder lists are a narrow but high-precision C4 source. Expected yield: 150-250 companies, very high signal-to-noise.

**LinkedIn Sales Navigator** — searching for founder/MD titles with technical degrees, in target cities, at companies sized 50-500 employees. Expected yield: 400-600 profiles mapping to 300-400 unique companies.

### Week 1 task breakdown

| Day | Task |
|---|---|
| 1 | Triage pass: pull DSIR and BSE/NSE counts by city x segment to rank where to concentrate effort, before committing scraper time |
| 2-3 | Parse DSIR directory and BSE/NSE SME lists; cross-reference registered-office vs. plant-address fields explicitly to avoid the Arjuna Natural-style city-fit error |
| 3-4 | Pull SIPCOT/MIDC/GIDC/TSIIC recent allotment records; scrape 8-10 expo/association exhibitor directories |
| 4-5 | MCA/Tofler bulk query by NIC code + city + paid-up capital band; alumni network sourcing |
| 5-6 | LinkedIn Sales Navigator extraction |
| 6-7 | Deduplicate (fuzzy name matching + CIN matching for any listed entities); website discovery for the ~35-40% of records likely missing one |

**Week 1 output:** 3,500-4,000 unique companies with name, city, rough segment tag, and (for ~60-65%) a website.

## Automated qualification (Week 2-3)

### Hard pre-filter before any AI scoring

Reject before spending compute: no website found after a search attempt; company name contains "Trading," "Distributors," "Imports," "Agencies"; website has fewer than 2 pages of real content; revenue confirmed above Rs.500Cr from BSE/NSE/MCA data. Based on Part A, this single step would have screened out a large share of the chemical-trader and commodity-pump listings without needing AI calls at all. Expected to remove 500-800 companies.

### Scraping

For each remaining company, scrape homepage, about/leadership pages, products/services, news/press, careers, and contact pages — roughly 5-8 pages, capped at ~8K tokens, using a headful browser automation tool (Playwright) to handle JavaScript-rendered sites, with a politeness delay and robots.txt respect.

### Scoring pipeline

```
For each company:
  1. Scrape website (5-8 pages)
  2. Score with Claude Haiku against the 6-criterion rubric, returning
     structured JSON: scores, evidence quotes, and a confidence flag per criterion
  3. If total score lands in the 40-59 borderline band, or any criterion
     is flagged low-confidence: re-score with Claude Sonnet using a
     deeper prompt that requires cross-referencing MCA/Tofler data
  4. Store result with full evidence trail (not just the score)
```

The evidence-trail requirement matters because of what Part A's evidence discipline demands: a score without a specific citation (a USFDA approval number, a named SAP module, a named gen-2 family member's actual role) is not defensible if DT's team spot-checks it, and the assignment explicitly says they will verify claims.

### Known failure modes to design against

Four patterns showed up repeatedly in Part A and should be built into the AI scoring prompt as explicit negative examples, not just discovered later in QA: treating baseline ISO 9001 certification as meaningful C3 differentiation when it is not; inferring C4 technical-founder status from any engineering degree regardless of the institution or the actual evidence of systems-building; scoring C6 growth as positive based on stale (multi-year-old) press mentions; and missing E2 city-fit failures where a company's manufacturing footprint touches the target city but its founders, HQ, and R&D sit elsewhere — exactly the Arjuna Natural pattern.

### Week 2-3 task breakdown

| Day | Task |
|---|---|
| 8-9 | Build and test scraper on 50 companies; handle JS-heavy sites and redirect chains |
| 10 | Build scoring pipeline with the 6-criterion prompt; calibrate against the Part A worked examples (Ananth Technologies, Pioneer Embroideries, Suven Pharma, S&D Apparel) as ground truth, tune until the model's scores match human judgment on at least 12 of 15 calibration cases |
| 11-14 | Run scraper across the full screened pool |
| 14-17 | Run Haiku scoring on all scraped companies |
| 17-18 | Run Sonnet re-scoring on the 40-59 borderline band and any low-confidence flags |
| 19 | Compile first-pass results: expect roughly 1,300-1,500 companies at 40+ |

## Human QA (Week 3-4)

AI scoring at this scale will produce false positives in predictable ways — the four failure modes above, plus a structural risk that AI-generated "evidence" sounds confident even when it is thin (a risk Part A surfaced directly: Sky CNC's profile rests entirely on the company's own website with no independent corroboration, which is a real evidence gap that a less careful pass might have scored as a clean pass rather than flagging).

**Auto-QA rules** (programmatic, no human time): flag any company scoring exactly 40-44 with all criteria marked high-confidence (likely score inflation); flag any C3 evidence that cites only ISO 9001/14001; flag any C6 evidence citing news or certifications older than 2 years; flag any company where E1/E2 evidence comes from a single source with no cross-reference.

**Human review**, roughly 350-450 flagged companies at an estimated 3-4 minutes each (about 20-25 hours total, spread across multiple reviewers if needed): open the company's own site plus one independent source (LinkedIn, Tofler, or a news article), check 2-3 of the AI's specific evidence claims, and accept, downgrade, or reject.

**Spot-check** 50 companies from the "clean pass" pool that wasn't flagged, as a sanity check on the auto-QA rules themselves.

### Week 3-4 task breakdown

| Day | Task |
|---|---|
| 19-20 | Run auto-QA rules; separate flagged from clean |
| 20-24 | Human QA on flagged companies |
| 24-25 | Spot-check clean-pass sample |
| 25-27 | Final assembly: merge clean pass + QA-verified pass, deduplicate, confirm count at or above 1,000 |
| 27-28 | Personalization hooks for the top 200 (priority outreach tier) |
| 28-29 | Final CSV, methodology document, source-contribution breakdown |
| 30 | Buffer for overruns |

## Weekly summary

| Week | Focus | Output |
|---|---|---|
| 1 | Sourcing | 3,500-4,000 company universe with city/segment tags and website coverage |
| 2 | Scraping + AI scoring | Full pool scraped and scored; ~1,300-1,500 first-pass qualified |
| 3 | Re-scoring + QA start | Borderline cases re-scored with Sonnet; human QA begins on flagged set |
| 4 | QA completion + assembly | 1,000 verified companies; top 200 with personalization hooks |

## Risk mitigation

| Risk | Mitigation |
|---|---|
| Yield below 30% in some city/segment combinations (the Coimbatore-Basket-A pattern from Part A) | Let Week 1's triage data redirect effort toward city/segment pairs with genuine density rather than forcing even coverage; document low-density combinations as a finding, not a failure |
| City-fit false positives (Arjuna Natural pattern: real company, wrong city) | Build an explicit registered-office-vs-operations-vs-founder-location check into both the scraping target list and the AI scoring prompt, not just the human QA step |
| Scraper blocked by target sites | Rotate user agents, add delays; fall back to manual research for any company that scores well on every other signal but can't be scraped |
| AI scoring accuracy below ~80% on calibration set | Split scoring into two passes: factual criteria (E1, E2, C5) on Haiku, judgment criteria (C3, C4, C8) on Sonnet, since the harder criteria are exactly where Part A's manual research time concentrated |
| Single-source evidence treated as confident fact | Require a minimum of two independent sources before any criterion is marked high-confidence; single-source evidence (the Sky CNC situation) gets auto-flagged for human review regardless of score |

## Tools and budget

| Tool | Purpose | Cost |
|---|---|---|
| Claude Haiku API | First-pass scoring across full pool | ~Rs.1,400-1,800 |
| Claude Sonnet API | Borderline/low-confidence re-scoring | ~Rs.2,500-3,000 |
| Playwright + Python | Website scraping | Free |
| Tofler / Zauba Corp | MCA filing verification, ownership structure checks | License provided |
| LinkedIn Sales Navigator | Founder/DM discovery | License provided |
| Google Sheets or PostgreSQL | Master tracking and QA workflow | Free |
| **Total AI + data cost** | | **~Rs.4,500-5,000** |

## Final deliverable

A master CSV of 1,000 companies scored on all 6 criteria with evidence and confidence flags; a priority-200 list with outreach-ready personalization hooks; a methodology document covering sources, the scraper/scoring architecture, the calibration process, and known limitations; a code repository with the full pipeline; and a source-contribution breakdown showing which of the seven sourcing channels actually produced the final 1,000, to guide where DT should invest sourcing effort going forward.
