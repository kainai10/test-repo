# Remote-first / remote-friendly US employers for ID, design engineering, design/NPI program management, supplier development/sourcing, CMF and prototyping roles (research date 2026-12-21)

Scope: US companies (any location; Bay Area HQ welcome) that post remote-eligible or US-wide roles in the candidate's target families, so the job can continue after a move within the US in early 2029. Lens: design engineer / design program manager with 8+ years in furniture, dishware and architectural products; DFM; Japan and China factory coordination; Japanese native, English fluent, Mandarin intermediate; US permanent resident (no sponsorship; counts as a "US person" under ITAR but is NOT a US citizen); no engineering degree.

**How this was researched (read first)**
- **Boards read directly.** I read live job boards with curl and parsed the JSON each board embeds: Greenhouse (`job-boards.greenhouse.io`, including `embed/job_board?for=` and `embed/job_app` for companies whose board redirects to their own site), Ashby (`jobs.ashbyhq.com`), Lever, Built In remote search and job pages (from their JSON-LD `JobPosting` data), Wellfound and Work at a Startup.
- **Dates and pay.** Posting dates and pay below are taken from that board data as of 2026-12-21, unless a line says "(search summary)".
- **Search.** I used 18 web searches. Facts from search summaries could not be opened in full, and they are marked as such.
- **Blocked or failed sources:**
  - Workable's API returned HTTP 429 (rate-limited) every time.
  - Built In company profile pages returned 403. Built In search pages and job pages still worked.
  - Company career sites outside the allowed hosts were not fetched: Rippling, Workday, careers.haworth.com, williams-sonomainc.com, jobs.frame.work and zoo.dev.
- **Slug collisions.** Guessed ATS names sometimes belong to a different company. Ashby `framework` is Framework Automation, not Framework Computer. Ashby `shaper` is a legal startup, not Shaper Tools. Ashby `hatch` is not Hatch Baby, and Greenhouse `branch` is not Branch Furniture. I excluded all of these.

---

## Remote hiring trends

### Takeaway
In 2026, fully remote work is a small and shrinking share of US postings, and the pressure to return to the office is rising. The rough split is 4–10% fully remote and 11–13% hybrid. In hardware companies, the remote roles cluster in **supply chain, sourcing, procurement, quality and operations/NPI program management**. Industrial design and product-design-engineering roles stay mostly on-site or hybrid, because they need labs and prototypes. Remote postings usually come with state lists or a "near city X" rule, 20–50% travel, and pay that varies by location zone.

