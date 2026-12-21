# Gap-filling: South Bay hardware & semiconductor-equipment employers with multiple US sites (plus Joby status)

Research date: 2026-12-21. Scope: South Bay (San Jose, Santa Clara, Sunnyvale, Milpitas, Fremont, Livermore, Alameda) employers with many US sites, where an internal transfer after a later US move is plausible. Role families covered: NPI program management, supplier quality/development, sourcing/commodity management, mechanical/product design, prototyping, industrial design and CMF.

**Method and data quality**
- **Built In** (builtin.com) is the main source for current postings. Its job pages carry the employer's own description inside a JSON-LD block, and I parsed that with curl. These fields come from Built In's JSON-LD: posting date ("datePosted"), pay ("baseSalary"), location and description text. "validThrough" is Built In's 30-day window, **not** the employer's closing date.
- **Built In's "In-Office / Hybrid / Remote" tags are unreliable.** For example, HPE and Cisco postings tagged "In-Office" state "Hybrid … 2 days per week" or "twice in a week" in the employer text. Where I had the full description, I used the employer's own wording over the tag.
- **Blocked sources.** Workday sites, Joby's iCIMS board (careers-jobyaviation.icims.com), Teal, 8VC's job board, lucidmotors.com and weareroku.com could not be read from this session. Facts from those come from web-search summaries and are marked **[search summary]**.
- **Board probes.** Outset Medical's Greenhouse board was read directly. jobs.lever.co/sila belongs to an unrelated HVAC company ("Sila Services"), not Sila Nanotechnologies, so it was discarded.
- **Already covered elsewhere.** Tesla and Zoox are in note 05, Intuitive industrial design in note 04, and Joby in note 05. This note adds new data only.
- **Commute.** Monterey to San Jose/Santa Clara is about 75–90 min each way (carried over from earlier notes).

---

## Findings

### Takeaway
Few South Bay hardware employers both hire for these role families now and publish a ≤3-day office policy. The best verified matches are:
- **HPE** (NPI PM and commodity managers, "Hybrid … on average 2 days per week")
- **Cisco** (sourcing commodity managers, "hybrid … twice in a week")
- **Lam Research** (two published hybrid models: Virtual Flex 1–2 days or On-site Flex 3+ days)
- **Agilent** (procurement buyer, Santa Clara hybrid or remote anywhere in the US)

All four have several US sites. Semiconductor-equipment makers (Applied, KLA, Onto), medtech (Intuitive, Penumbra, Shockwave) and Joby hire actively in these families. Their roles are mostly on-site, and many design and NPI-engineering postings require an engineering bachelor's degree.

