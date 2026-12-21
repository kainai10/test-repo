# Gap-fill: more US employers with remote-US or multi-site (transfer-friendly) roles: consumer/home brands, contract manufacturers, product-development firms and sourcing platforms (research date 2026-12-21)

**Scope.** This note adds employers that the earlier pass did not verify. That pass (note 06) verified 13: Samsara, Quince, Fictiv/MISUMI, Jabil, Cofactr, Oura, WD-40, Legrand, Kids2, Atari, Array Marketing, Zoo and Astrohaus. None of those are repeated here. Xometry, Formlabs and Protolabs are covered in note 05 and are only cross-referenced.

**Candidate lens.**
- Design engineer / design program manager: furniture, dishware, architectural lighting; DFM; Japan and China factory coordination.
- Japanese native, English fluent, Mandarin intermediate.
- US permanent resident: a "US person" under ITAR, but not a US citizen. No engineering degree.
- Lives in Monterey from Jan 2027 to about early 2029 and can commute to the Bay Area 2–3 days a week. Then moves somewhere else in the US.

**Continuity scale** (whether the job can survive that move):
- **High:** remote-US roles exist in the target families.
- **Medium:** hybrid, but multi-site, or some remote roles.
- **Low:** single site, on-site.

**Method (read first)**
- **Boards read directly with curl on 2026-12-21:**
  - Greenhouse (`job-boards.greenhouse.io/<slug>`, parsed from the embedded `jobPosts` JSON), Ashby (`jobs.ashbyhq.com/<slug>`) and Lever (`jobs.lever.co/<slug>`). I probed about 330 slugs.
  - Built In remote search pages (about 75 search terms).
  - Built In job pages: dates, pay, `jobLocationType` and description text come from their JSON-LD `JobPosting` data.
  - Built In company job pages (`builtin.com/company/<slug>/jobs`): about 70 brands. Each page shows only its first 20 cards, with a workplace label on each.
- **Search budget:** 15 web searches. Facts taken only from search-result summaries are marked "(search summary)".
- **Blocked hosts:** The Greenhouse, Lever and Ashby JSON APIs (`boards-api.greenhouse.io`, `api.lever.co`, `api.ashbyhq.com`) were blocked by the proxy. Workday, Rippling, iCIMS and company career hosts (careers.celestica.com, careers.sanmina.com, etc.) were not fetched. Wellfound role pages returned only a generic remote feed, so they were not usable.
- **Built In's "Remote" tag is unreliable.** I checked each posting's own text. Where the text does not confirm remote work, I say "tag only".
- **Name collisions on Built In:**
  - "Plexus" (a legal-tech firm) is not Plexus Corp.
  - "Flex" on Built In's company page is a NYC fintech, not Flex Ltd.
  - "Brilliant" on Lever is Brilliant.org, not Brilliant smart-home.
  - "Branch" on Greenhouse is not Branch Furniture.
  - I excluded all of these.

---

## Findings

### Takeaway
In this gap sweep, remote-US work in the candidate's families sits mostly in two places:
- **Customer program management, account management and NPI program roles at contract manufacturers:** Kimball Electronics, Celestica, Flex (senior), Plexus (Japanese-speaking).
- **Sourcing and commodity management at hardware companies:** Proper Voltage, Mainspring, Symbotic, Stryker, Nextpower and others.

Consumer, home and furniture brands are almost entirely hybrid or in-office:
- Helen of Troy/OXO: 3 days in office.
- Sonos: 2–3 days, and you must live within commuting distance.
- Snap/Specs: 4+ days.
- Lovesac product roles, YETI and MillerKnoll: in-office.

So the most realistic way for a job to survive the 2029 move is:
- a remote CM or sourcing role, or
- a hybrid job at a multi-site brand, with a planned internal transfer.