### Cited Findings
**Macro remote/hybrid share**
- Robert Half's analysis of US postings for Q3 2026: 85% fully on-site, 11% hybrid, 4% fully remote. Its technology category: 83% on-site, 12% hybrid, 5% remote (period not stated). — [Robert Half](https://www.roberthalf.com/us/en/insights/research/remote-work-statistics-and-trends) (search summary)
- Dallas Fed working paper covering about 600M postings in five countries: the remote-work share is about 9–10% in the US as of mid-2026. — [Dallas Fed WP 2629](https://www.dallasfed.org/~/media/documents/research/papers/2026/wp2629.pdf) (search summary)
- LinkedIn, Feb 2026: 22% of US paid postings offered remote (9%) or hybrid (13%) work. — [LinkedIn Economic Graph, March 2026](https://economicgraph.linkedin.com/content/dam/me/economicgraph/en-us/PDF/us-monthly-insights-march-2026.pdf) (search summary)
- FlexJobs Q2 2026: remote postings rose 22% from Q1 2026. Computer & IT was the fastest-growing remote category. — [FlexJobs Remote Work Index Q2 2026](https://www.flexjobs.com/research/remote-work-statistics) (search summary)
- No source broke out hardware, ID or manufacturing roles separately. — same searches

**Return-to-office pressure**
- Fortune 100 desk workers: two years earlier, policies were 78% hybrid and 5% five-days in-office. Now they are 41% hybrid and 54% fully in-office. — [Fortune, Jul 2025](https://fortune.com/2025/07/18/return-to-office-hybrid-work-fortune-100-companies/) (search summary)
- A ResumeBuilder survey of 978 leaders found 3 in 10 companies plan to eliminate remote work by 2026. 13% plan to add in-office days; 5% plan to reduce them. — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2025/10/13/3-in-10-companies-say-they-will-eliminate-remote-work-by-2026/170807/) (search summary)
- Wharton: true remote "remains a trivial part of the U.S. scene, mainly confined to smaller tech companies and some individual contributor roles". — [Knowledge at Wharton](https://knowledge.wharton.upenn.edu/opinion/opinion-not-evidence-is-driving-rto-decisions/) (search summary)
- Instagram required US staff in the office five days a week from Feb 2026. — [Axios](https://www.axios.com/local/boston/2025/12/04/workplace-hybrid-office-mandate-trends) (search summary)

**What the live boards show (my counts, 2026-12-21)**

Postings with "Remote" in the location or workplace field:

| Company | Remote / total postings | Notes |
|---|---|---|
| Samsara | 272 / 308 | [board](https://job-boards.greenhouse.io/embed/job_board?for=samsara) |
| Life360 | 35 / 37 | [board](https://job-boards.greenhouse.io/life360) |
| Jiga | 7 / 7 | [board](https://jobs.ashbyhq.com/jiga) |
| Oura | 30 / 97 | [board](https://job-boards.greenhouse.io/oura) |
| Fictiv | 26 / 100 | [board](https://job-boards.greenhouse.io/fictiv) |
| Tonal | 11 / 25 | None in design or hardware. [board](https://jobs.ashbyhq.com/tonal) |
| Quince | 9 / 145 | [board](https://job-boards.greenhouse.io/quince) |
| Whoop | 3 / 77 | Every hardware, NPI and ID role is on-site in Boston. [board](https://jobs.ashbyhq.com/whoop) |
| Plaud | 3 / 58 | [board](https://jobs.ashbyhq.com/plaud) |
| Span | 3 / 38 | [board](https://jobs.ashbyhq.com/span) |
| Eight Sleep | 2 / 31 | [board](https://jobs.ashbyhq.com/eightsleep) |
| Sesame | 1 / 18 | [board](https://jobs.ashbyhq.com/sesame) |
| SimpliSafe | 1 / 41 | [board](https://job-boards.greenhouse.io/simplisafe) |
| Fellow | 0 / 13 | [board](https://jobs.ashbyhq.com/fellowproducts) |
| Peloton | 0 / 50 | [board](https://job-boards.greenhouse.io/embed/job_board?for=peloton) |
| Nanit | 0 / 8 | [board](https://job-boards.greenhouse.io/embed/job_board?for=nanit) |

**Built In remote search, 2026-12-21**
- "industrial designer" returned only **4** remote postings: Array Marketing, Atari, ZURU and Kids2.
- "CMF designer", "color material finish", "model maker", "furniture designer", "housewares", "toy designer" and "sourcing Asia" returned **0**. — [Built In remote search](https://builtin.com/jobs/remote?search=industrial%20designer)
- Supplier development, supplier quality and sourcing returned many remote or "In-Office or Remote" results, mostly at aerospace, electrical and medtech firms (Eaton, Honeywell, Aerospace Corp, NVIDIA, Stryker, WD-40). — [Built In "supplier development"](https://builtin.com/jobs/remote?search=supplier%20development); [Built In "sourcing manager"](https://builtin.com/jobs/remote?search=sourcing%20manager)

**How "Remote (US)" eligibility is worded (verbatim patterns from postings)**
- **State whitelist.** Fictiv (now "MISUMI Americas"): "continuing to expand our remote US workforce. Applicants from the following states are eligible…". The list has 33 jurisdictions, including CA, WA, OR, CO, TX, NY, MA, IL, NC, GA, AZ, NV and UT. — [Fictiv Strategic Program Manager](https://job-boards.greenhouse.io/fictiv/jobs/8614076002)
- **Country-wide.** Samsara: "This is a remote position open to candidates residing in the United States." — [Samsara Supply Chain Program Manager](https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8327792)
- **Near named cities.** Legrand: "REMOTE – must be located near one of these cities – Lebanon, TN, Canonsburg, PA, Anaheim, CA OR Arvada, CO", plus 30–50% travel. — [Built In / Legrand SDE](https://builtin.com/job/supplier-development-engineer/11927618)
- **City or remote.** WD-40: "San Diego, CA or Remote (US)… does not offer visa sponsorship", up to 30% travel. — [Built In / WD-40](https://builtin.com/job/strategic-sourcing-category-manager-packaging/12965074)
- **Time-zone rules:**
  - Array Marketing: "a remote role based in the USA, working Eastern Time hours". — [Built In / Array](https://builtin.com/job/creative-industrial-designer/13167308)
  - Jiga: "A few hours of daily overlap with GMT+3 working hours". — [Jiga Quality Lead](https://jobs.ashbyhq.com/jiga/4862c14b-15d9-4ef9-8419-55b9ce77a848)
- **Citizenship or US-person rules:**
  - Jiga Quality Lead: "US citizen based in the US". The candidate is **not eligible**.
  - Jiga VP Supply Chain: "Are a US person (ITAR) based in the US". A permanent resident qualifies. — [Jiga VP Supply Chain](https://jobs.ashbyhq.com/jiga/ac028c44-7b19-471b-8d25-9e1154d9a83e)
- **Location-tiered pay inside one remote posting:**
  - Oura Procurement Operations Manager: Region 1 $124–146K, Region 2 $106–125K, Region 3 $99–117K, "based on your US location". — [Oura](https://job-boards.greenhouse.io/oura/jobs/4515547009)
  - Samsara: "range… spans approved pay zones… Your primary work location determines the range". — [Samsara](https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8384192)
- **Travel attached to remote roles:**
  - Fictiv Customer Quality Engineer: up to 50%. — [Fictiv CQE](https://job-boards.greenhouse.io/fictiv/jobs/8631132002)
  - Samsara Ops PM manager: up to 20% international. — [Samsara](https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8358633)
  - Kids2 Principal ID: "Travel to Asia… 2 times a year is required". — [Built In / Kids2](https://builtin.com/job/principal-industrial-designer-us/9463237)
  - Eyewear PD manager: 20%. — [Built In / Strategic Retail Partners](https://builtin.com/job/eyewear-product-development-manager/13392184)

**Typical posted pay for remote-eligible roles in the target families (from the postings above)**

| Role family | Remote-eligible examples (base, USD) |
|---|---|
| Industrial designer | Atari $90–100K; ZURU $120–140K (office-first, see caveat); Vesta Home Sr Product Designer (furniture/lighting) $120–150K, May 2026 (search summary) |
| Product/manufacturing design engineer | Fictiv Sr Manufacturing Engineer (DFM/costing) $108–129K; Samsara Staff Product Design Engineer $220–275K (hybrid SF, not remote) |
| Program manager (NPI/ops/strategic) | Fictiv SPM $105–150K / $123–145K; Samsara SC PM $97–147K, Sr SC PM $112–169K, Manager Ops PM $126–211K; Skylight Director HW PM $200–240K (Feb 2026, search summary) |
| Supplier development / quality | Legrand SDE $130–140K; Eaton SDE $113–165K (actually hybrid); Fictiv CQE $90–130K; NVIDIA Sr SQE $142.5–279.5K |
| Sourcing / procurement | Quince Sr Mgr Global Procurement (Hard Home) $164–240K; Samsara Sr Global Supply Mgr (Mechanicals) $112–188K; Oura $99–146K by region; WD-40 $105–122K; Cofactr Director Supplier Dev $141–245K |
| Color/CMF-adjacent | Quince Associate Color Developer – Home $81–105K ("United States") |

**Salary benchmarks (not remote-specific; sources conflict)**
- Industrial designer, US average: $116,043 per Salary.com (Apr 2026); $90,049 per Indeed (June 2026); $68,392 per PayScale. — [Salary.com](https://www1.salary.com/Industrial-Designer-salaries.html); [Indeed](https://www.indeed.com/salaries/industrial-designer-Salaries); [PayScale](https://www.payscale.com/research/US/Job=Industrial_Designer/Salary) (search summaries)

### Inferences
- For a role that survives a move, the most realistic targets are **sourcing, supplier development, NPI/operations program management and quality at hardware or consumer-goods companies**. Pure ID and design-engineering roles are rarely fully remote. When they are, they tend to be at smaller brands (Atari, Kids2, Array), sit at the junior-to-mid pay range ($90–140K), and carry Asia travel.
- The candidate's Asia factory experience is exactly what the remote sourcing and SDE postings ask for: "suppliers and JDM/ODM manufacturing partners in Asia" (Samsara), Chinese fluency preferred (Fictiv CQE), Asia travel (Kids2, Fellow).
- State whitelists can break continuity. Before accepting an offer, confirm that the likely 2029 destination state is on the employer's list.

### Gaps
- I found no hardware-, ID- or manufacturing-specific remote share. IDSA and Coroflot 2026 salary surveys were not found.
- Pay ranges come from individual postings, not a survey.

---

## Organizations

Continuity after a move within the US:
- **High** = posted "Remote – US" in a target family with no narrow location rule.
- **Medium** = remote with restrictions (state list, near-city rule, heavy travel), a role family that is only adjacent, or a remote-first company with sparse current openings.
- **Low** = on-site or hybrid only. Listed for contrast and to avoid wasted applications.

(BK) = background knowledge, not verified this session.

### A. High continuity: remote-US postings in target families

**1. Samsara**
- **HQ / offices:** San Francisco HQ (1 De Haro St, per posting); remote staff across the US.
- **Sector / what it does:** Industrial IoT. Connected-operations hardware (vehicle gateways, cameras, sensors) plus a cloud platform.
- **Why it fits:** Ships rugged hardware through Asian JDM/ODM partners. Posts remote supply, NPI-ops and program roles that call for Asia supplier management.
- **Titles to target:** Senior Global Supply Manager – Mechanicals; (Senior) Supply Chain Program Manager; Manager, Operations Program Management (NPI); Product Design Engineer (hybrid).
- **Workplace policy:** Remote-friendly. 272 of 308 postings list a "Remote" location. The design-engineering role is hybrid, 3 days a week in SF (Tue–Thu).
- **Continuity: High** for supply and program roles; Low for the hybrid PDE role.
- **Postings:**
  - Sr Global Supply Manager – Mechanicals, Remote-US, posted 2026-11-25, $111,562–$187,500. Requires managing "suppliers and JDM/ODM manufacturing partners in Asia" and international travel. — [posting](https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8384192)
  - Sr Supply Chain Program Manager, Remote-US, 2026-11-23, $111,562–$168,750. — [posting](https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8393540)
  - Supply Chain Program Manager, Remote-US, 2026-11-11, $97,282–$147,150. — [posting](https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8327792)
  - Manager, Operations Program Management, Remote-US, 2026-11-06, $125,545–$211,000. Leads a "global Operations Program Management team based in North America and Asia to develop and launch new hardware products"; up to 20% travel; requires an engineering or supply-chain bachelor's. — [posting](https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8358633)
  - Staff Product Design Engineer, "Remote – SF Bay Area; San Francisco" but the text says hybrid 3 days in SF, 2026-01-27, $220–275K. Needs 12+ years and a BSME. — [posting](https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=7525300)
- **Careers:** https://www.samsara.com/company/careers (board: https://job-boards.greenhouse.io/embed/job_board?for=samsara)

**2. Quince**
- **HQ / offices:** Bay Area (UX roles in Palo Alto; merchandising in SF, per postings); sourcing teams in China, Vietnam, India and Turkey.
- **Sector / what it does:** DTC "factory-direct" retailer of apparel, home goods, furniture and lighting.
- **Why it fits:** A Hard Home category (furniture, lighting, kitchen) with clean-sheet costing and Asian supplier negotiation, which matches the candidate's furniture and dishware background.
- **Titles to target:** Sr Manager, Global Procurement (Hard Home); Color Developer – Home; Product Development Manager; Sourcing Manager (Lighting).
- **Workplace policy:** Mixed. The Hard Home procurement role is "United States, Remote". Many sourcing roles sit in Asia.
- **Continuity: High** for the remote procurement role; Medium overall.
- **Postings:**
  - Sr Manager, Global Procurement (Hard Home), United States Remote, posted 2026-09-23, $164,000–$240,000. Clean-sheet costing, T1/T2 supplier RFPs, "700 bps product cost reductions". — [posting](https://job-boards.greenhouse.io/quince/jobs/5416498008)
  - Associate Color Developer – Home, "United States", 2026-12-14, $81–105K. Textile lab dips; adjacent to CMF. — [posting](https://job-boards.greenhouse.io/quince/jobs/5490674008)
  - Creative Strategy Director – Kids & Baby or Furniture & Lighting, remote US, 2026-12-10, $143–216K. Marketing, not a fit, but it shows the furniture & lighting category is growing. — [Built In](https://builtin.com/job/creative-strategy-director-kids-baby-or-furniture-lighting/13148964)
- **Careers:** https://job-boards.greenhouse.io/quince

**3. Fictiv (now part of MISUMI Americas)**
- **HQ / offices:** San Francisco origin (BK); remote US workforce; offices in India and China (per postings).
- **Sector / what it does:** Digital manufacturing marketplace: CNC, injection molding and sheet metal through a global supplier network.
- **Why it fits:** DFM, costing, program management and customer quality work with Asian suppliers, remote.
- **Titles to target:** Strategic Program Manager; Senior Manufacturing Engineer (Remote); Customer Quality Engineer.
- **Workplace policy:** Remote-friendly with a state whitelist (33 jurisdictions including CA). Postings say "MISUMI Americas is continuing to expand our remote US workforce."
- **Continuity: High**, as long as the future state is on the list.
- **Postings:**
  - Strategic Program Manager, Remote-USA, posted 2026-07-05, $105–150K. — [posting](https://job-boards.greenhouse.io/fictiv/jobs/8614076002)
  - Strategic Program Manager – Boston, Remote-USA, 2026-10-23, $123–145K. — [posting](https://job-boards.greenhouse.io/fictiv/jobs/8900378002)
  - Senior Manufacturing Engineer (Remote), 2026-10-28, $108–129K. Reviews CAD for DFM and costing; "4-year ME degree or equivalent technical training". — [Greenhouse](https://job-boards.greenhouse.io/fictiv/jobs/8922866002); [Built In](https://builtin.com/job/senior-manufacturing-engineer-remote/11954340)
  - Customer Quality Engineer, Remote-USA, 2026-07-14, $90–130K. "Chinese language fluency is a preferred additional skill"; up to 50% travel. — [posting](https://job-boards.greenhouse.io/fictiv/jobs/8631132002)
- **Careers:** https://job-boards.greenhouse.io/fictiv

**4. Atari**
- **HQ / offices:** Remote US role; corporate HQ outside the US (BK).
- **Sector / what it does:** Consumer electronics, retro gaming hardware and accessories.
- **Why it fits:** Is building an internal product design team. Needs hands-on prototyping, plastics, DFM and vendor coordination.
- **Titles to target:** Industrial Designer.
- **Workplace policy:** "Remote — candidates must be currently based in the United States."
- **Continuity: High.**
- **Postings:** Industrial Designer, remote US, posted 2026-12-07, $90–100K, "1–3 years of consumer product development experience". This is junior relative to the candidate. — [Built In](https://builtin.com/job/industrial-designer/12939259)
- **Careers:** via Built In listing.

**5. Array Marketing**
- **HQ / offices:** Toronto-area office (per posting); US remote staff.
- **Sector / what it does:** Retail displays and merchandising fixtures for prestige beauty and wellness brands.
- **Why it fits:** 3D fixture and furniture-like design for manufacture, close to the candidate's furniture and architectural-product background.
- **Titles to target:** Creative Industrial Designer.
- **Workplace policy:** "This is a remote role based in the USA, working Eastern Time hours"; occasional visits to the Toronto office are an asset.
- **Continuity: High.** The ET-hours rule is a drawback from California.
- **Postings:** Creative Industrial Designer, posted 2026-12-11, entry level, pay not listed. — [Built In](https://builtin.com/job/creative-industrial-designer/13167308)
- **Careers:** via Built In.

**6. Kids2**
- **HQ / offices:** Atlanta (BK). The posting's address shows Rhode Island and New York.
- **Sector / what it does:** Baby and toddler products and toys.
- **Why it fits:** ID for mass-produced consumer goods with Asian factories.
- **Titles to target:** Principal Industrial Designer – US.
- **Workplace policy:** Tagged remote on Built In; "Travel to Asia… 2 times a year is required". Requires an ID/product design degree. That could be a hard filter for a sociology BA, so check before applying.
- **Continuity: High** if truly remote. The remote status was not confirmed on Kids2's own site.
- **Postings:** posted 2026-08-06 (reposted). — [Built In](https://builtin.com/job/principal-industrial-designer-us/9463237)

**7. Jiga**
- **HQ / offices:** Remote-first; team overlaps with GMT+3; regional supply teams in the US and Asia, including Vietnam (per posting).
- **Sector / what it does:** Manufacturing sourcing platform for machined parts, increasingly aerospace and defense.
- **Why it fits:** Supplier development, qualification and Asian supply-base work.
- **Titles to target:** VP Supply Chain; Quality Lead.
- **Workplace policy:** "Our culture: Remote-first." All 7 postings are remote.
- **Continuity: High**, but check eligibility per role:
  - VP Supply Chain: "US person (ITAR)". A permanent resident qualifies, but the role is very senior and A&D-focused.
  - Quality Lead: "US citizen". The candidate is **not eligible**.
- **Postings:** — [VP Supply Chain](https://jobs.ashbyhq.com/jiga/ac028c44-7b19-471b-8d25-9e1154d9a83e); [Quality Lead](https://jobs.ashbyhq.com/jiga/4862c14b-15d9-4ef9-8419-55b9ce77a848). Posting dates were not exposed.
- **Careers:** https://jobs.ashbyhq.com/jiga

**8. Cofactr**
- **HQ / offices:** Remote US.
- **Sector / what it does:** Electronics supply chain and component procurement platform.
- **Why it fits:** Supplier development and partnerships. The focus is electronic components, which is a stretch for a furniture and dishware background.
- **Titles to target:** Director of Supplier Development & Partnerships.
- **Workplace policy:** Remote (TELECOMMUTE, USA).
- **Continuity: High.**
- **Postings:** posted 2026-12-05, $141,463–$244,612; travel to supplier sites. — [Built In](https://builtin.com/job/director-supplier-development-partnerships/12912191)

**9. Framework Computer**
- **HQ / offices:** San Francisco and Taipei offices.
- **Sector / what it does:** Repairable, modular laptops.
- **Why it fits:** A hardware team of 20+ that works with Taiwanese ODMs. Hardware PM and operations roles are remote-eligible.
- **Titles to target:** Hardware Product Manager; NPI / operations; mechanical roles (watch the board).
- **Workplace policy:** "A remote-first company". The leadership "Head of Hardware" role prefers hybrid in SF or Taipei. An RMA/logistics role is remote US with a Bay Area or LA preference. — [Rippling: Head of Hardware](https://ats.rippling.com/framework/jobs/98001db9-c0b1-48a7-a8ae-f6b731489995); [Built In SF: RMA role](https://www.builtinsf.com/job/rma-logistics-operations-specialist/8916430) (search summaries)
- **Continuity: High** (remote-first), but openings are sparse.
- **Postings:** Senior Hardware Product Manager, remote, $135–205K (Jooble, undated; search summary). — [Jooble](https://jooble.org/jdp/2710275079626796)
- **Careers:** https://jobs.frame.work/ (says it posts only on its own site and a few named boards). Not fetched this session.

**10. Jabil (Jabil Design & Advanced Services, "JDAS")**
- **HQ / offices:** Many US sites; Austin listed (per posting). Global contract manufacturer.
- **Sector / what it does:** Contract manufacturing (EMS) plus design services.
- **Why it fits:** Remote customer-facing technical and program leadership that sells "Product Design & Development… Advanced Manufacturing… Global Operations".
- **Titles to target:** Technical Business Unit Manager; NPI program roles.
- **Workplace policy:** Remote US for the TBUM role; another NPI role "supports a hybrid or remote work schedule depending on organizational needs". — [NPI HW Systems Eng Mgr](https://builtin.com/job/npi-hardware-systems-engineering-manager/12869941)
- **Continuity: High / Medium.**
- **Postings:** Technical Business Unit Manager – JDAS, remote US, posted 2026-12-19, $115.5–207.9K; travel up to 30%; requires an engineering or CS bachelor's. — [Built In](https://builtin.com/job/technical-business-unit-manager-jdas/13803421)

**11. Oura**
- **HQ / offices:** Offices in San Francisco, San Diego and Los Angeles "for those who prefer hybrid"; HQ in Finland (BK).
- **Sector / what it does:** Smart ring wearables.
- **Why it fits:** A consumer hardware brand with remote-US procurement and hardware-quality analytics roles. Hardware engineering and design roles are hybrid in SF.
- **Titles to target:** Procurement / sourcing; Engineering Program Manager (hybrid SF); Packaging Product Design Engineer (hybrid SF).
- **Workplace policy:** Remote-friendly for some functions (30 of 97 postings remote); hybrid for hardware.
- **Continuity: High** for remote procurement roles; Low for the hybrid SF hardware roles. Those are reachable from Monterey 2–3 days a week but not after a move.
- **Postings:**
  - Procurement Operations Manager, Remote-US, posted 2026-11-23, pay by region $99–146K. — [posting](https://job-boards.greenhouse.io/oura/jobs/4515547009)
  - Senior Packaging Product Design Engineer, Hybrid SF, 2026-11-25. — [posting](https://job-boards.greenhouse.io/oura/jobs/4519420009)
  - Staff System Engineering Program Manager, Hybrid SF, 2026-11-06. — [posting](https://job-boards.greenhouse.io/oura/jobs/4484061009)
- **Careers:** https://job-boards.greenhouse.io/oura

**12. WD-40 Company**
- **HQ / offices:** San Diego HQ (per posting).
- **Sector / what it does:** Consumer and industrial maintenance products.
- **Why it fits:** Packaging sourcing with contract manufacturers. Only adjacent to the candidate's design background.
- **Titles to target:** Strategic Sourcing Category Manager.
- **Workplace policy:** "San Diego, CA or Remote (US)".
- **Continuity: High.**
- **Postings:** posted 2026-12-08, $105–122K plus 10–15% profit-sharing; up to 30% travel (US, Mexico, Brazil). — [Built In](https://builtin.com/job/strategic-sourcing-category-manager-packaging/12965074)

**13. Zoo (Zoo Design Studio; formerly KittyCAD) — design-tool category**
- **HQ / offices:** Los Angeles (per posting).
- **Sector / what it does:** Code-based and AI CAD ("Design Studio").
- **Why it fits:** Hires designers and DFM-minded engineers remotely. The current Designer role is UI, brand and tutorial work, not ID.
- **Titles to target:** Designer; Design-for-Manufacturing roles.
- **Workplace policy:** "Los Angeles… ; Remote- US".
- **Continuity: High**, but fit is Medium.
- **Postings:**
  - Designer, posted 2026-12-10, $125–165K; Figma, design system, tutorials. — [posting](https://job-boards.greenhouse.io/embed/job_app?for=zoo&token=4762540005)
  - Senior Software Engineer, Design for Manufacturing, 2026-12-01, LA / Remote-US. A software role. — [board](https://job-boards.greenhouse.io/embed/job_board?for=zoo)

### B. Medium continuity: remote with restrictions, adjacent families, or uncertain current status

**14. Legrand (North America)**
- **HQ / offices:** Remote roles must be near Lebanon TN, Canonsburg PA, Anaheim CA or Arvada CO.
- **Sector / what it does:** Electrical and data-center infrastructure. Legrand also owns lighting and AV-furniture brands (BK).
- **Titles to target:** Supplier Development Engineer.
- **Postings:** posted 2026-10-27, $130–140K plus bonus; 30–50% travel. — [Built In](https://builtin.com/job/supplier-development-engineer/11927618)
- **Continuity: Medium** (near-city rule).

**15. Astrohaus (Freewrite)**
- **HQ / offices:** Detroit (per Wellfound); 1–10 employees.
- **Sector / what it does:** Design-led distraction-free writing devices.
- **Titles to target:** Member of Technical Staff, Consumer Hardware Engineer.
- **Workplace policy:** Wellfound remote config "ONSITE_OR_REMOTE".
- **Postings:** posted 2026-12-14, $140–185K. — [Wellfound job](https://wellfound.com/jobs/5314902-member-of-technical-staff-consumer-hardware-engineer); [Wellfound remote hardware list](https://wellfound.com/role/r/hardware-engineer)
- **Continuity: Medium–High.** Startup risk; the job description was not read.

**16. SharkNinja**
- **HQ / offices:** Needham, MA (and London).
- **Sector / what it does:** Household appliances.
- **Titles to target:** Program Manager (NPD); Product Design Engineer.
- **Workplace policy:** Unclear and conflicting.
  - Built In tags several roles as remote: PD Engineer ($74–115K, 2026-11-25), Program Manager – Home Environment ($62.4–120K, 2026-07-25), Program Manager – Shark Corded ($75–149.5K, 2026-01-04).
  - But the PD Engineer text says "Location: Needham, Massachusetts (US) or Battersea, London (UK)". — [PD Engineer](https://builtin.com/job/product-design-engineer/12481089); [PM Home Environment](https://builtin.com/job/program-manager-home-environment/9709123); [PM Shark Corded](https://builtin.com/job/program-manager-shark-corded/8044892)
- **Continuity: Low–Medium.** Treat the remote tags as unverified.

**17. Skylight (digital frames and calendars)**
- **Postings:** Director, Hardware Program Management, remote, full-time, posted 2026-02-23, $200–240K (search summary). The Workable page now returns 404, so the role is likely filled. — [Workable](https://apply.workable.com/skylight-frame/jobs/view/7B9E72BB5D.md)
- **Continuity: Medium.** It shows the company hires hardware PMs remotely; watch for new openings.

**18. Vesta Home**
- **Sector / what it does:** Furniture, lighting, textiles and décor collections (search summary).
- **Postings:** Senior Product Designer (furniture, lighting, textiles, décor), remote, full-time, posted 2026-05-13, $120–150K. The Workable page now returns 404. — [Workable](https://apply.workable.com/vestahome/jobs/view/0240CC8289.md) (search summary)
- **Continuity: Medium.** A rare remote furniture product-design employer; watch for new openings.

**19. MillerKnoll (Herman Miller, Knoll, DWR, Colebrook Bosson Saunders)**
- **HQ / offices:** Zeeland/Holland MI; Stamford CT.
- **Sector / what it does:** Contract and residential furniture.
- **Remote evidence:**
  - Ancillary Solutions Designer (Strategic Response Team), remote US, $89–112K. A sales-support design role, date unclear. — [Built In Boston](https://www.builtinboston.com/job/ancillary-solutions-designer/4083203) (search summary)
  - Senior Product Designer in the Global Design Studio, Holland MI, $89–112K, no remote designation. — [Built In](https://builtin.com/job/senior-product-designer/4083329) (search summary)
- **Continuity: Medium–Low.** Core product design and development is on-site in MI or CT. The Workday board was not fetchable.

**20. Lovevery**
- **HQ / offices:** Boise, ID; typical time on-site is 4 days a week.
- **Sector / what it does:** Developmental toys.
- **Remote evidence:** The structural packaging development team "is remote and can be based anywhere in the United States". Physical Product Engineer and Associate Product Development are Boise on-site, "remote… will not be considered". — [Built In listing](https://builtin.com/job/manager-product-development-physical-products/8603241); [Lovevery careers](https://careers.lovevery.com:443/p/3b2ed02b881d-associate-product-development) (search summaries; dates unclear)
- **Continuity: Medium** for packaging; Low for product development.

**21. Owlet**
- **Remote evidence:** Senior Product Designer (UX), United States Remote, posted 2025-12-17. Senior Product Manager (camera line), remote US. — [Remote Rocketship](https://www.remoterocketship.com/company/owletcare/jobs/senior-product-designer-united-states-remote/); [Rippling](https://ats.rippling.com/owlet/jobs/b10115e1-c4eb-4cc0-9b64-96f2524c113f) (search summaries)
- **Current board:** The Lever board `owletcare` showed 0 postings on 2026-12-21. — [Lever](https://jobs.lever.co/owletcare)
- **Continuity: Medium.** No current hardware or ID openings were seen.

**22. OWC (Other World Computing)**
- **Remote evidence:** Program Manager, remote (United States), "familiarity with consumer hardware or storage-related product ecosystems". Undated. — [Rippling](https://ats.rippling.com/owc/jobs/81b40e26-972b-4e42-8bca-fb5c6fd9bd2e) (search summary)
- **Continuity: Medium.**

**23. Strategic Retail Partners**
- **Location:** Denver, per Built In.
- **Postings:** Eyewear Product Development Manager, posted 2026-12-15, $100–120K; 20% travel; requires 7 years of eyewear experience and an ID/product-design degree. — [Built In](https://builtin.com/job/eyewear-product-development-manager/13392184)
- **Workplace policy:** Built In tags it "In-Office or Remote"; the description does not mention remote.
- **Continuity: Medium.** Weak fit because of the eyewear requirement.

**24. NVIDIA**
- **Postings:** Senior Supplier Quality Engineer, tagged Remote (Texas), posted 2026-12-17, $142.5–279.5K. Board- and system-level supplier quality. — [Built In](https://builtin.com/job/senior-supplier-quality-engineer/13707850)
- **Continuity: Medium.** Electronics-heavy, so fit is low.

**25. Slate Auto**
- **Postings:** Senior Supplier Quality Engineer – Interior, tagged remote US, posted 2026-12-03. Interior trim supplier quality, which is CMF-adjacent; requires an "Engineering Degree or equiv." — [Built In](https://builtin.com/job/senior-supplier-quality-engineer-interior/12797513)
- **Continuity: Medium.** The remote tag is unverified on Slate's own board.

**26. Life360 (Tile, Jiobit hardware)**
- **Workplace policy:** Remote-first: 35 of 37 postings list Remote USA or Canada.
- **Postings:** Staff Technical Program Manager, Remote USA, posted 2026-12-08. Hardware work is limited: a hardware test lab manager role is on-site in Fremont, CA. — [board](https://job-boards.greenhouse.io/life360)
- **Continuity: High** for any role there, but **few target-family roles**.

**27. APA – The Engineered Wood Association**
- **Postings:** Japanese Agriculture Standard (JAS) Quality Analyst, "Fully Remote" (Tacoma, WA), bilingual Japanese/English, technical certification required. — [Paylocity](https://recruiting.paylocity.com/Recruiting/Jobs/Details/3569840) (search summary; date unknown)
- **Continuity: Medium.** A niche: Japanese plus wood products.

### C. Low continuity (on-site or hybrid). Included so they can be deprioritized for the "survive the move" goal

| # | Organization | Evidence (2026-12-21) | Continuity |
|---|---|---|---|
| 28 | Whoop (Boston) | Every ID, NPI, mechanical and HW PM role is "Boston, MA, OnSite": Senior Industrial Design Lead, Technical Program Manager (NPI), Staff HW Engineering PM. — [board](https://jobs.ashbyhq.com/whoop) | Low |
| 29 | Eight Sleep (SF/NY) | Engineering Program Manager, SF on-site, $160–230K; Sr/Staff Mechanical Engineer, SF on-site, $140–240K. — [board](https://jobs.ashbyhq.com/eightsleep) | Low |
| 30 | Fellow (SF) | Sr Product Design Engineer, SF on-site, $190–210K, "regular evening calls with… partners in Asia" and travel once or twice a quarter. Supplier Quality Manager is based in China. — [posting](https://jobs.ashbyhq.com/fellowproducts/e8108252-e3a3-4e44-bd20-3b89f9b80339) | Low (Bay Area hybrid option only) |
| 31 | Span (SF) | NPI Operations Program Manager, SF, $150–170K. — [posting](https://jobs.ashbyhq.com/span/e58314b4-b59b-4863-8f09-1977cc2de6fe) | Low |
| 32 | Plaud (SF/Shenzhen) | Senior Industrial Designer, SF Hybrid. Hardware PM and NPI roles are on-site in Shenzhen. — [board](https://jobs.ashbyhq.com/plaud) | Low |
| 33 | Sesame (SF/Bellevue) | Eyewear Designer, SF on-site, $175–280K; NPI Engineer in Taipei. — [board](https://jobs.ashbyhq.com/sesame) | Low |
| 34 | Peloton | 0 of 50 remote. Product quality and test roles are in Woodinville WA, NY and Taiwan. — [board](https://job-boards.greenhouse.io/embed/job_board?for=peloton) | Low |
| 35 | SimpliSafe (Boston) | Industrial Designer II and Sr Sourcing Manager – Contract Manufacturing are both in Boston. — [board](https://job-boards.greenhouse.io/simplisafe) | Low |
| 36 | Nanit; Aura Frames | All Nanit roles are NY (Hybrid). Aura roles are NYC/SF. — [Nanit](https://job-boards.greenhouse.io/embed/job_board?for=nanit); [Aura](https://job-boards.greenhouse.io/embed/job_board?for=aura) | Low |
| 37 | ZURU (Tech / Toy) | Industrial Designer (architectural products for a BIM-to-build system), $120–140K, El Segundo. The posting says "office-first by design… most roles are office-based", despite Built In's "Remote" tag. — [Built In](https://builtin.com/job/zuru-group-open-close/11806943) | Low |
| 38 | Williams-Sonoma (Pottery Barn, West Elm, Rejuvenation, Schoolhouse) | Most design, technical-design and sourcing roles are on-site in SF Mon–Thu with remote Friday. One Associate Designer – B2B listing is remote, $60–69K. — [RemoteJobs.org](https://remotejobs.org/remote-jobs/associate-designer-b2b-williams-sonoma); [Simplify (Technical Designer)](https://simplify.jobs/p/2d597156-eb28-4b23-8052-44965c2ff029/Technical-Designer) (search summaries) | Low (but Bay Area hybrid is reachable from Monterey) |
| 39 | Haworth (Holland MI) | Product engineer roles on-site. A Senior Design Engineer posting explicitly offers no remote or hybrid. — [Haworth careers](https://careers.haworth.com/job/Senior-Design-Engineer/21699-en_US/) (search summary) | Low |
| 40 | HNI + Steelcase | HNI completed its $2.2B purchase of Steelcase on Dec 10, 2025. Steelcase stays HQ'd in Grand Rapids. HNI is targeting $120M of synergies. — [Woodworking Network](https://www.woodworkingnetwork.com/management/fdmc-300/hni-completes-22b-acquisition-steelcase-creating-58-billion-furniture-giant); [Crain's Grand Rapids](https://www.crainsgrandrapids.com/news/manufacturing/steelcase-integration-on-track-for-120m-in-synergies-hni-says) (search summaries). No remote design roles found. | Low / unverified |
| 41 | iRobot | Filed a pre-packaged Chapter 11 in Dec 2025. Emerged Jan 2026 wholly owned by Shenzhen Picea Robotics; engineering and product development stay in Bedford MA. — [The Robot Report](https://www.therobotreport.com/irobot-emerges-from-chapter-11-picea-u-s-subsidiary/) (search summary) | Low / unverified |
| 42 | Instrumental | Mechanical Design Engineer: requires Mandarin; "regular onsite work at customer factories across Taiwan" plus travel to the Palo Alto HQ. A Taiwan-based field role, not US-remote. — [Built In](https://builtin.com/job/mechanical-design-engineer/12171980) | Low (from the US) |
| 43 | Eaton; HPE; Delta Galil | Built In tags them remote, but the text says otherwise: Eaton SDE (Plastics & Molding, $113–165K) is "a hybrid position" at six named sites; HPE NPI Program Manager is "Onsite"; Delta Galil Production & Sourcing Manager is "hybrid, 4 days in our NJ office". — [Eaton](https://builtin.com/job/supplier-development-engineer-plastics-molding/12252151); [HPE](https://builtin.com/job/new-product-introduction-npi-program-manager/11534944); [Delta Galil](https://builtin.com/job/manager-production-sourcing/13012001) | Low |

### D. Design-tool companies (only those not covered elsewhere)

| Company | Evidence (2026-12-21) | Continuity |
|---|---|---|
| Shapr3D | All 3 postings on-site in Budapest. — [board](https://jobs.ashbyhq.com/shapr3d) | Low |
| Gravity Sketch | US remote Enterprise CSM (Northwest Coast); Automotive Design Consultant in Detroit. — [board](https://jobs.ashbyhq.com/gravitysketch) | Medium for customer-facing domain-expert roles |
| Vizcom | Brand Designer, SF Hybrid; 1 of 9 postings remote. — [board](https://jobs.ashbyhq.com/vizcom) | Low |
| Backflip | Only a remote Account Executive. — [board](https://jobs.ashbyhq.com/backflip) | n/a |
| Zoo | See #13 | High |

nTop, Onshape, Plasticity and Spline boards were not found on the allowed ATS hosts.

### Inferences
- Of roughly 43 organizations checked, about 13 show current or recent remote-US postings in a target or adjacent family: Samsara, Quince, Fictiv, Atari, Array, Kids2, Jiga, Cofactr, Framework, Jabil, Oura, WD-40 and Zoo. The closest fits are **Samsara** (supply or ops-PM), **Quince** (Hard Home procurement), **Fictiv/MISUMI** (program management and DFM, with Chinese a plus) and **Atari/Array/Kids2** (ID). Atari and Array are pitched below the candidate's seniority.
- Consumer-hardware brands with strong design teams (Whoop, Eight Sleep, Fellow, Plaud, Sesame, Peloton, SimpliSafe) keep design, NPI and mechanical work on-site. During 2027–2029 they would only make sense as Bay Area hybrid jobs, with a planned switch or a negotiated remote arrangement before the move.
- Furniture and home DTC brands rarely post on Greenhouse or Ashby. The ones found (Brooklinen, Parachute, Ruggable, In Common With) posted no remote design or development roles. Remote furniture and lighting design roles show up mainly on niche boards (Business of Home, Workable-hosted listings) and are often contract or freelance.

### Gaps
- I could not read the live boards for Framework (Rippling), Particle, Wyze, Ember, Hydrow, Sonos, Snap, Anker, Logitech, Lovesac, Floyd, Burrow, Article, Our Place, Caraway, Great Jones, Material, Hem, MillerKnoll and Steelcase/HNI (Workday). Their ATS hosts were not allowed or their slugs were not found.
  - Particle: a search found no current postings. An aggregator says it is "remote-friendly" (unverified). — [Particle jobs](https://particle.io/jobs); [remotejobs.org](https://remotejobs.org/companies/particle-remote-jobs)
- Product-development consultancies:
  - Teague's only ID role is in Seattle. — [Teague](https://job-boards.greenhouse.io/teague/jobs/4731037006)
  - A Smart Design "Senior Industrial Designer – Remote" listing was seen only in a search summary of a Coroflot-powered aggregator. — [Tallo](https://tallo.com/talent/job/senior-industrial-designer-2c8b7830)
  - I could not verify remote roles at Bresslergroup, Kablooe, Simplexity or Enventys.
- I found no US remote role that explicitly asks for Japanese in a design or manufacturing function, apart from the APA JAS role.
  - MISUMI USA's bilingual Japanese Associate Product Manager is in Schaumburg, IL and San Francisco, not remote. — [Recruiter.com](https://jobs.recruiter.com/jobs/11293491629-associate-product-manager-bilingual-japanese-english) (search summary)
  - A Kymeta Supplier Development Engineer posting is described in conflicting ways: "fully remote" versus "primarily in Japan". — [Jobgether/Lever](https://jobs.lever.co/jobgether/3f4d6a28-92f9-4ca6-8292-a2d376774ffa) (search summary)

---

## Notable current postings
(Sorted by fit for "continues after a move". All URLs open the posting. "Posted" is the board's published date.)

| Company | Title | Eligibility / workplace | Pay (base) | Posted | URL |
|---|---|---|---|---|---|
| Samsara | Senior Global Supply Manager – Mechanicals | Remote – US; Asia JDM/ODM supplier management; international travel | $111,562–$187,500 | 2026-11-25 | https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8384192 |
| Samsara | Manager, Operations Program Management (new HW launches, NA + Asia team) | Remote – US; up to 20% travel; engineering/SCM degree | $125,545–$211,000 | 2026-11-06 | https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8358633 |
| Samsara | Senior Supply Chain Program Manager | Remote, US residents | $111,562–$168,750 | 2026-11-23 | https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8393540 |
| Samsara | Supply Chain Program Manager | Remote, US residents | $97,282–$147,150 | 2026-11-11 | https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=8327792 |
| Quince | Sr Manager, Global Procurement (Hard Home) | United States, Remote | $164,000–$240,000 | 2026-09-23 | https://job-boards.greenhouse.io/quince/jobs/5416498008 |
| Quince | Associate Color Developer – Home | "United States" (workplace type not stated) | $81,000–$105,000 | 2026-12-14 | https://job-boards.greenhouse.io/quince/jobs/5490674008 |
| Fictiv (MISUMI) | Strategic Program Manager | Remote – USA; 33-state whitelist incl. CA | $105,000–$150,000 | 2026-07-05 | https://job-boards.greenhouse.io/fictiv/jobs/8614076002 |
| Fictiv (MISUMI) | Strategic Program Manager – Boston | Remote – USA | $123,000–$145,000 | 2026-10-23 | https://job-boards.greenhouse.io/fictiv/jobs/8900378002 |
| Fictiv (MISUMI) | Senior Manufacturing Engineer (Remote), DFM/costing | Remote – USA | $108,000–$129,000 | 2026-10-28 | https://job-boards.greenhouse.io/fictiv/jobs/8922866002 |
| Fictiv (MISUMI) | Customer Quality Engineer | Remote – USA; Chinese preferred; ≤50% travel | $90,000–$130,000 | 2026-07-14 | https://job-boards.greenhouse.io/fictiv/jobs/8631132002 |
| Atari | Industrial Designer | Remote; must be US-based | $90,000–$100,000 | 2026-12-07 | https://builtin.com/job/industrial-designer/12939259 |
| Array Marketing | Creative Industrial Designer (retail fixtures) | Remote USA; Eastern Time hours | n/a | 2026-12-11 | https://builtin.com/job/creative-industrial-designer/13167308 |
| Kids2 | Principal Industrial Designer – US | Remote (Built In); Asia travel 2×/yr; ID degree listed | n/a | 2026-08-06 (reposted) | https://builtin.com/job/principal-industrial-designer-us/9463237 |
| Jabil | Technical Business Unit Manager – JDAS (design services) | Remote US; ≤30% travel | $115,500–$207,900 | 2026-12-19 | https://builtin.com/job/technical-business-unit-manager-jdas/13803421 |
| Cofactr | Director of Supplier Development & Partnerships | Remote US | $141,463–$244,612 | 2026-12-05 | https://builtin.com/job/director-supplier-development-partnerships/12912191 |
| Oura | Procurement Operations Manager | Remote – US; pay by region | $99K–$146K (3 regions) | 2026-11-23 | https://job-boards.greenhouse.io/oura/jobs/4515547009 |
| WD-40 | Strategic Sourcing Category Manager, Packaging | San Diego or Remote (US); ≤30% travel | $105,000–$122,000 | 2026-12-08 | https://builtin.com/job/strategic-sourcing-category-manager-packaging/12965074 |
| Legrand | Supplier Development Engineer | Remote near Lebanon TN / Canonsburg PA / Anaheim CA / Arvada CO; 30–50% travel | $130,000–$140,000 | 2026-10-27 | https://builtin.com/job/supplier-development-engineer/11927618 |
| Jiga | VP Supply Chain | Remote-first; US person (ITAR) | n/a | not shown | https://jobs.ashbyhq.com/jiga/ac028c44-7b19-471b-8d25-9e1154d9a83e |
| Zoo | Designer (CAD product UI/brand) | Los Angeles or Remote-US | $125,000–$165,000 | 2026-12-10 | https://job-boards.greenhouse.io/embed/job_app?for=zoo&token=4762540005 |
| Astrohaus | MTS, Consumer Hardware Engineer | On-site or remote (Detroit) | $140K–$185K | 2026-12-14 | https://wellfound.com/jobs/5314902-member-of-technical-staff-consumer-hardware-engineer |
| Samsara | Staff Product Design Engineer | **Hybrid** SF 3 days/wk (Monterey-commutable only) | $220,000–$275,000 | 2026-01-27 | https://job-boards.greenhouse.io/embed/job_app?for=samsara&token=7525300 |
| Oura | Senior Packaging Product Design Engineer | **Hybrid** SF | n/a | 2026-11-25 | https://job-boards.greenhouse.io/oura/jobs/4519420009 |

Recently closed or undated but useful as signals:
- Skylight, Director HW Program Management, remote, $200–240K, Feb 2026. — [Workable](https://apply.workable.com/skylight-frame/jobs/view/7B9E72BB5D.md)
- Vesta Home, Senior Product Designer (furniture/lighting), remote, $120–150K, May 2026. — [Workable](https://apply.workable.com/vestahome/jobs/view/0240CC8289.md)
- Julie Neill Designs, Decorative Lighting Product Designer, remote **freelance**, 50–100K, posted 11/16/26. — [Business of Home](https://businessofhome.com/jobs/decorative-lighting-product-designer-67221ba4-5e58-4a28-8eaf-81cfcdd889dc)
- Villa & House, Home Accessories & Lighting Designer, USA-only, $45–50/hr contract. — [Remotive](https://remotive.com/remote/jobs/design/home-accessories-and-lighting-designer-4829344)
- The last two are contract or freelance, which is out of scope for a long-term role. All four come from search summaries.

---

## Channels

### Takeaway
The most productive channel was reading company ATS boards directly (Greenhouse, Ashby, Lever) and filtering by "Remote". Built In's remote search is good for discovery, but its remote tag is often wrong. Wellfound and YC Work at a Startup surface very few remote ID, sourcing or NPI roles: their hardware startups are mostly on-site in SF.

### Cited Findings
- **Built In remote search** (`builtin.com/jobs/remote?search=…`) matches literal phrases. It returned 4 remote "industrial designer" postings and many supplier-development and sourcing postings.
  - Its "Remote" / "In-Office or Remote" labels disagreed with the posting text for SharkNinja, Samsara, ZURU, Eaton, HPE and Delta Galil. See the Organizations section for URLs. — [Built In remote](https://builtin.com/jobs/remote?search=industrial%20designer)
  - Built In job pages carry JSON-LD with date, pay and "TELECOMMUTE", which makes verification fast. — e.g. [Atari](https://builtin.com/job/industrial-designer/12939259)
- **Wellfound:**
  - `/role/r/industrial-designer`, `/role/r/mechanical-engineer` and `/role/r/supply-chain-manager` redirect to the generic `/remote` page. There are no remote landing pages for these roles.
  - `/role/r/hardware-engineer` exists and listed 13 startup roles, among them Astrohaus, Coherence Labs (LA wearable, $120–160K, posted 2026-11-10) and Thalraen (SF, $80–90K). — [Wellfound remote hardware engineer](https://wellfound.com/role/r/hardware-engineer)
- **YC Work at a Startup:**
  - The public pages show about 30 jobs per role list; 2,857 jobs in total.
  - Hardware roles (ProvenMetal "Head of Manufacturing" $130–200K, Neuromorphic) are SF on-site.
  - The "Design" category is almost entirely software UX.
  - — [WaaS hardware](https://www.workatastartup.com/jobs/l/hardware-engineer); [WaaS design](https://www.workatastartup.com/jobs/l/designer)
- **Greenhouse tip:** when `job-boards.greenhouse.io/<co>` redirects to a company site, `job-boards.greenhouse.io/embed/job_board?for=<co>` and `…/embed/job_app?for=<co>&token=<id>` still return the board and job JSON, including pay ranges. This worked for Samsara, Peloton, Nanit, Aura and Zoo.
- **Coroflot / Core77:** design-specific boards. I could not confirm a current remote filter; the pages found were old. Coroflot-powered listings appear on aggregators, such as a Smart Design remote Senior ID listing. — [Core77 jobs](https://core77.com/posts/104360/Yee-Haw-Its-an-Industrial-Design-Job-End-of-Week-Roundup); [Tallo](https://tallo.com/talent/job/senior-industrial-designer-2c8b7830) (search summaries)
- **Business of Home jobs:** furniture, lighting and décor product-design roles, including remote ones (often freelance). — [Business of Home](https://businessofhome.com/jobs/decorative-lighting-product-designer-67221ba4-5e58-4a28-8eaf-81cfcdd889dc)
- **Remote aggregators:** Jobgether, RemoteOK, Virtual Vocations and Remotive list remote ID roles, but the counts may be stale and several require paid membership. — [Jobgether](https://jobgether.com/remote-jobs/industrial-design); [Virtual Vocations](https://www.virtualvocations.com/job/industrial-designer-3283256-i.html) (search summaries)
- **Japanese-language demand on remote boards:** Built In remote search for "Japanese", "bilingual Japanese" and "Mandarin" returned only customer support, tax, sales, localization and AI-training gig roles. None were in design or manufacturing. — [Built In "bilingual Japanese"](https://builtin.com/jobs/remote?search=bilingual%20Japanese)

### Inferences
- Suggested weekly routine:
  1. Built In remote searches for "supplier development", "sourcing manager", "global supply manager", "program manager" and "industrial designer".
  2. Direct checks of Samsara, Quince, Fictiv, Oura, Framework (jobs.frame.work), Jabil and Life360 boards.
  3. Business of Home and Coroflot for furniture and lighting design.
  4. Set alerts on Greenhouse and Ashby boards for specific brands.
- Language skills are a differentiator inside sourcing and quality roles (Asia suppliers). They are not their own job category on US remote boards.

### Gaps
- I could not test Coroflot's or Wellfound's logged-in filters. Wellfound shows logged-out users only a sample.
- LinkedIn and Indeed were not checked: they are not fetchable and the search budget was limited.

---

## Caveats
- **Built In's remote tag is unreliable.** In at least 6 cases the JSON-LD said "TELECOMMUTE" while the description said on-site or hybrid: SharkNinja PD Engineer (Needham/London), Samsara Staff PDE (hybrid SF), ZURU (office-first), Eaton (hybrid at named sites), HPE (on-site), Delta Galil (4 days in NJ). Always read the posting text.
- **Search-summary items** could not be opened and may be stale or closed: Framework salary, Skylight, Vesta Home, MillerKnoll, Lovevery, Owlet, OWC, Williams-Sonoma, Haworth, APA, Kymeta, Smart Design, HNI/Steelcase and iRobot facts. Skylight and Vesta Home Workable pages now return 404.
- **Eligibility traps for this candidate:**
  - "US citizen" requirements (Jiga Quality Lead) exclude a permanent resident. "US person (ITAR)" roles do not.
  - Several postings list an engineering or ID degree as required or "desired": Samsara, Fictiv (the SPM role only lists it as a desired trait), Kids2, Jabil, Strategic Retail Partners and Slate. Some accept "or equivalent experience": Fictiv Sr Mfg Eng and Zoo.
- **State whitelists:** Fictiv's list excludes some states, for example PA, ID and MT, which are absent from the list. Confirm the 2029 destination state.
- **Pay zones:** remote pay often drops for lower-cost regions. Oura's Region 3 is about 20% below Region 1. A move could change pay at re-leveling time (inference).
- **Organization status:**
  - iRobot is now Picea-owned (Jan 2026).
  - Steelcase is now an HNI subsidiary (Dec 2025).
  - Fictiv now describes itself as MISUMI Americas.
  - Workforce actions after these deals were not confirmed.
- **Slug collisions** (Framework, Shaper, Hatch, Branch on ATS hosts) were excluded. Do not confuse them with Framework Computer, Shaper Tools, Hatch Baby or Branch Furniture.
- **No candidate personal data** was used in any search or request.