### Cited Findings
- **HPE.** "Hardware NPI Program Manager" (San Jose, $109,500–$220,500, posted 2026-12-10) states: "This role has been designed as 'Hybrid' with a requirement that you will work on average 2 days per week from an HPE office." Degree: "Bachelor's or Master's degree in Business Management, Engineering, Computer Sciences, or equivalent." — [Built In](https://builtin.com/job/hardware-npi-program-manager/13081193)
- **HPE.** "Global Commodity Manager – Voltage Regulators" (Sunnyvale, $109,500–$220,500, posted 2026-12-04) uses the same 2-days-a-week hybrid wording. Degree: "First-level university degree or equivalent experience." — [Built In](https://builtin.com/job/global-commodity-manager-voltage-regulators/12823081)
- **Cisco.** "Sourcing Commodity Manager – Optics – CW & Pump Lasers" (San Jose / Taipei, posted 2026-12-11) states: "This is a hybrid role based twice in a week at the Cisco Office." Application window "expected to close on: 12/21/2026." — [Built In](https://builtin.com/job/sourcing-commodity-manager-optics-cw-pump-lasers/13184019)
- **Lam Research** publishes two hybrid models in its postings: "'On-site Flex' you'll work 3+ days per week on-site at a Lam or customer/supplier location … 'Virtual Flex' you'll work 1-2 days per week on-site." — [Lam Strategic Commodity Manager 5, Built In](https://builtin.com/job/strategic-commodity-manager-5/13183110); [Lam TPM 3, Built In](https://builtin.com/job/technical-program-manager-3/13703264)
- **Agilent.** "Procurement Buyer – Genomics Materials" (posted 2026-12-18, $82,480–$154,650) states: "This position is based at Agilent's Santa Clara, CA site, or can be performed remotely from anywhere in the United States. Candidates based in the Santa Clara area will work a hybrid schedule on site." — [Built In](https://builtin.com/job/procurement-buyer-genomics-materials/13745666)
- **Intel** raised its in-office requirement from three to four days, effective Sept 1, 2025, and announced about 25,000 job cuts (about 15%) in 2025. — [TechCrunch](https://techcrunch.com/2025/04/24/intel-mandates-four-days-in-the-office/); [Tom's Hardware](https://www.tomshardware.com/pc-components/cpus/intel-ceo-announces-layoffs-restructuring-expanded-return-to-office-mandate)
- **Medtronic** raised its US hybrid requirement from three to four office days starting Sept 2, 2025. In July 2026 it extended four-day on-site work to remote staff near its Minneapolis-area sites. — [Star Tribune](https://www.startribune.com/medtronic-back-to-work/601364254); [MassDevice](https://www.massdevice.com/medtronic-return-to-office-remote-workers-hybrid/) [search summary]
- **KLA.** A Milpitas "Sr. Mechanical Design Engineer" posting says "Full-time onsite required." — [Built In](https://builtin.com/job/sr-mechanical-design-engineer-opto-mechanical-thermal-systems/13667529)
- **Bloom Energy.** Its San Jose commodity role is "a fully on-site, in office role." — [Built In](https://builtin.com/job/senior-electronics-commodity-manager/12578851)
- **Export control.** Onto Innovation's notice confirms that permanent residents are not the group needing export licensing review: "U.S. export licensing review may be necessary for applicants who are not U.S. Citizens, Permanent Residents, or other protected persons under 8 U.S.C. 1324b(a)(3)." — [Built In](https://builtin.com/job/senior-manufacturing-npi-program-manager/13213970)

### Inferences
- The realistic ≤3-day hybrid South Bay targets are mainly **supply-chain / sourcing / NPI-program** roles at large multi-site companies (HPE, Cisco, Lam, Agilent, Western Digital).
  - **Design-engineering** roles at the same firms are usually on-site and degree-gated (KLA, Intuitive Staff Supplier Engineer, Shockwave, HP Inc.).
- **Degree fit.** The candidate's non-engineering B.A. fits best where the posting says "Business … or equivalent", "Bachelor's degree or equivalent" or "equivalent experience":
  - HPE NPI PM / commodity, Cisco SCPM, Lam commodity, Applied CoE NPI SCPM, Agilent buyer, Entegris, Western Digital sourcing, Penumbra procurement, Joby GSM Lead / Aircraft TPM.
- **Continuity after a move.** The strongest options are Agilent (remote-US buyer; supplier-quality lead can live near any of about 13 US sites) and HPE/Cisco/Lam (hybrid, multi-site). Remote supplier-quality roles also exist at NVIDIA (Texas), GE Aerospace and Honeywell (see postings).

### Gaps
- No official 2026 company-wide office policy was found for Applied Materials, KLA, Cisco, NVIDIA, AMD, Western Digital, Sandisk, Seagate, Supermicro, Intuitive, Boston Scientific or Abbott. Third-party trackers (Flex Index, Buildremote) conflict, and Flex Index pages are AI-generated and editable by anyone.
- No relevant current postings were found on Built In for: Supermicro, AMD, Sandisk, Seagate, GoPro, Enphase, Ouster, Netgear, Ubiquiti, eero, Ichor, MKS Instruments or Abbott. Their own boards (Workday / custom sites) were not readable.

---

## Organizations

Continuity scale: **High** = remote-US roles in these families exist; **Medium** = hybrid with several US sites or some remote roles; **Low** = single site and on-site.

### A. Semiconductor equipment & materials

#### 1. Lam Research — Continuity: MEDIUM
- **HQ / US sites:** Fremont, CA. Postings also show Livermore, CA and Tualatin, OR. — [Built In Livermore](https://builtin.com/job/strategic-commodity-manager-5/13183110); [Built In Tualatin card (12 days ago, about 2026-12-09)](https://builtin.com/job/strategic-commodity-manager-5/13043491)
- **What it does:** wafer-fabrication equipment (etch/deposition).
- **Why it fits:** global supply-chain and commodity management with heavy supplier coordination in Asia, and a published hybrid model.
- **Role titles to target:** Strategic Commodity Manager, Technical Program Manager, Supplier Quality, NPI program roles.
- **Workplace policy:** postings define "On-site Flex" (3+ days on-site) and "Virtual Flex" (1–2 days on-site). Each role is assigned one. The Livermore commodity posting adds that it "is relevant to applicants that reside or work onsite in the California, San Francisco Bay Area only." — [Built In](https://builtin.com/job/strategic-commodity-manager-5/13183110)
- **Degree filters:**
  - Strategic Commodity Manager 5: "Bachelor's degree or equivalent is required with 4-6 years of supervisory experience"
  - TPM 3: "Bachelor's degree with 5+ years"
- **Postings:**
  - Strategic Commodity Manager 5 — Livermore — $137,600–$265,200 — posted 2026-12-11 — [link](https://builtin.com/job/strategic-commodity-manager-5/13183110)
  - Technical Program Manager 3 — Fremont — $100,800–$200,200 — posted 2026-12-17 — [link](https://builtin.com/job/technical-program-manager-3/13703264)
  - Strategic Commodity Manager 5 — Tualatin, OR — (card) — [link](https://builtin.com/job/strategic-commodity-manager-5/13043491)
- **News:** no 2026 Lam layoff found (search returned none).
- **Careers:** [Built In company page](https://builtin.com/company/lam-research-corporation/jobs) (the official Workday site was not read).

#### 2. Applied Materials — Continuity: MEDIUM
- **HQ / US sites:** Santa Clara, CA. Postings also show Austin, TX. Gloucester MA and Kalispell MT were not verified here.
- **What it does:** largest US semiconductor-equipment maker.
- **Why it fits:** many NPI supply-chain program managers and supplier engineers. Santa Clara + Austin postings make a Texas transfer path plausible.
- **Role titles to target:** CoE NPI Supply Chain Program Manager, NPI Supplier Engineer, Supplier Engineer, Manager Supplier Engineer, NPI Materials Program Manager.
- **Workplace policy (unclear):**
  - All postings read are tagged In-Office, and none states hybrid terms.
  - Built In's culture page says a return-to-office policy requires many new hires in engineering/manufacturing to be on-site five days. Flex Index (AI-generated) says Tue/Wed office days. — [search summary of Built In culture FAQ](https://builtin.com/company/applied-materials/faq/culture-values); [Flex Index](https://flexindex.com/company/applied-materials)
  - Applied's careers page says remote/hybrid eligibility "will be stated within the job description details". — [Applied careers](https://www.appliedmaterials.com/us/en/careers.html?ss=paid) [search summary]
- **News:** in October 2025 Applied announced about a 4% global workforce cut (about 1,400 jobs). A WARN tracker lists 363 affected employees effective 2025-12-23. — [DatacenterDynamics](https://www.datacenterdynamics.com/en/news/applied-materials-to-cut-4-of-global-workforce-as-it-struggles-with-revenue-loss-from-china-export-restrictions/); [WARN tracker](https://www.warntracker.com/layoff/applied-materials-2025-12-23) [search summary]
- **Degree filters:**
  - CoE NPI SCPM: "BA/BS in Business, Engineering, Supply Chain, or related field" (flexible)
  - Supplier Engineer: "Bachelor's degree in Mechanical Engineering, Manufacturing Engineering, Test Engineering, or a related engineering discipline" + 7 years (hard)
- **Postings:**
  - CoE NPI Supply Chain Program Manager — Santa Clara — $133,500–$183,500 — posted 2026-11-05 — [link](https://builtin.com/job/coe-npi-supply-chain-program-manager/12100598)
  - Manager, Supplier Engineer — Santa Clara — $147,000–$202,500 — posted 2026-11-13 — [link](https://builtin.com/job/manager-supplier-engineer/12224945)
  - ALD NPI Materials Program Manager (B4) — Santa Clara — $124,000–$171,000 — posted 2026-12-18 — "Relocation Eligible: No" — [link](https://builtin.com/job/ald-npi-materials-program-manager-b4/13782853)
  - Supplier Engineer — Austin / Santa Clara — $116,000–$159,500 — posted 2026-12-18 — [link](https://builtin.com/job/supplier-engineer/13782713)
  - NPI Supplier Engineer — Austin — $96,000–$132,000 — posted 2026-12-19 — [link](https://builtin.com/job/npi-supplier-engineer/13800092)
- **Careers:** [Applied careers](https://www.appliedmaterials.com/us/en/careers.html?ss=paid); [Built In](https://builtin.com/company/applied-materials/jobs)

#### 3. KLA — Continuity: MEDIUM-LOW
- **HQ / US sites:** Milpitas, CA. Postings also show Ann Arbor, MI (Sr TPM, 3 days ago) and Totowa, NJ (Mechanical Design Engineer, 3 days ago). — [Built In Ann Arbor](https://builtin.com/job/sr-technical-program-manager-software-systems/13757253); [Built In Totowa](https://builtin.com/job/mechanical-design-engineer/13757254)
- **What it does:** wafer inspection and metrology equipment.
- **Why it fits:** mechanical design and opto-mechanical work, plus multi-site transfer paths.
- **Workplace policy:**
  - The Milpitas Sr. ME posting says "Full-time onsite required."
  - Flex Index claims 3 office days, but its pages are AI-generated and unverified. Buildremote says the policy is "not stated publicly". — [Built In](https://builtin.com/job/sr-mechanical-design-engineer-opto-mechanical-thermal-systems/13667529); [Flex Index](https://www.flexindex.com/company/kla); [Buildremote](https://buildremote.co/rto-tracker/kla/) [search summary]
- **Degree filters:** "Doctorate … 3 years; Master's … 6 years; Bachelor's Level Degree and related work experience of 8 years" (degree required; field not limited in the excerpt).
- **Postings:** Sr. Mechanical Design Engineer (Opto-Mechanical/Thermal) — Milpitas — $141,300–$207,233 — posted 2026-12-16; asks for CAD (Creo preferred). — [link](https://builtin.com/job/sr-mechanical-design-engineer-opto-mechanical-thermal-systems/13667529)
- **Careers:** [Built In](https://builtin.com/company/kla/jobs)

#### 4. Onto Innovation — Continuity: MEDIUM-LOW
- **HQ / US sites:** Wilmington, MA. Large Milpitas site. The Commodity Business Manager is listed in Milpitas or Wilmington.
- **What it does:** process control / metrology and lithography for semiconductors.
- **Why it fits:** Milpitas has a Senior Manufacturing NPI Program Manager opening. Two US sites give a transfer path.
- **Workplace policy:** tagged In-Office. No hybrid wording in the text read.
- **Degree filters:** NPI PM requires a "Bachelor's degree in Engineering, Manufacturing, or a related technical discipline" + 6 years of NPI (hard filter for this candidate).
- **Postings:**
  - Senior Manufacturing NPI Program Manager — Milpitas — $92,000–$138,000 — posted 2026-12-12 — [link](https://builtin.com/job/senior-manufacturing-npi-program-manager/13213970)
  - Commodity Business Manager — Milpitas / Wilmington — $144,000–$216,000 — posted 2026-12-12 — [link](https://builtin.com/job/commodity-business-manager/13214086)
- **Note:** export-compliance text treats permanent residents as protected persons (same postings).

#### 5. Entegris — Continuity: MEDIUM (but no South Bay hub in these postings)
- **US sites in postings:** Aurora IL, Bedford MA, Round Rock TX, Colorado Springs CO.
- **What it does:** specialty chemicals, filtration and materials for semiconductors.
- **Workplace policy:** "based in one of our Aurora, Illinois; Bedford, Massachusetts; or Round Rock, Texas facilities and is hybrid (3 days per week onsite)."
- **Degree filters:** "Bachelor's degree or equivalent from an accredited university" + 4 years procurement.
- **Postings:**
  - Senior Specialist, Commodity Manager — $110,000–$125,000 — posted 2026-11-30 — [link](https://builtin.com/job/senior-specialist-commodity-manager/12601650)
  - Senior Engineer, NPI Engineering — Colorado Springs, $95k–$120k (card, 9 days ago) — [link](https://builtin.com/job/senior-engineer-new-product-introduction-engineering/13206011)
  - Senior Engineer, NPI Engineering — Aurora IL, $135k–$150k (card, about 1 month) — [link](https://builtin.com/job/senior-engineer-new-product-introduction-engineering/11921963)
- **Inference:** relevant mainly as a **post-move** employer, not for the Monterey years.

#### 6. FormFactor — Continuity: LOW (data thin)
- **Sites:** Livermore, CA (probe cards). Postings also show Farmers Branch, TX.
- **Postings:**
  - Engineering Technician — Livermore — card, 5 days ago — [link](https://builtin.com/job/engineering-technician/13498576)
  - NPI Manufacturing Execution Systems Coordinator — Farmers Branch, TX — card, about 3 months ago — [link](https://builtin.com/job/new-product-introduction-manufacturing-systems-coordinator/11285497)
- No PM, sourcing or design role found.

#### 7. Ultra Clean Holdings (UCT) — Continuity: unknown
- Hayward, CA HQ. Only one relevant posting found: Customer Quality Engineer, Phoenix, AZ (card, 2 days ago). — [link](https://builtin.com/job/customer-quality-engineer/13786025)
- Office policy not found.

#### 8. Axcelis — Continuity: LOW for the Bay Area
- Beverly, MA. Sustainable Packaging Engineer, $117k–$176k (card, 12 days ago). — [link](https://builtin.com/job/sustainable-packaging-engineer/13022703)
- No Bay Area roles.

**Not found / not verified:** Ichor (Fremont) and MKS Instruments had no relevant postings on Built In. Their boards were not readable.

### B. Computing, networking, storage, test & measurement

#### 9. Hewlett Packard Enterprise (HPE; includes Juniper) — Continuity: MEDIUM-HIGH
- **US sites in postings:** San Jose and Sunnyvale CA, Spring TX, Chippewa Falls WI. — [Chippewa Falls card](https://builtin.com/job/thermal-mechanical-design-engineer-liquid-cooled-hpc-systems/12480595)
- **What it does:** servers, storage, networking, HPC.
- **Why it fits:** hardware NPI PM and commodity-manager roles, hybrid 2 days a week, flexible degree wording.
- **Workplace policy:** "Hybrid … on average 2 days per week from an HPE office" on the San Jose NPI PM and Sunnyvale commodity roles. Some other roles are designated "Onsite", e.g. the NPI PM in Spring TX / Heredia, posted 2026-10-06. — [link](https://builtin.com/job/new-product-introduction-npi-program-manager/11534944)
- **Degree filters:** "Business Management, Engineering, Computer Sciences, or equivalent"; "First-level university degree or equivalent experience".
- **Postings:**
  - Hardware NPI Program Manager — San Jose — $109,500–$220,500 — posted 2026-12-10 — hybrid 2 days/week — 4–6 years; PMP preferred — [link](https://builtin.com/job/hardware-npi-program-manager/13081193)
  - Global Commodity Manager – Voltage Regulators — Sunnyvale — $109,500–$220,500 — posted 2026-12-04 — hybrid 2 days/week — [link](https://builtin.com/job/global-commodity-manager-voltage-regulators/12823081)
  - Global Commodity Manager – Timing and Logic Devices — Sunnyvale — $110k–$221k (card) — [link](https://builtin.com/job/global-commodity-manager-timing-and-logic-devices/12823084)
  - Commodity Sr. Manager – Interconnect — Sunnyvale — $124k–$251k (card, about 2026-12-04) — [link](https://builtin.com/job/commodity-sr-manager-interconnect-procurement-supply-chain/12881415)
  - Sr. Strategic Sourcing Manager — Sunnyvale — $124k–$251k (card, about 1 month) — [link](https://builtin.com/job/sr-strategic-sourcing-manager/12356607)
- **Careers:** [Built In](https://builtin.com/company/hewlett-packard-enterprise/jobs)

#### 10. Cisco — Continuity: MEDIUM-HIGH
- **Sites:** San Jose, CA HQ. Other US sites were not verified in this pass.
- **What it does:** networking and security hardware/software.
- **Why it fits:** silicon / optics NPI supply-chain and sourcing roles. One commodity role is jointly sited with Taipei, which suits Mandarin.
- **Workplace policy:**
  - The posting says "hybrid role based twice in a week at the Cisco Office" (optics commodity).
  - Company statements describe broad hybrid flexibility. A tracker lists 0 required days (undated, unverified). — [Built In](https://builtin.com/job/sourcing-commodity-manager-optics-cw-pump-lasers/13184019); [Cisco "Moving to a hybrid world"](https://cisco.com/c/en/us/solutions/cisco-on-cisco/moving-to-a-hybrid-world.html); [Buildremote list](https://buildremote.co/?p=23490) [search summary]
- **Degree filters:**
  - SCPM: bachelor's listed under *Preferred* ("or equivalent education and experience")
  - Sr TPM Wireless HW: *minimum* "Bachelor's degree in electrical, industrial, mechanical, or a related engineering field" + 7 years (hard)
- **Postings:**
  - Silicon NPI Supply Chain Program Manager — San Jose — $170,000–$277,900 — posted 2026-12-02 — [link](https://builtin.com/job/silicon-npi-supply-chain-program-manager-scpm/12751330)
  - Sourcing Commodity Manager – Optics — San Jose / Taipei — posted 2026-12-11 — closes 12/21/2026 — [link](https://builtin.com/job/sourcing-commodity-manager-optics-cw-pump-lasers/13184019)
  - Mixed Signal & Timing Sourcing Commodity Manager — San Jose — $144k–$236k (card, reposted about 2026-12-02) — [link](https://builtin.com/job/mixed-signal-timing-sourcing-commodity-manager/12580319)
  - Senior TPM – Wireless Hardware — San Jose — $136,500–$259,100 — posted 2026-12-18 — [link](https://builtin.com/job/sr-hardware-engineering-program-manager/13755745)

#### 11. NVIDIA — Continuity: MEDIUM-HIGH
- **Sites:** Santa Clara, CA HQ. A remote Texas role was posted.
- **What it does:** GPUs and AI systems hardware.
- **Why it fits:** NPI PM for hardware bring-up, plus supplier-quality roles that include remote-US options.
- **Workplace policy:** the NPI PM is tagged In-Office. A tracker lists NVIDIA as "remote-first", which is undated and unverified. — [Buildremote list](https://buildremote.co/?p=23490) [search summary]
- **Degree filters:**
  - NPI PM: "BS degree or equivalent experience in Electrical or Mechanical Engineering preferred" + 8 years
  - SQE: "MS in EE/ME/Manufacturing … or equivalent experience" + 5 years
- **Postings:**
  - Senior NPI Program Manager — Santa Clara — $168,000–$258,750 — posted 2026-10-31 (reposted) — [link](https://builtin.com/job/senior-npi-program-manager/10921320)
  - Senior Supplier Quality Engineer — **Remote, TX** — $142,500–$279,500 — posted 2026-12-17; "accepted at least until December 20, 2026" — [link](https://builtin.com/job/senior-supplier-quality-engineer/13707850)
  - Senior FA Engineer – Supplier Quality — Santa Clara — $143k–$325k (card, about 2026-12-11) — [link](https://builtin.com/job/senior-fa-engineer-supplier-quality/13187083)

#### 12. Agilent Technologies — Continuity: HIGH
- **Sites:** Santa Clara, CA HQ. The supplier-quality posting lists 13+ US sites, including Folsom, La Jolla and Carpinteria CA; Boulder, Frederick and Colorado Springs CO; Corvallis OR; Tampa FL; Newark and Wilmington DE; Wood Dale IL; Lexington and Chicopee MA. — [Built In](https://builtin.com/job/supplier-quality-category-pillar-lead-specialized-technology/12250765)
- **What it does:** life-science and chemical-analysis instruments.
- **Why it fits:**
  - Hardware supply chain with remote-US eligibility.
  - The supplier-quality lead can be based near any Agilent office, so the job could follow the candidate after a move.
- **Workplace policy:**
  - Buyer: "based at Agilent's Santa Clara, CA site, or can be performed remotely from anywhere in the United States."
  - Supplier Quality lead: "must reside within 45-60 minutes of an Agilent office location. This role is not a remote or hybrid opportunity." 35% travel.
- **Degree filters:**
  - Buyer: "Bachelor's or Master's … Supply Chain Management, Business Administration, Operations Management, or a related field, or equivalent combination of education and experience"
  - SQ lead: "Bachelor's degree in Engineering, Quality or Manufacturing **preferred**"
- **Postings:**
  - Procurement Buyer – Genomics Materials — Santa Clara or remote US — $82,480–$154,650 — posted 2026-12-18; applications "until at least December 24, 2026" — [link](https://builtin.com/job/procurement-buyer-genomics-materials/13745666)
  - Supplier Quality Category/Pillar Lead – Specialized Technology — multi-site — US pay text includes "$119,200" (the full range was not captured) — posted 2026-12-20 — [link](https://builtin.com/job/supplier-quality-category-pillar-lead-specialized-technology/12250765)
- **Inference:** fit is moderate. The roles are procurement and quality, not design. Agilent was not on the original candidate list but meets the multi-site and remote criteria best.

#### 13. HP Inc. — Continuity: MEDIUM
- **Sites:** Palo Alto HQ. Postings also show Corvallis OR, Vancouver WA and Spring TX. — [Built In HP jobs](https://builtin.com/company/hp/jobs)
- **What it does:** PCs and printers.
- **Workplace policy:**
  - In a 2023 interview, an HP executive said there was "no official HP corporate mandate". Attendance averaged 2–3 days a week, with engineers often in more. — [Computerworld](https://www.computerworld.com/article/3706271/hp-exec-theres-no-going-back-to-the-pre-pandemic-workplace.html) [search summary]
  - No 2026 policy found.
- **News:** HP plans to cut up to about 6,000 jobs worldwide by fiscal 2028 (AI-driven efficiency). — [CFO Dive](https://www.cfodive.com/news/hp-cites-ai-push-slash-6000-jobs-2028/806595/) [search summary]
- **Degree filters:** Experienced Mechanical Design Engineer requires a "Bachelor's (undergraduate) degree or higher in Mechanical Engineering, Physics, or related discipline" (hard).
- **Postings:**
  - Experienced Mechanical Design Engineer — Corvallis, OR — $93,400–$153,850 — posted 2026-12-18 — [link](https://builtin.com/job/experienced-mechanical-design-engineer/13695127)
  - Engineer Program Manager, Commercial Personal Systems — Spring, TX (card, about 2026-12-20) — [link](https://builtin.com/job/engineer-program-manager-commercial-personal-systems/13626255)
- No South Bay hardware-design posting seen in this pass.

#### 14. Western Digital — Continuity: MEDIUM
- **Sites:** San Jose HQ; Fremont. Other US sites were not verified here.
- **What it does:** HDD storage (flash was spun off as Sandisk).
- **Workplace policy:** Built In tags these roles "Hybrid". Flex Index says 3 days a week (AI-generated); Buildremote says "not stated publicly". — [Flex Index](https://www.flexindex.com/company/western-digital); [Buildremote](https://buildremote.co/rto-tracker/western-digital/) [search summary]
- **Degree filters:** "Bachelor's degree with 10+ years of experience in indirect strategic sourcing" (any field).
- **Postings:**
  - Senior Manager – Strategic Sourcing – MRO — Fremont — $139,500–$186,000 — posted 2026-12-10 — indirect sourcing; weaker fit — [link](https://builtin.com/job/senior-manager-strategic-sourcing-mro-maintenance-repair-operations/13107402)
  - Supply Chain Business Process Architect — San Jose, Hybrid — $192k–$256k (card) — [link](https://builtin.com/job/supply-chain-business-process-architect/13188498)

#### 15. Intel — Continuity: LOW-MEDIUM (fails the ≤3-day rule)
- **Sites:** Santa Clara HQ; Hillsboro OR; Phoenix/Chandler AZ.
- **Workplace policy:** 4 days in office since 2025-09-01; about 25k cuts in 2025. — [TechCrunch](https://techcrunch.com/2025/04/24/intel-mandates-four-days-in-the-office/)
- **Postings:**
  - Advanced Packaging Materials Sr Commodity Manager — "onsite presence at either our Hillsboro, Oregon OR Phoenix, Arizona site" — $107,990–$152,460 — posted 2026-12-16 — "Bachelor's or Master's degree in Business, Supply Chain, Engineering, or a related field" — [link](https://builtin.com/job/advanced-packaging-materials-sr-commodity-manager/13674445)
  - Assembly and Test Commodity Manager — Phoenix — $128k–$214k (card) — [link](https://builtin.com/job/assembly-and-test-commodity-manager/12589387)
- **Inference:** only relevant as a **post-move** option in Oregon or Arizona.

#### 16. Arista Networks — Continuity: LOW-MEDIUM
- **Sites:** Santa Clara; Roseville CA.
- **Postings:**
  - Technical Program Manager, Hardware (PEL) — Santa Clara — $145,000–$250,000 — posted 2026-09-20 (may be stale) — "Bachelor's degree in mechanical, electrical, industrial engineering or equivalent experience" — [link](https://builtin.com/job/technical-program-manager-hardware-pel/11269082)
  - Same role in Roseville — $130k–$350k — [link](https://builtin.com/job/technical-program-manager-hardware-pel/11269081)
- **Workplace policy:** tagged In-Office. No policy text found.

#### 17. Lumentum — Continuity: MEDIUM-LOW
- **Sites:** San Jose HQ (optical components). Its posting is paired with Nanshan (Shenzhen), China. — [link](https://builtin.com/job/lead-supplier-quality-engineer-optical-transceiver-products/10442133)
- **Posting:** Lead Supplier Quality Engineer – Optical Transceiver Products — San Jose — posted 2026-12-18 (reposted) — Bachelor's in Optical/EE/Physics/ME required — $135k–$193k (card).
- **Inference:** Mandarin and China-supplier experience are relevant, but the role is degree-gated.

#### 18. Microchip — Continuity: LOW fit
- Engineer I – Product (NPI) — San Jose — $72k–$143k — entry-level; reposted about 3 months ago. — [link](https://builtin.com/job/engineer-i-product-new-product-introduction/10608911)

#### 19. Roku — Continuity: LOW fit
- Only non-hardware PM roles were found: Program Manager, Sales & Retail Ops, San Jose, $140k–$170k; Sr TPM – The Roku Channel. — [link](https://builtin.com/job/program-manager-sales-retail-operations/13275202)
- Roku's board redirects to weareroku.com, which was not readable.

### C. Energy, batteries, mobility

#### 20. Bloom Energy — Continuity: LOW-MEDIUM
- **Sites:** San Jose HQ; Newark, DE manufacturing (Staff Manufacturing Engineer, Newark DE, card). — [link](https://builtin.com/job/staff-manufacturing-engineer/13367210)
- **Workplace policy:** "This is a fully on-site, in office role" (commodity manager).
- **Postings:**
  - Senior Electrical Commodity Manager — San Jose — $141,900–$204,100 — posted 2026-12-17 — [link](https://builtin.com/job/senior-electronics-commodity-manager/12578851)
  - Senior Purchasing Manager — San Jose (card, about 2026-12-11) — [link](https://builtin.com/job/senior-purchasing-manager/13151116)
  - Staff Engineer NPI (Electronics) — locations include Bengaluru — [link](https://builtin.com/job/staff-engineer-npi/9206922)

#### 21. Sila Nanotechnologies — Continuity: LOW-MEDIUM
- **Sites:** Alameda, CA; Moses Lake, WA plant.
  - A Sila executive told GeekWire in early 2026 that the plant was being commissioned and would begin producing for automotive customers "beginning in March". Production start was not confirmed. — [GeekWire](https://www.geekwire.com/2026/battery-company-group14-furloughs-workers-at-washington-factory-just-as-rival-sila-ramps-up/) [search summary]
- **What it does:** silicon-anode battery materials.
- **Posting:** Principal NPI Integration Engineer, CaaP — Alameda — $151,000–$191,000 — posted 2026-12-18 — tagged "#LI-Onsite"
  - Degree: Bachelor's in ChemE/MatSci/ME required (hard)
  - Preferred: "Fluency in Mandarin, Korean, or Japanese (to support Asian manufacturing partner interfaces)"
  - — [link](https://builtin.com/job/principal-npi-integration-engineer-caap/13779857)
- **Inference:** Sila values Japanese, but this role's degree filter is likely a blocker.

#### 22. Lucid Group — Continuity: LOW (high risk)
- **Sites:** Newark, CA HQ; Casa Grande, AZ plant.
- **News:**
  - Laid off 12% in February 2026.
  - Laid off a further 18% of its US workforce in June 2026 (about 1,500 people), including ending the second shift at Casa Grande.
  - — [Electrek](https://electrek.co/2026/06/22/lucid-lays-off-18-percent-second-cut-four-months/); [Bloomberg](https://www.bloomberg.com/news/articles/2026-02-20/lucid-cuts-hundreds-of-workers-in-latest-blow-to-ev-industry); [The Driven](https://thedriven.io/2026/02/25/lucid-motors-to-lay-off-12-per-cent-of-its-workforce/) [search summary]
- The Greenhouse board redirects to lucidmotors.com, which was not readable, so no current postings were verified.

#### 23. Natron Energy — EXCLUDE (defunct)
- Ceased operations in early September 2025. It closed its Santa Clara, CA and Holland, MI facilities and cancelled a planned $1.4B North Carolina plant. — [ESS News](https://www.ess-news.com/2025/09/03/us-sodium-ion-specialist-natron-energy-ceases-operations); [Manufacturing Dive](https://www.manufacturingdive.com/news/sodium-ion-battery-natron-energy-shutters-halts-nc-factory-plans/759479) [search summary]

#### 24. Tesla — Continuity: LOW (see note 05)
- Five-day on-site culture; already covered in note 05. No new data gathered.

### D. Medical devices

#### 25. Intuitive (Intuitive Surgical) — Continuity: MEDIUM
- **Sites:** Sunnyvale HQ. Postings also show Peachtree Corners, GA and Blacksburg, VA.
  - Staff Plant Supplier Engineer — Peachtree Corners — card, about 2026-12-16 — [link](https://builtin.com/job/staff-plant-supplier-engineer/13625391)
  - Manufacturing Engineer — Blacksburg — card, about 2026-12-18 — [link](https://builtin.com/job/manufacturing-engineer/13748750)
- **What it does:** surgical robotics (da Vinci, Ion).
- **Why it fits:** NPI sourcing PM, supplier manufacturing engineering and mechanical design. Several Sunnyvale roles are tagged **Hybrid** on Built In (day count not stated).
- **Workplace policy:** "Hybrid" tags on the NPI Sourcing PM, Supplier Manufacturing Engineer and Sr. ME. Staff Supplier Engineer and NPI Manufacturing Engineer are tagged In-Office. No company-wide day count was found.
- **Degree filters:**
  - Sr PM NPI Sourcing: "BS degree or equivalent and 15+ years" (flexible but very senior)
  - Supplier Manufacturing Engineer: "BS degree in Engineering … or equivalent experience" (flexible)
  - Sr. ME: "B.S. Mechanical or Biomedical Engineering (or equivalent)"
  - Staff Supplier Engineer: "BS degree in Engineering" (hard)
- **Postings** (Built In shows no pay):
  - Sr. Program Manager, NPI Sourcing — Sunnyvale, Hybrid — posted 2026-12-04 — about 25% travel — [link](https://builtin.com/job/sr-program-manager-npi-sourcing/12848671)
  - Supplier Manufacturing Engineer — Sunnyvale, Hybrid — posted 2026-12-15 — [link](https://builtin.com/job/supplier-manufacturing-engineer/13484118)
  - Sr. Mechanical Design Engineer — Sunnyvale, Hybrid — posted 2026-12-19 — up to 10% travel — [link](https://builtin.com/job/sr-mechanical-design-engineer/13793332)
  - Staff Supplier Engineer — Sunnyvale, In-Office — posted 2026-12-18 — [link](https://builtin.com/job/staff-supplier-engineer/13748732)
  - Senior Program Manager, NPI Systems — Sunnyvale, Hybrid — posted 2026-10-05 — [link](https://builtin.com/job/senior-program-manager-npi-systems/11507167)
  - Program Manager, NPI Sourcing — Sunnyvale, Hybrid — reposted about Aug 2026 — [link](https://builtin.com/job/program-manager-npi-sourcing/9927584)
- **Careers:** [Built In](https://builtin.com/company/intuitive/jobs)

#### 26. Penumbra — Continuity: LOW
- **Sites:** Alameda HQ; Roseville, CA (Sr Manufacturing Engineer, card). California only.
- **Workplace policy:** the Procurement Portfolio Lead is tagged Hybrid, but its text says "Willingness and ability to work on site." ME III is tagged In-Office.
- **Degree filters:**
  - Procurement: "Bachelor's degree or equivalent with 5+ years of sourcing or commodity management experience in the medical device, pharmaceutical, or biotechnology" (industry filter)
  - ME III: "Bachelor's degree in Engineering … or equivalent combination of education and experience"
- **Postings:**
  - Procurement Portfolio Lead — Alameda — $118,000–$162,000 — posted 2026-12-09 — [link](https://builtin.com/job/procurement-portfolio-lead/13059874)
  - Mechanical Design Engineer III — Alameda — $110,000–$150,000 — posted 2026-12-16 — [link](https://builtin.com/job/mechanical-design-engineer-iii/13617765)
  - Procurement Portfolio Manager — card — [link](https://builtin.com/job/procurement-portfolio-manager/13016711)
  - Procurement Senior Buyer — card — [link](https://builtin.com/job/procurement-senior-buyer/12931223)

#### 27. Shockwave Medical (Johnson & Johnson MedTech) — Continuity: MEDIUM-LOW
- **Sites:** Santa Clara. J&J has many US sites; internal mobility is plausible but was not verified.
- **Degree filters:** Staff NPI Engineer requires a "Bachelor's degree in Mechanical or Biomedical Engineering with 8+ year" (hard).
- **Postings:**
  - Staff NPI Engineer — Santa Clara — $129,000–$208,150 — posted 2026-12-17 — [link](https://builtin.com/job/staff-npi-engineer-shockwave-medical/12851979)
  - NPI Engineer II — $87k–$140k (card, about 2026-12-04) — [link](https://builtin.com/job/npi-engineer-ii-shockwave-medical/12852334)

#### 28. Outset Medical — Continuity: LOW
- **Sites:** San Jose HQ. Manufacturing in Tijuana, Mexico. Remote US roles exist only in sales and clinical.
- **Board:** Greenhouse board read directly, 28 jobs. — [Greenhouse board](https://job-boards.greenhouse.io/outsetmedical)
- **Posting:** Manager, Quality Engineering — San Jose — $167,000–$227,000 — posted 2026-12-03
  - Degree: "Bachelor's degree in Engineering, Quality Assurance, or related field. Previous experience in this role can be considered"
  - — [Built In](https://builtin.com/job/manager-quality-engineering/12762581); [Greenhouse 8959537002](https://job-boards.greenhouse.io/outsetmedical/jobs/8959537002)
- Other engineering roles are mostly in Tijuana (e.g., "Design Control Program Manager (Temporary 9 months)", which is excluded as temporary).

#### 29. Medtronic — Continuity: LOW-MEDIUM (fails the ≤3-day rule)
- 4-day RTO (see Findings).
- **Postings seen (not South Bay):**
  - Sr. Mechanical Design Engineer – Onsite — Boxborough, MA — $106k–$160k — [link](https://builtin.com/job/sr-mechanical-design-engineer-onsite/11704016)
  - Senior Electronic Component Development Engineer (Supplier Quality) — Tempe, AZ — $99k–$149k — [link](https://builtin.com/job/senior-electronic-component-development-engineer-supplier-quality/11978772)
- No Bay Area role found in this pass.

#### 30. Boston Scientific — Continuity: unknown for the South Bay
- **Postings found are outside California:**
  - SQE II — Quincy, MA — $75k–$143k — [link](https://builtin.com/job/supplier-quality-engineer-ii/13630433)
  - Sr. SQE – Electronics — Arden Hills, MN — $85k–$162k — [link](https://builtin.com/job/sr-supplier-quality-engineer-electronics/11768074)
- **Workplace policy:** one undated Glassdoor review mentions three mandatory office days (unverified). — [Glassdoor](https://www.glassdoor.com/Reviews/Employee-Review-Boston-Scientific-E2187-RVW87844735.htm) [search summary]

#### 31. Stryker — Continuity: unknown for the South Bay
- **Postings found are in Portage, MI:**
  - Design Engineer, R&D – Mechanical — $70k–$111k — [link](https://builtin.com/job/design-engineer-r-d-mechanical/13795425)
  - Senior Design Engineer, Mechanical — $78k–$130k — [link](https://builtin.com/job/senior-design-engineer-mechanical/11656516)
- No San Jose posting found.

### E. Remote-US supplier roles found incidentally (post-move relevance; outside the South Bay)
These come from Built In search cards only. I did not open the detail pages.
- **GE Aerospace** — Advanced Lead Supplier Quality Engineer – Forgings & Materials — **Remote, USA** — $100k–$133k — card, about 2026-12-09 — [link](https://builtin.com/job/lead-supplier-quality-engineer-forgings-materials/13045784)
- **Honeywell Aerospace** — Senior Supplier Development Engineer — "In-Office or Remote" (Clearwater FL, Phoenix AZ) — card, about 1 month old — [link](https://builtin.com/job/senior-supplier-development-engineer/12360231)
- **GE HealthCare** — Sourcing Manager, Surgery — "In-Office or Remote", Salt Lake City — card, about 2026-12-17 — [link](https://builtin.com/job/sourcing-manager-surgery/13711607)

---

## Joby Aviation update

### Takeaway
Joby is active and hiring heavily for Marina, Santa Cruz, San Carlos, a new Concord (CA) flight-test / advanced-development site, Dayton (OH) and Dubai. About 75 postings appear on Built In, dated Nov–Dec 2026. They are all tagged in-office except a few remote test and pilot roles. Engineering and manufacturing roles state on-site work.

The strongest candidate-specific match is still the **Senior CMF Designer** (iCIMS 5107). A search summary of that posting says it accepts "8+ years of professional CMF or design experience in Automotive, Aerospace, **or Furniture** design."

Transfer paths exist mainly to Dayton, OH (production roles so far) and among the California sites.

### Cited Findings
- **Company status**
  - On 2026-12-14 Joby announced first flights between Dubai International Airport and the Dubai Marina vertiports. This is preparation for commercial passenger service, not yet customer service. — [Joby news](https://www.jobyaviation.com/news/joby-brings-dubais-air-taxi-network-to-life-with-first-flights-between-dubai-international-airport-and-marina-vertiports); [Joby IR](https://ir.jobyaviation.com/news-events/press-releases/detail/198/joby-brings-dubais-air-taxi-network-to-life-with-first-flights-between-dubai-international-airport-and-marina-vertiports) [search summary]
  - Carried over from note 05:
    - Q3 2026 results were reported on 2026-11-04.
    - FAA type-certification stage 4 was 83% complete on Joby's side and 78% on the FAA's as of 2026-10-30.
    - Dayton propeller-blade production started in October 2025, and a second Ohio facility is being acquired.
    - — [Joby Q3 2026 release](https://www.jobyaviation.com/news/joby-reports-third-quarter-2026-financial-results); [Joby second Ohio facility](https://www.jobyaviation.com/news/joby-to-expand-manufacturing-footprint-with-acquisition-of-second-ohio-facility)
  - The Marina site expansion (July 2025) was planned to double aircraft production capacity and add "hundreds of full-time jobs". — [Joby](https://www.jobyaviation.com/news/joby-expands-manufacturing-capacity-in-california-and-ohio-adds-new-aircraft-to-its-fleet) [search summary]
  - No 2026 Joby layoff was found. A "flying taxi startup lays off most of its California staff" story refers to Hyundai's Supernal, not Joby. — [KTLA](https://ktla.com/news/orange-county/southern-california-flying-taxi-startup-lays-off-most-of-its-staff/amp/) [search summary]
- **Office policy**
  - No published RTO or hybrid policy was found. Postings for engineering, manufacturing and test roles state on-site work:
    - Additive Manufacturing Lead: "Ability to work onsite in Marina, CA full-time" — [Built In](https://builtin.com/job/additive-manufacturing-lead/12955671)
    - A test role: "onsite at our Marina, CA and, Santa Cruz, CA locations" — [iCIMS 4920](https://careers-jobyaviation.icims.com/jobs/4920/systems-test-technician/job) [search summary]
  - One search summary mentioned a recruiting-function posting requiring on-site work in Santa Cruz or Marina "a minimum of 3 days per week". A follow-up search could not find the posting, so this is **unverified**.
- **Board:** careers-jobyaviation.icims.com, which was not readable from this session. Built In mirrors the listings. — [Built In Joby jobs](https://builtin.com/company/joby-aviation/jobs)
- **Role-relevant postings** (Built In unless noted; all tagged In-Office)
  - **Senior CMF Designer** — iCIMS 2026-5107 — location not shown — "8+ years of professional CMF or design experience in Automotive, Aerospace, or Furniture design"; covers trend forecasting through manufacturing and certification — [iCIMS 5107](https://careers-jobyaviation.icims.com/jobs/5107/senior-cmf-designer/job) [search summary; live status and date unverified]
  - **Senior Industrial Designer** — Santa Cruz — iCIMS 2026-5054 — cabin/cockpit including seating, lighting and stowage — [iCIMS 5054](https://careers-jobyaviation.icims.com/jobs/5054/senior-industrial-designer/job) [search summary]
  - **NPI Program Manager, Aircraft** — Marina — $149,500–$185,000 — on Monster and Teal; a Monster copy was shown as "posted 5 days ago" (crawl date unknown) — [Monster](https://www.monster.com/job-openings/npi-program-manager-aircraft-marina-ca--ec5e517b-d87b-4b34-8b08-955847f36c5c) [search summary]
    - A copy on the eniac.vc board is labeled "XWING", so its attribution is unclear. Not found on Built In or iCIMS search, so **current open status is unverified**.
  - **Aircraft Technical Project Manager** — Marina — $149,900–$206,100 — posted 2026-11-27
    - "Bachelor of Science (Aerospace, Mechanical, Electrical Engineering or other technical field) degree **or equivalent experience and training**"
    - "At least 30% travel required"
    - — [link](https://builtin.com/job/aircraft-technical-project-manager/12581499)
  - **Global Supply Management, Lead, Direct Materials** — San Carlos — $140,500–$231,200 — posted 2026-12-04
    - Degree "preferred"; "Equivalent practical experience in supply chain, manufacturing, military service, or consulting will also be considered"
    - 12+ years managing global supplier relationships
    - — [link](https://builtin.com/job/global-supply-management-lead-direct-materials/12877590)
  - **Supplier Industrialization Engineer** — San Carlos — $91,200–$171,300 — posted 2026-11-07 — BS in Industrial/Mechanical/Aerospace/Materials/Manufacturing Engineering required; 5+ years; supplier travel — [link](https://builtin.com/job/supplier-industrialization-engineer/12131028)
  - **Supplier Quality Engineer** — San Carlos — $82,700–$146,800 — posted 2026-12-15 — "Bachelor's degree in engineering, technology, or a related field"; 3+ years SQ/QE — [link](https://builtin.com/job/supplier-quality-engineer/13368027)
  - **Flight Test Operations Program Manager** — Marina — $121,500–$206,100 — posted 2026-11-05 — engineering bachelor's "(or equivalent practical experience)"; 7+ years — [link](https://builtin.com/job/flight-test-operations-program-manager/12087173)
  - **Maintenance Quality Program Manager** — Marina — $120k–$180k (card, about 2026-12-04) — [link](https://builtin.com/job/maintenance-quality-program-manager/12877634)
  - **Composite Rapid Development Technician** — Santa Cruz — $30–$46/hr — posted 2026-12-15
    - "High School Diploma or equivalent"; 5 years composite prototyping
    - Desired: GD&T/CAD
    - — [link](https://builtin.com/job/composite-rapid-development-technician/13597068)
  - **CNC Prototype Machinist – Experienced** — Santa Cruz — $39–$58/hr — posted 2026-11-20 — desired: 5-axis, Fusion360 — [link](https://builtin.com/job/cnc-prototype-machinist-experienced/12382007)
  - **Additive Manufacturing Lead** — Marina — $115,700–$166,000 — posted 2026-12-08 — bachelor's in engineering/materials required — [link](https://builtin.com/job/additive-manufacturing-lead/12955671)
  - **Senior Design Engineer – Electromechanical Test Systems** — San Carlos — $141,600–$194,700 — posted 2026-11-12 — BS ME/Mechatronics/EE required — [link](https://builtin.com/job/senior-design-engineer-electromechanical-test-systems/12194807)
- **Transfer paths**
  - **Dayton, OH:** current postings are production and technician roles, for example:
    - Composite Materials & Process Engineering Technician, $35–$42/hr, posted 2026-12-15 — [link](https://builtin.com/job/composite-materials-process-engineering-technician/13597048)
    - Production Lead, $81k–$107k — [link](https://builtin.com/job/production-lead/12612325)
  - **Concord, CA:** flight test / advanced development (test pilots, field service). — [link](https://builtin.com/job/senior-field-service-engineer-advanced-development/13263842)
  - **Remote:** a few roles (R&D Technician, Remote CA; Systems Integration & Test Engineer, Remote CA; Flight Research Senior Remote Pilot, AZ). — [link](https://builtin.com/job/r-d-technician/13596968); [link](https://builtin.com/job/systems-integration-and-test-engineer-avionics-and-electronics/12421309)

### Inferences
- For the Monterey years, Joby is the best-located employer: Marina is about 15 min away and Santa Cruz about 45–60 min (carried over from note 05).
- **Strongest matches for this candidate:**
  - **Senior CMF Designer**, which explicitly accepts furniture design.
  - **Aircraft Technical Project Manager** and **GSM Lead**, which accept equivalent experience instead of an engineering degree.
- **Weaker matches:** SIE and SQE roles require engineering/technology degrees, and the Senior Industrial Designer asks for a transportation portfolio.
- **Commute load:** Joby appears to expect on-site presence most days for engineering, manufacturing and program roles. This exceeds the candidate's 2–3 day commute limit only for San Carlos (about 1.5–2 h). Marina and Santa Cruz are close enough for daily on-site work.
- **Continuity: MEDIUM.**
  - After 2029, staying with Joby means moving to Dayton, OH (if design/PM roles appear there), Concord, CA, or a future commercial-operations city.
  - No remote design or PM roles were seen.

### Gaps
- Live status and posting dates of the Senior CMF Designer, Senior Industrial Designer and NPI Program Manager, Aircraft could not be confirmed (iCIMS, Teal and 8VC unreachable).
- Whether the CMF role sits in Santa Cruz or San Carlos is unknown.
- No official Joby hybrid or office-day policy was found.

---

## Notable current postings

### Takeaway
These are the best-fit current postings, ranked by fit × commute × continuity. Dates are from Built In's datePosted field; "card" means only the search-card data was read.

### Cited Findings
1. **Joby — Senior CMF Designer** (furniture experience accepted) — iCIMS 5107 — [link](https://careers-jobyaviation.icims.com/jobs/5107/senior-cmf-designer/job) [search summary; status unverified]
2. **HPE — Hardware NPI Program Manager** — San Jose — hybrid about 2 days/week — $109.5k–$220.5k — 2026-12-10 — [link](https://builtin.com/job/hardware-npi-program-manager/13081193)
3. **Joby — Aircraft Technical Project Manager** — Marina — on-site — $149.9k–$206.1k — 2026-11-27 — [link](https://builtin.com/job/aircraft-technical-project-manager/12581499)
4. **Cisco — Sourcing Commodity Manager – Optics** — San Jose / Taipei — hybrid twice a week — 2026-12-11; closes 2026-12-21 — [link](https://builtin.com/job/sourcing-commodity-manager-optics-cw-pump-lasers/13184019)
5. **HPE — Global Commodity Manager – Voltage Regulators** — Sunnyvale — hybrid about 2 days/week — $109.5k–$220.5k — 2026-12-04 — [link](https://builtin.com/job/global-commodity-manager-voltage-regulators/12823081)
6. **Lam Research — Strategic Commodity Manager 5** — Livermore — Flex model — $137.6k–$265.2k — 2026-12-11 — [link](https://builtin.com/job/strategic-commodity-manager-5/13183110)
7. **Lam Research — Technical Program Manager 3** — Fremont — Flex model — $100.8k–$200.2k — 2026-12-17 — [link](https://builtin.com/job/technical-program-manager-3/13703264)
8. **Agilent — Procurement Buyer – Genomics Materials** — Santa Clara hybrid or remote US — $82.5k–$154.7k — 2026-12-18 — [link](https://builtin.com/job/procurement-buyer-genomics-materials/13745666)
9. **Cisco — Silicon NPI Supply Chain Program Manager** — San Jose — $170k–$277.9k — 2026-12-02 — [link](https://builtin.com/job/silicon-npi-supply-chain-program-manager-scpm/12751330)
10. **Applied Materials — CoE NPI Supply Chain Program Manager** — Santa Clara — $133.5k–$183.5k — 2026-11-05 — [link](https://builtin.com/job/coe-npi-supply-chain-program-manager/12100598)
11. **Intuitive — Supplier Manufacturing Engineer** — Sunnyvale — Hybrid tag — 2026-12-15 — [link](https://builtin.com/job/supplier-manufacturing-engineer/13484118)
12. **Joby — Global Supply Management Lead, Direct Materials** — San Carlos — $140.5k–$231.2k — 2026-12-04 — [link](https://builtin.com/job/global-supply-management-lead-direct-materials/12877590)
13. **Agilent — Supplier Quality Category/Pillar Lead** — near any of 13+ US Agilent sites — 2026-12-20 — [link](https://builtin.com/job/supplier-quality-category-pillar-lead-specialized-technology/12250765)
14. **NVIDIA — Senior Supplier Quality Engineer** — Remote, TX — $142.5k–$279.5k — 2026-12-17 (post-move reference) — [link](https://builtin.com/job/senior-supplier-quality-engineer/13707850)
15. **Onto Innovation — Senior Manufacturing NPI Program Manager** — Milpitas — $92k–$138k — 2026-12-12 (engineering-degree filter) — [link](https://builtin.com/job/senior-manufacturing-npi-program-manager/13213970)
16. **Penumbra — Procurement Portfolio Lead** — Alameda — $118k–$162k — 2026-12-09 (med-device sourcing experience required) — [link](https://builtin.com/job/procurement-portfolio-lead/13059874)
17. **Joby — Composite Rapid Development Technician** — Santa Cruz — $30–$46/hr — 2026-12-15 (prototyping; below the candidate's level) — [link](https://builtin.com/job/composite-rapid-development-technician/13597068)

### Inferences
- **Pay benchmarks:**
  - South Bay NPI/commodity PM: roughly $110k–$280k (HPE, Cisco, Lam, Applied, NVIDIA)
  - Joby PM/supply roles: $120k–$231k
  - Medtech procurement: $118k–$162k
- **Language fit:** Mandarin/Asia-supplier experience is directly relevant to the Cisco optics (Taipei co-site), Lumentum (Shenzhen) and Sila (Japanese/Mandarin preferred) roles.

### Gaps
- Pay was not shown on Built In for the Intuitive postings, nor for the Cisco optics commodity role (its text mentions "$150,400" without a range).

---

## Caveats

### Takeaway
Treat Built In workplace tags, third-party RTO trackers and search-summary facts as provisional. Confirm the office-day count and degree flexibility with each recruiter.

### Cited Findings
- **Built In tags vs. employer text:** Built In tagged HPE and Cisco roles "In-Office" while the employer text says hybrid 2 days. — [HPE](https://builtin.com/job/hardware-npi-program-manager/13081193); [Cisco](https://builtin.com/job/sourcing-commodity-manager-optics-cw-pump-lasers/13184019)
- **Penumbra:** the Procurement Lead is tagged "Hybrid" but the text says "Willingness and ability to work on site". — [Penumbra](https://builtin.com/job/procurement-portfolio-lead/13059874)
- **Third-party trackers:** Flex Index pages are AI-generated and employee-editable, and conflict with Buildremote for KLA, Applied and Western Digital. — [Flex Index KLA](https://www.flexindex.com/company/kla); [Buildremote KLA](https://buildremote.co/rto-tracker/kla/)
- **Validity window:** Built In "validThrough" dates are a 30-day rolling window, not employer deadlines. Some postings may already be closed (e.g., Cisco optics closes 2026-12-21; NVIDIA remote SQE accepts applications "at least until December 20, 2026").

### Inferences
- **Fit risks for the candidate:**
  - **Degree filters.** Many semiconductor/medtech engineering postings require an engineering BS: Onto, Applied Supplier Engineer, Cisco Sr TPM, Intuitive Staff Supplier Engineer, Shockwave, KLA, HP, Lumentum, Sila, Joby SIE/SQE. PM and sourcing roles at HPE, Cisco SCPM, Lam commodity, Agilent, Entegris and Joby (Aircraft TPM, GSM Lead) are more flexible.
  - **Commute.** South Bay hybrid at 2 days a week (HPE, Cisco, Lam Virtual Flex) is about 3–3.5 h round trip per office day from Monterey.
- **Industry risk:** EV and battery employers carry high layoff risk (Lucid 2026 cuts; Natron closure). Semiconductor equipment had 2025 cuts (Applied) linked to China export controls.

### Gaps
- **Not readable from this session:** Workday sites (Applied, Lam, KLA, NVIDIA, Intel, HP, HPE, Cisco, Intuitive, Medtronic, Boston Scientific, Stryker, Abbott, Western Digital, Sandisk, Seagate, AMD, Supermicro, Enphase), Joby iCIMS, Teal, the 8VC job board, lucidmotors.com and weareroku.com. jobs.8vc.com and www.tealhq.com would have to be allowed in the session's network settings to read them.
- **No usable data found:** AMD, Supermicro, Sandisk, Seagate, GoPro, Enphase, Ouster (including former Velodyne), Netgear, Ubiquiti, eero/Ring, Ichor, MKS Instruments, Abbott, Juniper (now part of HPE; no separate check). These remain unverified for both current roles and office policy.
- **US site lists** are drawn only from posting locations seen here. They are not complete company site lists.