### Cited Findings
**Contract manufacturers (EMS/CM) offer the most remote program and account roles**
- Kimball Electronics posted five remote-US customer/account/business manager roles on 2026-12-05, paying $110–170K. One says: "This is a remote-working position – you will work from your home office when not traveling". Another accepts "An engineering degree, or relevant Electronics Manufacturing, Business Development or Program Management experience". — [Global Customer Manager](https://builtin.com/job/global-customer-manager/12895354); [Global Business Manager](https://builtin.com/job/global-business-manager/12895349)
- Kimball Electronics' Built In company page: 11 of the first 20 listed jobs are tagged Remote. — [Built In company jobs](https://builtin.com/company/kimball-electronics/jobs)
- Celestica's own careers site has several postings with the location "Remote Employee US":
  - Customer Program Manager (NH)
  - Senior Manager, Customer Business Unit PM (NH)
  - Senior Consultant, Customer Business Unit Program Mgmt (CA; dated March 2026)
  - Technical Program Manager – Data Center Infrastructure (NH; Aug 25, 2026; $107–148K per Dice)

  — [Customer Program Manager](https://careers.celestica.com/job/Remote-Employee-US-Customer-Program-Manager-NH/1417477033/); [Sr Mgr CBU PM](https://careers.celestica.com/job/Remote-Employee-US-Senior-Manager%2C-Customer-Business-Unit-PM-NH/1418901933/); [Sr Consultant CBU PM](https://careers.celestica.com/job/Remote-Employee-US-Senior-Consultant,-Customer-Business-Unit-Program-Mgmt-CA/1378161133); [TPM DC Infra](https://careers.celestica.com/job/Remote-Employee-US-Technical-Program-Manager-Data-Center-Infrastructure-NH/1419476233/); [Dice](https://www.dice.com/job-detail/9166991e-a524-4bb1-a118-6de33394d349) (search summary)
- Plexus Corp posted a **Customer Manager/Global Account Manager (Japanese Speaking)** role (2026-01-20, $129,500–194,300). It requires "Professional working proficiency in Japanese, both written and verbal" and more than 40% travel. Built In tags it remote, but the text does not say so. Most other Plexus roles are in-office (19 of the first 20 cards). — [posting](https://builtin.com/job/customer-manager-global-account-manager-japanese-speaking/7791042); [company jobs](https://builtin.com/company/plexus-corp/jobs)
- Flex Ltd: VP, Program Management is tagged remote-US (2026-08-21, $226.3–311.1K). Its Program Manager roles are tied to specific sites: Austin TX (Global PM, posted 2026-11-09), Columbia SC, Salt Lake City UT and Coopersville MI. — [VP PM](https://builtin.com/job/vp-program-management/10736154); [Global PM Austin](https://builtin.com/job/global-program-management/11233573); [PM Columbia SC](https://builtin.com/job/program-manager/8348154); [PM SLC](https://builtin.com/job/program-manager/8982477); [PM Coopersville](https://builtin.com/job/program-manager/8170822)
- Sanmina: every program/TPM listing found is on-site in Fremont or San Jose, CA. ITAR sites accept US citizens or lawful permanent residents. Pay seen: $75–95K (TPM) and $85–95K (PM). — [Sanmina PM Fremont](https://careers.sanmina.com/job/1378/program_manager); [Sanmina Assoc. PM](https://careers.sanmina.com/job/1278/associate_program_manager); [Sanmina PM San Jose](https://careers.sanmina.com/job/1359/program_manager) (search summary)

**Remote sourcing and commodity roles at hardware companies (not consumer brands)**
- Proper Voltage (Carlsbad, CA; battery systems), Global Sourcing Manager, Mechanical, $135–160K, 2026-11-16:
  - "Open to remote for the right candidate, with regular travel to Carlsbad (about twice a month to start)"
  - "Find, quote, and qualify new custom fabrication suppliers in North America and Asia"

  — [posting](https://builtin.com/job/global-sourcing-manager-mechanical/12279605)
- Mainspring Energy (Menlo Park, CA), Director, Electrical Strategic Sourcing, $193,879–228,094, 2026-11-26. The text says "This position is remote." — [posting](https://builtin.com/job/director-electrical-strategic-sourcing/12500653)
- Symbotic, Sr. Manager, Strategic Sourcing (Contract Manufacturing), $147,000–215,600, 2026-11-09, tagged "#LI-Remote". — [posting](https://builtin.com/job/senior-manager-strategic-sourcing-contract-manufacturing/12141441)
- Stryker (and Inari Medical, a Stryker company): Senior Sourcing Manager (Remote), $118,000–255,700, 2026-12-11. "Work Flexibility: Remote"; 20% travel. — [Stryker](https://builtin.com/job/senior-sourcing-manager-remote/13194598); [Inari](https://builtin.com/job/senior-sourcing-manager-remote/13212803)
- NEOTech (EMS, Chatsworth, CA): a fully remote Global Commodity Manager for custom metal and plastic parts (machining, sheet metal, castings, stampings, molding), $100–120K. But the role "requires candidates to be a U.S. Citizen". — [posting](https://builtin.com/job/global-commodity-manager-mechanical-electromechanical-26496/12554802)

**Consumer, home and furniture brands are hybrid or in-office (Built In company pages, first 20 cards, 2026-12-21)**
- Helen of Troy (OXO, Osprey, Hydro Flask): 13 hybrid / 4 in-office / 3 remote. Policy: "in-office collaboration from Tuesday through Thursday, with the option to work remotely on Mondays and Fridays". — [company jobs](https://builtin.com/company/helen-troy-limited/jobs); [Sr. Product Engineer](https://builtin.com/job/sr-product-engineer-kitchen-electrics/12798736)
- Sonos: 12 hybrid / 6 in-office / 2 remote. Applicants "must live within commuting distance". Boston requires 2 days a week in office; Goleta requires 3. — [company jobs](https://builtin.com/company/sonos/jobs); [Sourcing Lead](https://builtin.com/job/senior-strategic-sourcing-lead/13788116); [Sr ID Packaging](https://builtin.com/job/senior-industrial-designer-packaging-experience/13012686)
- Snap (Specs Inc.): 20 of 20 hybrid, under a "default together" approach that expects "an office 4+ days per week". The posting also says Specs Inc. is "a wholly-owned subsidiary" of Snap. — [company jobs](https://builtin.com/company/snap-inc/jobs); [Principal TPM](https://builtin.com/job/principal-technical-program-manager/13748374)
- YETI: 17 of 20 in-office. Engineering Program Manager II "will be onsite in Austin TX". — [company jobs](https://builtin.com/company/yeti/jobs); [EPM II](https://builtin.com/job/engineering-program-manager-ii/9720328)
- MillerKnoll: 18 of 20 in-office. Product-development roles are spread across brands and sites: Geiger in Hildebran NC, Maharam in NYC, softgoods in Chicago. — [company jobs](https://builtin.com/company/millerknoll/jobs)
- Lovesac: 9 of 10 tagged remote (corporate, Stamford CT). But Sr. Technical Designer is "on-site … Saint George, Utah 5 days a week". — [company jobs](https://builtin.com/company/lovesac/jobs); [Sr. Technical Designer](https://builtin.com/job/sr-technical-designer/12326448)
- Wyze: 7 of 8 hybrid (Kirkland, WA). — [company jobs](https://builtin.com/company/wyze/jobs)

**Language-specific demand**
- **Japanese:**
  - Plexus Japanese-speaking Customer Manager (above).
  - Turner & Townsend, Project Manager – Advanced Manufacturing Projects (Japanese-Speaking), 2026-10-26: "Japanese language proficiency is required". The location is not stated in the text. — [posting](https://builtin.com/job/project-manager-advanced-manufacturing-projects-japanese-speaking/10111017)
- **Mandarin:**
  - Trafilea, Sourcing & Production Lead | Chinese Speaking, "100% Remote", 2026-05-11. — [posting](https://builtin.com/job/sourcing-production-lead-chinese-speaking/9053721)
  - Reli., Senior Buyer (Mandarin): hybrid in Cerritos CA, in office Tue/Thu. — [posting](https://builtin.com/job/senior-buyer/6887392)
  - Infinite Machine's China production PM roles are on-site at the CM in Shanwei/Lufeng, China. — [posting](https://builtin.com/job/production-program-manager-china/13670607)

### Inferences
- Remote-US roles closest to the candidate's DFM, factory-coordination and program background:
  - Proper Voltage GSM–Mechanical (custom fabrication suppliers in North America and Asia).
  - Kimball Electronics Global Business/Customer Manager (accepts program-management experience instead of an engineering degree).
  - Celestica Customer Program Manager.
  - Plexus Japanese-speaking Customer Manager.
- These are electronics/industrial programs, not furniture or housewares. The candidate would need to frame furniture/dishware NPI as transferable "concept → mass production with overseas suppliers" experience.
- Brands with real design work (Helen of Troy, Sonos, Bose, MillerKnoll) offer continuity only through **multi-site transfer**: Helen of Troy across NYC / Bend / Cortez; Sonos across Goleta / Boston. Neither is in the Bay Area, so they do not fit the 2027–2029 Monterey period well.
- For 2027–2029, the Bay Area employers found that fit the 2–3 days/week commute are mostly single-site: Mill (San Bruno), Mainspring (Menlo Park; some roles remote), Triple Ring (Newark), Sanmina (Fremont/San Jose), Aether (Menlo Park) and Benchmark (Concord). Of these, **Mainspring** and **Triple Ring** show remote options that could survive the move.

### Gaps
- No live remote-US design, NPI or sourcing postings could be confirmed for Particle, Ember, Anker/eufy, Rad Power Bikes, Traeger, Weber, Solo Brands, simplehuman, Lululemon, REI, Garmin, GoPro, Wayfair, Burrow, Floyd, Interior Define, Hem, Caraway, Schoolhouse, Steelcase, Haworth, Knoll, Brilliant (smart home), Ring/Blink, Dragon Innovation, Bresslergroup, Ximedica, Kablooe, Pietra, Sourcify, Anvyl or Rapid Fab.
  - Reason: their boards are on blocked or unknown ATS hosts, or their Built In pages had zero listings.
  - Absence of evidence ≠ no remote roles.

---

## Organizations

Grouped by continuity. Dates and pay come from board data or Built In JSON-LD as of 2026-12-21 unless marked "(search summary)". "Active in 2026" is shown by the 2026-dated postings cited for each organization. I did not check separate 2025–2026 corporate news for most of them.

### A. High continuity: remote-US roles in or near the target families

**1. Kimball Electronics**
- **HQ / US offices:**
  - Built In lists in-office roles at "Jasper" and Indianapolis, IN. The Jasper location is shown as "Jasper, AL", which looks like a Built In data error. I did not independently verify the company's HQ city in this session.
  - Global plants mentioned in the postings: US, Mexico, China, Thailand, Romania, Poland. — [company jobs](https://builtin.com/company/kimball-electronics/jobs); [GBM posting](https://builtin.com/job/global-business-manager/12895349)
- **Sector / what it does:** EMS contract manufacturing of electronics.
- **Why it fits:** Customer-facing program/account roles that lead "quote activity, new product introduction" across factories in Asia and Mexico. Remote work is explicit. An engineering degree is "very helpful, but not required" (GBM).
- **Titles to target:** Global Business Manager; Global Customer Manager; Global Account Manager; Business Development Manager.
- **Workplace policy:**
  - "This is a remote position, ideally based in the Mid-west or east coast" (GBM/GAM/GCM, $110–160K).
  - "Our new team member will be located remotely in United States, ideally in Arizona, Nevada, Utah or that region" (GCM/GBM, $120–170K).
  - Source: [GCM AZ region](https://builtin.com/job/global-customer-manager/12895354)
- **Continuity: High.** Regional preferences apply but are not hard rules.
- **Japanese/Mandarin:** China plant interaction is a plus, but no language is required.
- **Careers:** https://builtin.com/company/kimball-electronics/jobs

**2. Celestica**
- **HQ / US offices:** Toronto HQ (general knowledge, not verified here). US postings use the location "Remote Employee US" with a state (NH, CA).
- **Sector / what it does:** EMS/ODM manufacturing services (hardware platforms, data-center infrastructure, A&D, industrial).
- **Why it fits:** "Customer Program Manager … primary interface to the customer for … specific programs and projects". This matches NPI/vendor-coordination program experience.
- **Titles to target:** Customer Program Manager; Senior Manager, Customer Business Unit PM; Customer Program Management Consultant; Technical Program Manager.
- **Workplace policy:** Postings carry the "Remote Employee US" location string. One Senior Program Manager posting says "This is a remote position, with travel as necessary". — [Customer PM](https://careers.celestica.com/job/Remote-Employee-US-Customer-Program-Manager-NH/1417477033/); [CPM Consultant](https://careers.celestica.com/job/remote-employee-us-customer-program-management-consultant-ca/1425861333) (search summary; the consultant role was reported filled)
- **Continuity: High** (unverified on the live board).
- **Japanese/Mandarin:** Not stated.
- **Careers:** https://careers.celestica.com (Built In company page showed 0 listings)

**3. Proper Voltage**
- **HQ / US offices:** Carlsbad, CA.
- **Sector / what it does:** Intelligent battery systems for robotics, data centers and defense. — [posting](https://builtin.com/job/global-sourcing-manager-mechanical/12279605)
- **Why it fits:** The sourcing role covers custom fabricated mechanical parts with suppliers in North America and Asia. It requires "Asia sourcing experience, including on-site supplier visits". "Most supplier management happens virtually".
- **Titles to target:** Global Sourcing Manager, Mechanical.
- **Workplace policy:** GSM is "Open to remote for the right candidate, with regular travel to Carlsbad (about twice a month to start)". The Prototype Buyer ($105–125K, 2026-11-25) is **on-site**: the posting lists "You're looking for a remote role. This job is on site with engineering" among reasons not to apply. — [Prototype Buyer](https://builtin.com/job/prototype-buyer/12478873)
- **Continuity: Medium–High.** Twice-monthly Carlsbad travel is workable from many US cities but costly.
- **Japanese/Mandarin:** Not stated. Asia supplier experience is required.
- **Careers:** via Built In postings above.

**4. Mainspring Energy**
- **HQ / US offices:** Menlo Park, CA (3601 Haven Ave on postings).
- **Sector / what it does:** Energy hardware (power-generation systems).
- **Why it fits:** Ops program management and commodity/sourcing roles for electromechanical assemblies, with CM onboarding.
- **Titles to target:** Senior/Staff Operations Program Manager, Change Implementation; Commodity Manager; Strategic Sourcing.
- **Workplace policy:**
  - Director, Electrical Strategic Sourcing ($193,879–228,094, 2026-11-26): "This position is remote."
  - Senior Staff Commodity Manager, Electrical ($162–191K) and Staff Commodity Manager, Battery & BMS (both 2026-11-27): Built In remote tag, USA only.
  - Staff ($156–184K, 2026-12-11) and Senior ($130–153K, 2026-12-03) Ops PM, Change Implementation: remote tag only, with a Menlo Park address.
  - Sources: [Director](https://builtin.com/job/director-electrical-strategic-sourcing/12500653); [Sr Staff Commodity](https://builtin.com/job/senior-staff-commodity-manager-electrical/12548019); [Staff Ops PM](https://builtin.com/job/staff-operations-program-manager-change-implementation/13167677); [Sr Ops PM](https://builtin.com/job/senior-operations-program-manager-change-implementation/12757337)
- **Requirements:** The Ops PM roles ask for an engineering bachelor's "(or equivalent total relevant experience)".
- **Continuity: High** for sourcing; **Medium** for Ops PM (unverified). It is also commutable from Monterey during 2027–2029.
- **Careers:** via Built In.

**5. Symbotic**
- **HQ / US offices:** Built In shows a Florida address for the role. Wilmington, MA is the HQ from general knowledge, not verified here.
- **Sector / what it does:** AI-powered warehouse robotics.
- **Why it fits:** Strategic sourcing for contract manufacturing.
- **Titles to target:** Senior Manager, Strategic Sourcing (Contract Manufacturing).
- **Workplace policy:** "#LI-Remote"; up to 20% travel. $147,000–215,600, posted 2026-11-09. A bachelor's is required; an MBA is "highly preferred". — [posting](https://builtin.com/job/senior-manager-strategic-sourcing-contract-manufacturing/12141441)
- **Continuity: High.**

**6. Stryker (including Inari Medical)**
- **Sector / what it does:** Medical devices.
- **Why it fits:** Sourcing leadership for PCBAs and high-level assemblies. Electronics-centric, so a weaker fit.
- **Titles to target:** Senior Sourcing Manager (Remote).
- **Workplace policy:** "Work Flexibility: Remote"; 20% travel. $118,000–255,700; posted 2026-12-11 and 2026-12-12 (Inari). A bachelor's in supply chain, business, finance or engineering is required. — [Stryker](https://builtin.com/job/senior-sourcing-manager-remote/13194598); [Inari](https://builtin.com/job/senior-sourcing-manager-remote/13212803)
- **Continuity: High.** Stryker was mentioned only in passing in note 06.

**7. Trafilea**
- **HQ / US offices:** Distributed: "500+ talents across 19 countries". 19 of 20 Built In cards are tagged remote. — [company jobs](https://builtin.com/company/trafilea/jobs)
- **Sector / what it does:** A consumer-tech platform that owns and operates digitally native consumer brands.
- **Why it fits:** Remote, Mandarin-speaking vendor/production management for consumer products.
- **Titles to target:** Sourcing & Production Lead (Chinese speaking).
- **Workplace policy:** "100% Remote". Built In shows the location as California. Posted 2026-05-11, so it may be filled. "Must have Fluent in Mandarin". — [posting](https://builtin.com/job/sourcing-production-lead-chinese-speaking/9053721)
- **Continuity: High.**
- **Mandarin:** Required at a fluent level. The candidate's Mandarin is intermediate, so this is a stretch.

**8. Nextpower (formerly Nextracker)**
- **Sector / what it does:** Solar trackers and steel structures.
- **Titles to target:** Sourcing Manager.
- **Workplace policy:** "Location: Remote USA; Travel: Up to 30% Domestic". $160–170K (California); posted 2026-08-14. Requires 8–12 years and a bachelor's in supply chain or business. — [posting](https://builtin.com/job/sourcing-manager-us-steel-foundations/9884003)
- **Continuity: High.** Fit is weak to moderate (steel fabrication sourcing).

**9. Akamai Technologies**
- **Sector / what it does:** Cloud/CDN infrastructure hardware supply.
- **Postings:** Commodity Manager – Remote, $88,900–160,100, posted 2026-11-27. Supplier business reviews, scorecards and commodity strategies. — [posting](https://builtin.com/job/commodity-manager-remote/12559165)
- **Continuity: High.** Fit is weak (data-center commodities).

**10. Digi International**
- **Sector / what it does:** IoT hardware.
- **Postings:** Strategic Sourcing Manager – Memory, $95–149K, posted 2026-12-01. "This role can be located anywhere in the US but Hopkins, MN is strongly preferred". — [posting](https://builtin.com/job/strategic-sourcing-manager-memory-remote-us-or-hopkins-mn-preferred/12170569)
- **Continuity: High.** Fit is weak (semiconductor memory).

**11. Thermo Systems**
- **Sector / what it does:** Control-systems integration.
- **Postings:** Strategic Sourcing Manager, "Remote in US", $125–165K, up to 35% travel, posted 2026-12-18. Construction and subcontract procurement. — [posting](https://builtin.com/job/strategic-sourcing-manager/13749958)
- **Continuity: High.** Fit is weak.

**12. Curtiss-Wright**
- **Sector / what it does:** Defense and industrial.
- **Postings:** Supplier Quality Engineer – Remote, "Remote USA (East Coast Preferred)", about 50%+ travel, $76,200–101,600, posted 2026-09-03. Requires a bachelor's in engineering, quality or industrial technology. — [posting](https://builtin.com/job/supplier-quality-engineer/11010792)
- **Continuity: High.** Fit is low: degree filter, likely ITAR environment, junior pay.

**13. Hadrian**
- **HQ / US offices:** Los Angeles area (Built In shows "Supplier Quality Engineer (LA)").
- **Sector / what it does:** Automated precision-machining factories (aerospace and defense).
- **Postings:**
  - Strategic Sourcing Manager, posted 2026-08-22. Built In remote tag for USA–California/Canada (tag only; the text does not confirm it).
  - Up to 25% travel.
  - ITAR eligibility includes a "lawful permanent resident", so the candidate is eligible.
  - Source: [posting](https://builtin.com/job/strategic-sourcing-manager/7383676)
- **Continuity: Medium** (remote status unverified).

**14. NEOTech** *(excluded on eligibility)*
- **Sector / what it does:** EMS (Chatsworth, CA).
- **Posting:** Global Commodity Manager Mechanical & Electromechanical. "Fully remote", $100–120K, posted 2026-11-27.
- **Why excluded:** Despite an excellent functional fit (custom metal and plastic parts), the role "requires candidates to be a U.S. Citizen". **Candidate not eligible.** — [posting](https://builtin.com/job/global-commodity-manager-mechanical-electromechanical-26496/12554802)

### B. Medium continuity: multi-site hybrid, or some remote roles

**15. Flex Ltd**
- **HQ / US offices:** Austin, TX (Global PM posting at 12455 Research Blvd), plus Columbia SC, Salt Lake City UT, Coopersville MI and others. — [Global PM](https://builtin.com/job/global-program-management/11233573)
- **Sector / what it does:** "Diversified manufacturing partner" that designs, builds and delivers products for brands.
- **Titles to target:** Program Manager; Global Program Manager; Customer Focus Team roles.
- **Workplace policy:** Site-based PMs. The VP, Program Management is tagged remote-US.
- **Typical requirement:** "Bachelor's degree in engineering or related field or equivalent experience". — [PM Coopersville](https://builtin.com/job/program-manager/8170822)
- **Older remote PM listings:** One was removed in March 2025. A Sr. Program Manager listing showed "remote … located in Austin, TX". — [Built In Boston](https://www.builtinboston.com/job/sr-program-manager/4742449) (search summary)
- **Continuity: Medium.** Many US sites make transfers plausible (inference).

**16. Plexus Corp**
- **HQ / US offices:** Neenah, WI (HQ per posting), plus Buffalo Grove IL, Nampa ID, Appleton WI and others. — [company jobs](https://builtin.com/company/plexus-corp/jobs)
- **Sector / what it does:** Product design, manufacturing and aftermarket services for A&D, healthcare/life sciences and industrial customers.
- **Why it fits:** A customer-facing role with Japanese as a **requirement**.
- **Titles to target:** Customer Manager/Global Account Manager (Japanese Speaking); Program Manager (Buffalo Grove: $85.4–128K and $93.9–140.9K, in-office).
- **Workplace policy:** The Japanese-speaking role is tagged remote on Built In (text unconfirmed). It requires more than 40% travel. Posted 2026-01-20, so it may be filled. — [JP CM](https://builtin.com/job/customer-manager-global-account-manager-japanese-speaking/7791042); [PM II](https://builtin.com/job/program-manager-ii/9539426)
- **Continuity: Medium.**
- **Japanese:** **Strong advantage.**

**17. Re:Build Manufacturing**
- **HQ / US offices:** Multi-site. Its talent network lists 18 US locations, including San Francisco, Long Beach, Los Angeles, Seattle, Kalamazoo, Rochester NY, Rock Hill SC and Framingham MA. — [board](https://job-boards.greenhouse.io/rebuildmanufacturing)
- **Sector / what it does:** A US industrial group (engineering services plus factories).
- **Postings:**
  - Senior Industrial Designer, Kalamazoo MI, 2026-10-26. — [posting](https://job-boards.greenhouse.io/rebuildmanufacturing/jobs/4747885005)
  - Supplier Quality Engineer, Kalamazoo, 2026-12-14.
  - Mechanical Engineer, NPI Team Lead, Rochester NY, 2026-09-14.
  - Supply Chain Manager, New Kensington PA, 2026-11-20.
  - Program Delivery Director (MA/PA/SC), 2026-06-24.
- **Workplace policy:** 14 of 132 postings are remote, but none in the target families (e.g., a remote CNC Programmer posted 2026-12-14).
- **Continuity: Medium** (multi-site group).

**18. Triple Ring Technologies**
- **HQ / US offices:** Newark, CA (HQ) and Boston, MA.
- **Sector / what it does:** An R&D/product-development partner, "primarily in medical device and life science industries".
- **Workplace policy:** "working from our offices in Newark, CA or Boston, MA, as well as potential remote work (position-dependent)". The posting seen is Electrical Engineering, 2026-11-22. — [posting](https://builtin.com/job/electrical-engineering-newark-ca-boston-ma-or-remote/12406037)
- **Continuity: Medium.** It is a Bay Area consultancy with stated remote flexibility; no design/PM posting was seen today.

**19. Helen of Troy (OXO, Osprey, Hydro Flask)**
- **HQ / US offices:** New York NY (OXO), Bend OR (Hydro Flask), Cortez CO (Osprey). — [company jobs](https://builtin.com/company/helen-troy-limited/jobs)
- **Why it fits:** Housewares and outdoor hard goods made in Asia. Product engineering and design roles include Asia travel.
- **Postings:**
  - Sr. Product Engineer, Kitchen Electrics, NYC, $106–130K, 2026-12-03. Requires a BS in ME or electro-mechanical engineering, which is a degree filter.
  - Product Engineer (OXO), NYC, $84–105K, 2026-10-26, 10% Asia travel.
  - Product Designer, Cortez CO, $70–80K, 2026-08-06. Asia travel "(Japan, Vietnam, Indonesia, China, South Korea)" 15–20%; ID degree required.
  - Sources: [Sr PE](https://builtin.com/job/sr-product-engineer-kitchen-electrics/12798736); [PE](https://builtin.com/job/product-engineer/11886523); [Designer](https://builtin.com/job/product-designer/8772584)
- **Workplace policy:** Hybrid, in office Tue–Thu.
- **Continuity: Medium** (three US design hubs; none in California).
- **Japanese:** Japan is among the Asia travel destinations in the Cortez CO Product Designer (packs) posting.

**20. Sonos**
- **HQ / US offices:** Goleta/Santa Barbara CA and Boston MA. China teams are in Shanghai and Shenzhen. — [company jobs](https://builtin.com/company/sonos/jobs)
- **Postings:**
  - Senior Industrial Designer, Packaging Experience, $122–152.2K, 2026-12-09. Hybrid, 3 days in office; must live within commuting distance of Goleta. Covers box architecture, trays and inserts; sketching, CAD and physical models.
  - Senior Strategic Sourcing Lead, Boston, $101–126.8K, 2026-12-19. Hybrid, 2 days a week. "Bachelor's … or equivalent work experience".
  - Sources: [ID](https://builtin.com/job/senior-industrial-designer-packaging-experience/13012686); [Sourcing](https://builtin.com/job/senior-strategic-sourcing-lead/13788116)
- **Continuity: Medium** (two US hubs; commute rules are strict).

**21. Bose**
- **HQ / US offices:** Framingham MA, New York NY, Bloomfield Hills MI. NPI procurement is in Shenzhen. — [company jobs](https://builtin.com/company/bose/jobs)
- **Postings:** Project Manager, Packaging, NYC hybrid, $92,600–127,250, 2026-12-18. — [posting](https://builtin.com/job/project-manager-packaging/13748438)
- **Workplace policy:** 14 hybrid and 6 "remote or hybrid" of 20 cards (the remote ones are mostly AI/DSP).
- **Continuity: Medium–Low.**

**22. MillerKnoll (Geiger, Maharam, Herman Miller, Knoll, DWR, etc.)**
- **US sites seen:** Zeeland MI, Hildebran NC, East Greenville PA, NYC, Chicago. Also a Tokyo retail role.
- **Postings:**
  - Product Development Engineer – Upholstery (Geiger), Hildebran NC, in-office, 2026-12-18. Concept to mass production; Creo/SolidWorks.
  - Textile Engineer (Maharam), NYC, $105,750–137,500, 2026-12-15.
  - Sources: [PDE](https://builtin.com/job/product-development-engineer-upholstery/13766148); [Textile](https://builtin.com/job/textile-engineer/13484811); [company jobs](https://builtin.com/company/millerknoll/jobs)
- **Workplace policy:** In-office (18 of 20 cards).
- **Continuity: Medium–Low.** Multi-brand and multi-site, so internal moves are plausible (inference), but roles are on-site.
- **Japanese:** Possibly useful for Tokyo retail links (inference).

**23. Turner & Townsend**
- **Sector / what it does:** Global professional services: 22,000 people in 60+ countries; real estate, infrastructure and energy projects.
- **Posting:** Project Manager – Advanced Manufacturing Projects (Japanese-Speaking), 2026-10-26. Manufacturing-facility projects: equipment delivery, installations, long-lead procurement. "Japanese language proficiency is required". Bachelor's in engineering, manufacturing, PM or construction management. — [posting](https://builtin.com/job/project-manager-advanced-manufacturing-projects-japanese-speaking/10111017)
- **Workplace policy:** Location not stated (the Built In metadata is garbled).
- **Continuity: Medium** (unverified).
- **Japanese:** **Required.** Fit is adjacent: factory build-outs, not product development.

**24. Hayden AI**
- **HQ / US offices:** San Francisco (460 Bryant St).
- **Sector / what it does:** Mobile computer-vision systems for transit agencies.
- **Posting:** Principal Technical Program Manager, Hardware, $213,743–277,866, 2026-09-30. Built In remote tag only. — [posting](https://builtin.com/job/principal-technical-program-manager-hardware/11446901)
- **Continuity: Medium** (unverified). Seniority is above the candidate's level.

**25. Logitech**
- **US offices:** A San Jose CA listing exists ([dejobs](https://logitech.dejobs.org/san-jose-ca/deputy-global-sourcing-manager/1A40B3FCDE354B6B80C494644443DE4A/job/), search summary), and Dallas TX appears on the Circularity posting. Sourcing and SQE work is concentrated in Hsinchu, Taiwan.
- **Postings:** Circularity Program Lead, Dallas, $78–101K, 2026-11-20. Logitech describes "a flexible hybrid work model". Global Sourcing Manager and Sr. SQE are in Hsinchu and require Chinese. — [Circularity](https://builtin.com/job/circularity-program-lead/12367602); [Sr SQE](https://builtin.com/job/sr-supplier-quality-engineer/9712113); [company jobs](https://builtin.com/company/logitech/jobs)
- **Continuity: Low–Medium** for US-based target roles.

**26. Benchmark Electronics**
- **US sites:** Concord CA (East Bay), Rochester MN, Tempe AZ.
- **Postings:** A Program Coordinator II was listed as remote (Apr 15, 2026). An Associate Program Manager in Concord was tagged "remote work". TPM roles in Rochester MN are on-site. — [Program Coordinator II](https://diversityjobs.com/career/16552937/Program-Coordinator-Ii-California-Concord); [Assoc PM](https://www.veteranjobs.net/career/16207027/Associate-Program-Manager-California-Concord) (search summaries)
- **Continuity: Low–Medium.**

**27. Aether Biomachines** *(remote tag unverified)*
- **HQ / US offices:** Menlo Park.
- **Sector / what it does:** Enzyme-made advanced print materials shipping into defense and unmanned systems.
- **Posting:** Senior Program Manager, NPI, $130–180K, 2026-10-29. Built In remote tag, but the text says "a small team based in the San Francisco Bay Area". — [posting](https://builtin.com/job/senior-program-manager-new-product-introduction/11976893)
- **Continuity:** Treat as Bay Area on-site (Low), unless confirmed otherwise.

### C. Low continuity (single-site or on-site). Useful only as Bay Area jobs for 2027–2029, or to deprioritize

| # | Organization | Evidence (2026-12-21) | Continuity |
|---|---|---|---|
| 28 | **Mill** (food recycler; San Bruno, CA) | Senior Mechanical Global Supply Manager (2026-12-18; 20–30% international travel; bachelor's in ME/supply chain/mfg eng); Senior Product Design Engineer (2026-12-09); Ops PM, Manufacturing Readiness (2026-08-31); TPM, Hardware Operations (2026-08-17). All San Bruno; SQEs in Juárez and Guadalajara MX. — [board](https://job-boards.greenhouse.io/mill); [GSM](https://job-boards.greenhouse.io/mill/jobs/4766077005) | Low (strong Bay Area fit) |
| 29 | **Sanmina** (Fremont/San Jose) | All PM/TPM listings on-site; ITAR sites accept LPRs; $75–95K TPM. — [careers](https://careers.sanmina.com/job/164/technical_program_manager) (search summary) | Low (Bay Area) |
| 30 | **Snap / Specs Inc.** | 4+ days a week in office ("default together"); Principal TPM, San Diego listing, $213–377K, 2026-12-18; Thermal Engineer in Taipei. — [posting](https://builtin.com/job/principal-technical-program-manager/13748374) | Low |
| 31 | **Wyze** (Kirkland, WA) | Head of Supply Chain Planning, $118–177K, 2026-08-19, works with China-based partners; 7 of 8 roles hybrid. Built In says typical on-site is 3 days a week (search summary). — [posting](https://builtin.com/job/manager-supply-chain-analytics/9934958); [company jobs](https://builtin.com/company/wyze/jobs) | Low |
| 32 | **Lovesac** (Stamford CT / St. George UT) | Sr. Technical Designer, $80–95K, on-site 5 days in St. George, relocation offered; corporate non-product roles "In-Office or Remote". — [posting](https://builtin.com/job/sr-technical-designer/12326448) | Low for product |
| 33 | **YETI** (Austin) | Design Engineer II (2026-10-26), EPM II "onsite in Austin" (2026-07-08), Director/Sr EPM (Apr 2026), Industrial Designer II (2025-12-12), Packaging Engineer (in-office). Apparel PD in Denver; design engineering in Xiamen. — [company jobs](https://builtin.com/company/yeti/jobs) | Low |
| 34 | **Our Place** (LA) | Program Manager, Packaging & Collateral, $90–105K, 2026-12-08, "Able to work in office in Los Angeles". — [posting](https://builtin.com/job/program-manager-packaging-collateral/12975771) | Low |
| 35 | **Spin Master** (Toronto; engineering in Dongguan and Haiphong) | Lead Cost Engineer, 2026-12-01, #LI-Hybrid, CAN/USA listing: costing for plastics, fabrics, electronics and packaging. — [posting](https://builtin.com/job/lead-cost-engineer/12712542) | Low (US) |
| 36 | **Mattel** (El Segundo) | Development Program Management Associate II and Quality Engineer II, in-office (19 of 20 cards). — [company jobs](https://builtin.com/company/mattel/jobs) | Low |
| 37 | **Fathom Digital Manufacturing** (Hartland WI; Rochester NY) | All 6 Built In cards in-office; Program Manager in Hartland on-site (posted 2026-04-08, search summary). — [company jobs](https://builtin.com/company/fathom-digital-manufacturing/jobs); [PM](https://www.career.com/job/fathom-mfg/program-manager/j202604062102400194538) | Low |
| 38 | **Solo Brands / Solo Stove** (Grapevine TX) | Sr. Program Manager (NPI) located in Grapevine (search summary). — [listing](https://jobs.recruiter.com/jobs/11059179934-sr-program-manager) | Low |
| 39 | **Paperless Parts** (Boston) | 4 postings, all Boston (e.g., Manager, Technical Consulting, 2026-12-02). — [board](https://job-boards.greenhouse.io/paperlessparts) | Low |
| 40 | **Reli.** (Cerritos CA) | Senior Buyer (Mandarin speaking), hybrid with office days Tue/Thu, China supplier negotiation, 2026-01-14. — [posting](https://builtin.com/job/senior-buyer/6887392) | Low–Medium (Mandarin) |
| 41 | **Infinite Machine** (NYC e-scooters) | Manufacturing & Sourcing PM (2026-11-03) and Production PM, China (2026-12-16): on-site at the CM in Shanwei/Lufeng, fluent Mandarin. — [posting](https://builtin.com/job/manufacturing-sourcing-program-manager/12022386) | Not US-based |
| 42 | **Dyson** | US-relevant procurement roles are in Shanghai, Shenzhen and the Philippines; engineering is in Johor Bahru. — [company jobs](https://builtin.com/company/dyson/jobs) | Low (US) |
| 43 | **iRobot** (Bedford MA) | 5 Built In listings (2 hybrid, 2 in-office, 1 remote), e.g., Sr. Electrical Systems Engineer, hybrid Bedford. Ownership change covered in note 06. — [company jobs](https://builtin.com/company/irobot/jobs) | Low |
| 44 | **Humanscale; Kimball International** (office furniture) | Humanscale: NYC and Nogales AZ, in-office (die casting, design intern). Kimball International: 14 of 14 in-office in Jasper IN. — [Humanscale](https://builtin.com/company/humanscale/jobs); [Kimball Intl](https://builtin.com/company/kimball-international/jobs) | Low |
| 45 | **Keychain** (CPG manufacturing platform, NYC) | Implementation Manager, Remote, 2026-12-08: software implementation, not sourcing. — [posting](https://job-boards.greenhouse.io/keychain/jobs/5474895008) | n/a (adjacent) |

**Cross-references (already in other notes):**
- Xometry is multi-site (North Bethesda, Waltham, Lexington KY, Denver, LA), with Sourcing Specialist / Procurement Director / Principal Program Manager roles posted in several cities at once. — [board](https://job-boards.greenhouse.io/xometry); see note 05.
- Owlet's Built In page shows 4 of 4 remote, but only a NetSuite Supply Chain/Planning Analyst. — [company jobs](https://builtin.com/company/owlet-baby-care/jobs); see note 06 #21.
- Vesta Home: its remote/hybrid Furniture Product Development Manager listing conflicts on location (LA hybrid vs. LA remote). — [Workable](https://apply.workable.com/vestahome/jobs/view/A185F82228.md); [career.com](https://www.career.com/job/vesta-home/furniture-product-development-manager/j202604010032215647885) (search summary); see note 06 #18.

### Takeaway
About 27 additional organizations were verified with current or recent (2026) postings and a Medium-or-better continuity signal (#1–#27, excluding NEOTech on eligibility), plus 18 lower-continuity ones documented for triage. The strongest new remote-capable matches are Kimball Electronics, Celestica, Proper Voltage, Mainspring, Plexus (Japanese) and Symbotic. Helen of Troy, Sonos, Re:Build and Flex are the main multi-site transfer plays.

### Cited Findings
- See the per-organization entries above. Each line carries its source.

### Inferences
- The candidate's lack of an engineering degree is a hard filter in many engineering-titled roles (Helen of Troy Sr. PE, Curtiss-Wright SQE, Mill GSM "Bachelor's degree in mechanical engineering, supply chain management…"). It is soft in CM program/account roles (Kimball: "or relevant … Program Management experience"; Flex: "or equivalent experience") and in some sourcing roles (Sonos: "or equivalent work experience").
- Japanese is explicitly monetized in only two current or recent US postings found: Plexus and Turner & Townsend. Mandarin is required in several sourcing roles (Trafilea, Reli., Infinite Machine, Logitech Taiwan), usually at a fluent level.

### Gaps
- Celestica postings were seen only in search summaries; the live Celestica board was not fetched.
- The Plexus Japanese-speaking role is 11 months old, and its remote status comes from the Built In tag only.

---

## Notable current postings

Ordered by fit to the candidate (remote/transfer potential × functional match × eligibility). All are US-based and dated 2026 unless noted.

| Fit | Employer | Title | Workplace / location | Pay | Posted | Key requirements / notes | URL |
|---|---|---|---|---|---|---|---|
| ★★★ | Proper Voltage | Global Sourcing Manager, Mechanical | Remote OK; travel to Carlsbad CA about 2×/month | $135–160K | 2026-11-16 | Custom fab suppliers in NA and Asia; on-site Asia supplier visits; no sponsorship (n/a) | [link](https://builtin.com/job/global-sourcing-manager-mechanical/12279605) |
| ★★★ | Kimball Electronics | Global Business Manager | Remote US (Midwest/East pref.) | $110–160K | 2026-12-05 | EMS; quotes, NPI, cost models; engineering degree "very helpful, but not required" | [link](https://builtin.com/job/global-business-manager/12895349) |
| ★★★ | Kimball Electronics | Global Business Manager | Remote US (AZ/NV/UT pref.) | $120–170K | 2026-12-05 | Same family, western region | [link](https://builtin.com/job/global-business-manager/12895350) |
| ★★★ | Kimball Electronics | Global Customer Manager | Remote US (AZ/NV/UT pref.) | $120–170K | 2026-12-05 | Global travel; "engineering degree, or relevant … Program Management experience" | [link](https://builtin.com/job/global-customer-manager/12895354) |
| ★★☆ | Kimball Electronics | Global Customer Manager / Global Account Manager | Remote US (Midwest/East pref.) | $110–160K | 2026-12-05 | | [GCM](https://builtin.com/job/global-customer-manager/12895352); [GAM](https://builtin.com/job/global-account-manager/12895353) |
| ★★★ | Plexus Corp | Customer Manager/Global Account Manager (Japanese Speaking) | Built In remote tag; Neenah WI listing | $129,500–194,300 | 2026-01-20 | **Professional Japanese required**; >40% travel; may be filled | [link](https://builtin.com/job/customer-manager-global-account-manager-japanese-speaking/7791042) |
| ★★☆ | Celestica | Customer Program Manager | "Remote Employee US" (NH) | n/a | 2026 (search summary) | Primary customer interface for programs | [link](https://careers.celestica.com/job/Remote-Employee-US-Customer-Program-Manager-NH/1417477033/) |
| ★★☆ | Celestica | Technical Program Manager – Data Center Infrastructure | "Remote Employee US" (NH) | $107–148K (Dice) | 2026-08-25 (search summary) | Modular data-center form factors | [link](https://careers.celestica.com/job/Remote-Employee-US-Technical-Program-Manager-Data-Center-Infrastructure-NH/1419476233/) |
| ★★☆ | Mainspring Energy | Director, Electrical Strategic Sourcing | "This position is remote" | $193,879–228,094 | 2026-11-26 | Electrical commodities; CM onboarding (US/Mexico); senior | [link](https://builtin.com/job/director-electrical-strategic-sourcing/12500653) |
| ★★☆ | Mainspring Energy | Senior Operations Program Manager, Change Implementation | Remote tag; Menlo Park address | $130–153K | 2026-12-03 | Hardware change execution; engineering BS "or equivalent total relevant experience" | [link](https://builtin.com/job/senior-operations-program-manager-change-implementation/12757337) |
| ★★☆ | Symbotic | Senior Manager, Strategic Sourcing (Contract Manufacturing) | #LI-Remote; ≤20% travel | $147,000–215,600 | 2026-11-09 | Bachelor's; MBA highly preferred | [link](https://builtin.com/job/senior-manager-strategic-sourcing-contract-manufacturing/12141441) |
| ★★☆ | Sonos | Senior Industrial Designer, Packaging Experience | Hybrid, Goleta CA, 3 days/wk | $122–152.2K | 2026-12-09 | Structural packaging ID; sketch/CAD/physical models | [link](https://builtin.com/job/senior-industrial-designer-packaging-experience/13012686) |
| ★★☆ | Sonos | Senior Strategic Sourcing Lead | Hybrid, Boston, 2 days/wk | $101–126.8K | 2026-12-19 | Bachelor's or equivalent work experience | [link](https://builtin.com/job/senior-strategic-sourcing-lead/13788116) |
| ★★☆ | Helen of Troy (OXO) | Sr. Product Engineer, Kitchen Electrics | Hybrid NYC, Tue–Thu | $106–130K | 2026-12-03 | BS ME/EME required (degree filter); Asia manufacturing preferred | [link](https://builtin.com/job/sr-product-engineer-kitchen-electrics/12798736) |
| ★★☆ | Re:Build Manufacturing | Senior Industrial Designer | Kalamazoo MI (on-site) | n/a | 2026-10-26 | Multi-site group (18 US locations) | [link](https://job-boards.greenhouse.io/rebuildmanufacturing/jobs/4747885005) |
| ★★☆ | Mill | Senior Mechanical Global Supply Manager | San Bruno CA (on-site) | n/a | 2026-12-18 | 20–30% international travel; Bay Area only | [link](https://job-boards.greenhouse.io/mill/jobs/4766077005) |
| ★★☆ | Mill | Senior Product Design Engineer | San Bruno CA | n/a | 2026-12-09 | Bay Area only | [link](https://job-boards.greenhouse.io/mill/jobs/4762192005) |
| ★★☆ | MillerKnoll (Geiger) | Product Development Engineer – Upholstery | In-office, Hildebran NC | n/a | 2026-12-18 | Furniture NPI concept → mass production; Creo/SolidWorks | [link](https://builtin.com/job/product-development-engineer-upholstery/13766148) |
| ★★☆ | Turner & Townsend | Project Manager – Advanced Manufacturing Projects (Japanese-Speaking) | Location not stated | n/a | 2026-10-26 | **Japanese required**; factory build-out PM | [link](https://builtin.com/job/project-manager-advanced-manufacturing-projects-japanese-speaking/10111017) |
| ★★☆ | Stryker | Senior Sourcing Manager (Remote) | Remote US; 20% travel | $118,000–255,700 | 2026-12-11 | PCBAs and high-level assemblies | [link](https://builtin.com/job/senior-sourcing-manager-remote/13194598) |
| ★☆☆ | Trafilea | Sourcing & Production Lead (Chinese Speaking) | 100% remote | n/a | 2026-05-11 | Fluent Mandarin required | [link](https://builtin.com/job/sourcing-production-lead-chinese-speaking/9053721) |
| ★☆☆ | Nextpower | Sourcing Manager, US Steel Foundations | Remote USA; ≤30% travel | $160–170K | 2026-08-14 | Steel; supply-chain degree | [link](https://builtin.com/job/sourcing-manager-us-steel-foundations/9884003) |
| ★☆☆ | Flex Ltd | VP, Program Management | Remote US tag | $226,300–311,100 | 2026-08-21 | Executive; shows Flex hires PM leaders remotely | [link](https://builtin.com/job/vp-program-management/10736154) |
| ✗ | NEOTech | Global Commodity Manager Mechanical & Electromechanical | Fully remote | $100–120K | 2026-11-27 | **US citizen required, so not eligible** | [link](https://builtin.com/job/global-commodity-manager-mechanical-electromechanical-26496/12554802) |

### Takeaway
The best near-term applications are Proper Voltage (GSM–Mechanical), Kimball Electronics (GBM/GCM), Plexus (Japanese-speaking CM, if still open) and Celestica (Customer PM). For a Bay Area start in 2027, add Mill and Mainspring. The Sonos packaging ID role is a design-forward hybrid option, but it is tied to Goleta.

### Cited Findings
- See the table rows; each links to its posting.

### Inferences
- Several Kimball, Mainspring and Proper Voltage postings are fresh (late Nov to mid-Dec 2026). They may still be open in January 2027, but hiring may close before the candidate's Jan 2027 Monterey move.

### Gaps
- No pay data for Celestica (except the Dice TPM figure), Re:Build, Mill, MillerKnoll or Turner & Townsend.

---

## Caveats

### Takeaway
Treat the remote status of Built In-tagged roles as provisional unless the posting text confirms it. Several attractive matches carry eligibility, degree or seniority filters.

### Cited Findings
- **Built In's "TELECOMMUTE"/Remote tag disagrees with the posting text in several cases:**
  - Proper Voltage Prototype Buyer: tagged, but "This job is on site with engineering". — [posting](https://builtin.com/job/prototype-buyer/12478873)
  - Aether Sr PM NPI: tagged, but "a small team based in the San Francisco Bay Area". — [posting](https://builtin.com/job/senior-program-manager-new-product-introduction/11976893)
  - Logitech Circularity Program Lead: tagged, but "Location: Dallas, TX". — [posting](https://builtin.com/job/circularity-program-lead/12367602)
  - Hayden AI, the Mainspring Ops PM roles, Hadrian and Plexus (Japanese): no remote wording in the description.
- **Eligibility:**
  - NEOTech requires US citizenship. — [posting](https://builtin.com/job/global-commodity-manager-mechanical-electromechanical-26496/12554802)
  - Hadrian's ITAR language includes lawful permanent residents. — [posting](https://builtin.com/job/strategic-sourcing-manager/7383676)
  - Sanmina's ITAR sites accept LPRs. — [Sanmina](https://careers.sanmina.com/job/1278/associate_program_manager) (search summary)
- **Name collisions excluded:** Built In "Plexus" (legal OS), "Flex" (fintech) and Lever "brilliant" (Brilliant.org) are different companies. — [Plexus legal](https://builtin.com/job/account-manager-fully-remote/9902431); [Flex fintech](https://builtin.com/job/senior-strategic-account-manager/12425879)
- **Older postings:**
  - Plexus JP role: 2026-01-20.
  - Trafilea: 2026-05-11.
  - Hadrian: 2026-08-22.
  - Nextpower: 2026-08-14.
  - These may be closed even though the Built In pages still render.
- **Search-summary-only facts (not opened in full):** Celestica remote postings; Sanmina on-site listings; Benchmark remote coordinator; Fathom on-site PM; Solo Stove Grapevine PM; Wyze's "3 days a week".

### Inferences
- Because remote design roles at consumer and furniture brands are rare, a realistic plan has two paths:
  - (a) Target a remote CM or sourcing role now (Kimball, Celestica, Proper Voltage), or
  - (b) Take a Bay Area role in 2027 (Mill, Mainspring, Sanmina, Triple Ring) and negotiate remote or transfer terms before the 2029 move.
- Multi-site brands (Helen of Troy, Sonos, MillerKnoll, Re:Build, Flex) give a transfer option but no remote guarantee.

### Gaps
- **2025–2026 corporate news** (layoffs, M&A) was not researched for most organizations in this note, apart from what the postings say (e.g., Snap's Specs Inc. subsidiary; the Nextracker → Nextpower name). Check health signals before applying, especially for Proper Voltage, Aether and Infinite Machine (startups).
- **Unreadable boards:** Live boards for the Workday/Rippling/iCIMS brands (Logitech, Celestica, Sanmina, Benchmark, Steelcase/HNI, Haworth, Lovevery, Anker, Wyze, Traeger, Weber) could not be read directly. Counts come from Built In mirrors, which show only the first 20 cards.
- **Product-development consultancies and sourcing platforms with no evidence found:** Dragon Innovation, Bresslergroup, Ximedica, Kablooe, Pietra, Sourcify, Anvyl, Rapid Fab. No 2026 postings or status could be found within the search budget, and I could not confirm whether these companies are still active.
- **Japanese-specific remote roles:** Beyond Plexus, Turner & Townsend and APA (note 06), none were found in design or manufacturing. A generic search turned up only contract QE roles and Japan-based liaison roles. — [search summary sources: Dice QE (Japanese)](https://www.dice.com/job-detail/68c2f898-396f-4c1e-818b-1d3ef1a93e0f); [JobLeads SQE](https://www.jobleads.com/us/job/supplier-quality-engineer--united-states--e6c9d493ef26dbde7c89e9c0f6f9182dd)
