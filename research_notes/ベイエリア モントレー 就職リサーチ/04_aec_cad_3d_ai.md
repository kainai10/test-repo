# AEC tech, construction tech / prefab / ADU, CAD & 3D design software, generative-AI 3D, and AI expert-data platforms (as of 2026-12-21)

Scope: Bay Area-based (reachability from Monterey noted) or remote-friendly US organizations that fit a design engineer / design program manager with industrial and furniture design, architectural product development, digital fabrication, Rhino/Grasshopper, Fusion, and Japanese/English/Mandarin. Plus 2025–2026 industry trends.

**How to read the labels**
- Every sourced fact has an inline link. Links come from web-search result summaries. Full pages could NOT be opened this session (see Caveats).
- **(BK)** = background knowledge from before 2026, NOT verified this session. Treat it as a lead to check, not a fact.
- Careers URLs are company domains I'm confident exist. None was opened this session, so the exact careers path may differ.
- Monterey drive times (from the assignment): San Jose ~75–90 min; SF ~2–2.5 h. The Peninsula (Redwood City / Palo Alto) is roughly in between (BK).

---

## Trends

### T1. AI in CAD: incumbents go "agentic" while startups raise money for text/sketch/scan-to-CAD

#### Takeaway
In 2025–2026 the big CAD vendors (Autodesk, PTC) added generative "neural CAD" models, AI assistants and MCP connectors. A second wave of AI-CAD startups (Zoo, Backflip, Adam, Leo AI, Vizcom, Mach9) shipped products, and manufacturing-AI company CADDi reached unicorn status. These companies need mechanical/industrial-design domain experts to define, test and evaluate AI output, which fits this candidate.

#### Cited Findings
- Autodesk announced "neural CAD," generative AI foundation models trained to reason directly about CAD objects, at AU 2025. The Fusion version turns language, sketches or images into "first-class" CAD geometry. The Forma version ("neural CAD for buildings") moves early concepts to detailed building layouts. Neither has a confirmed GA date. — [DEVELOP3D](https://develop3d.com/cad/autodesk-unleashes-neural-cad-3d-generative-ai-foundation-models/); [AEC Magazine](https://aecmag.com/ai/autodesk-unleashes-neural-cad/)
- At AU 2026 (Sept/Oct 2026), Autodesk previewed agentic AI across three "industry clouds": Forma (AEC), Fusion (design & manufacturing) and Flow (media & entertainment). It also previewed a next-generation Autodesk Assistant. The current Assistant is GA across Fusion, Forma and Flow. Fusion MCP work lets outside AI systems such as Claude act inside Fusion. — [Autodesk newsroom](https://adsknews.autodesk.com/en/pressrelease/autodesk-advances-agentic-ai-in-its-three-industry-clouds/); [Architosh](https://architosh.com/2026/10/au2026-autodesk-shifts-ai-from-chatbots-to-agentic-ecosystems/); [DailyCADCAM](https://dailycadcam.com/autodesk-previews-next-gen-ai-assistant-in-its-fusion-forma-flow-industry-clouds-at-au2026/)
- Autodesk announced ~1,000 job cuts (~7% of staff) on Jan 22, 2026, its second round in under a year (~1,350 in 2025). Most cuts were in sales, not R&D. The stated aim is to redirect investment to AI and cloud. — [CG Channel](https://www.cgchannel.com/2026/01/autodesk-lays-off-a-further-1000-staff/); [Computing](https://www.computing.co.uk/news/2026/amazon-to-lay-off-thousands-more-while-autodesk-confirms-1-000-jobs-to-go)
- An Autodesk California WARN notice (filed Jan 23, 2026) covers 104 employees, effective Apr 1, 2026. — [WARNTracker](https://www.warntracker.com/layoff/autodesk-2026-04-01)
- PTC (Onshape) launched an Onshape FeatureScript MCP Server on Aug 13, 2026, for natural-language custom CAD features. It launched the "Onshape Labs" early-access program on Jul 14, 2026. Other 2026 releases: cloud-native model-based definition (Feb), NVIDIA Isaac Sim workflow (Mar), Altium integration (May). — [PTC news: MCP server](https://www.ptc.com/en/news/2026/onshape-launches-featurescript-mcp-server); [PTC: Onshape Labs](https://www.ptc.com/en/news/2026/onshapelabs); [PTC: MBD](https://www.ptc.com/en/news/2026/ptc-launches-onshape-mbd-capabilites); [PTC: Isaac Sim](https://www.ptc.com/en/news/2026/ptc-announces-onshape-nvidia-isaac-sim-workflow); [PTC: Altium](https://www.ptc.com/en/news/2026/ptc-announces-onshape-direct-altium-integration)
- PTC sold Kepware and ThingWorx (IoT) to TPG, closing Mar 16, 2026, for $523M cash at close. PTC is refocusing on CAD/PLM. — [Stock Titan](https://www.stocktitan.net/news/PTC/ptc-completes-divestiture-of-kepware-and-thingworx-mllea3nno3ng.html); [diginomica](https://diginomica.com/why-ptc-ditching-its-iot-businesses-ceo-neil-barua-explains-importance-focus)
- Mach9 raised a $34M Series A (First Round Capital, Bessemer) on Oct 21, 2026, after pivoting from surveying hardware to AI CAD for civil engineering and surveying. ~100 beta customers have used it on 2,500+ projects. — [TechCrunch](https://techcrunch.com/2026/10/21/mach9-raises-34m-after-pivoting-to-ai-cad-software/)
- CADDi (manufacturing AI that turns CAD drawings and factory data into searchable knowledge) raised a $114M Series D at a $1.2B valuation (reported Sept 16, 2026). — [Ventureburn](https://ventureburn.com/caddi-raises-114-million-to-build-ai-factory-platform/); [CADDi announcements](https://caddi.com/en-us/news/announcements/)
- Zoo (formerly KittyCAD): Text-to-CAD became the "Zookeeper" agent in Jan/Feb 2026 (sources disagree on the month). Since March 2026 it also accepts images, sketch photos and PDF/DXF drawings, and it outputs parametric B-rep. KCL 3 shipped Oct 2026. The last confirmed funding is a $5M seed in 2023 (~$10M total). — [Digital Engineering 24/7](https://www.digitalengineering247.com/article/zoo-introduces-zookeeper-agent-for-cad-design/products); [CIMdata](https://www.cimdata.com/zh/industry-summary-articles/item/29363-zoo-introduces-zookeeper-a-conversational-agent-for-cad-design); [llms.blog roundup](https://www.llms.blog/posts/best-ai-cad-tools); [CB Insights](https://www.cbinsights.com/company/kittycad)
- Backflip ($30M Series A, Dec 2024, NEA + a16z) is reported GA on Aug 3, 2026. It ships a Fusion add-in and a web app that turn 3D scans or meshes into a parametric feature tree. — [llms.blog roundup](https://www.llms.blog/posts/best-ai-cad-tools); [StartupIntros](https://startupintros.com/orgs/backflip-ai)
- Vizcom (AI sketch-to-render for industrial designers): $27M Series B led by Radical Ventures (closed ~Oct 29, 2025), ~$52M total (figures vary by source). Leo AI (mechanical-engineering AI): $5M seed led by Flint Capital, $9.7M total. Adam (formerly AdamCAD, YC W25): $4.1M seed to become a CAD copilot. No 2026 rounds found for these three. — [Vizcom blog](https://vizcom.com/blog/announcing-our-series-b); [Dealroom news](https://app.dealroom.co/news/feed/vizcom-secures-27m-for-ai-design-platform); [Apollo Technical](https://www.apollotechnical.com/ai-cad-tools/)
- A Dealroom report headline says design-tool startups raised a record $1.3B in 2026. Per the search summary, Meshy (US) and Tripo (China) took ~$1.2B, ~91% of that total. I could not open the page to confirm the definition. — [Dealroom](https://dealroom.co/resources/design-tools-ai-funding/)

#### Inferences
- Roles are moving from "CAD operator" to "domain expert who specifies, tests, curates and evaluates AI CAD output." That suits a senior designer with production experience who is not a software engineer.
- Autodesk is cutting sales jobs and funding AI. Expect AI-related design, research and content roles there, but a tighter overall headcount.
- CADDi is Tokyo-founded (BK) and its business is drawings plus supplier/factory data. Japanese plus factory and vendor coordination experience is a rare match there.

#### Gaps
- Could not confirm whether Autodesk neural CAD is GA as of Dec 2026.
- No 2026 funding found for Vizcom, Adam, Leo AI, Zoo, Arcol, TestFit or Snaptrude. That may mean no rounds, or only that none were indexed.

### T2. Generative 3D and spatial AI: huge 2026 rounds, consolidation, and a move from "objects" to "worlds"

#### Takeaway
Image/text-to-3D has become a funded category. Meshy and Tripo raised large 2026 rounds, World Labs raised $1B, Google bought Common Sense Machines, and Luma left 3D for video. Object-level generation is commoditizing. Faithful, manufacturer-accurate, commerce-ready 3D (the candidate's idea) is still a separate, less-solved niche.

#### Cited Findings
- Meshy raised nearly $400M (Series B) at a $1.5B valuation on Jul 21, 2026, described as the largest AI-3D round so far. Reported figures: ARR growing ~12x YoY, 12M+ registered users, 100M+ models created. HQ is reported as Sunnyvale, CA in one source and Beijing in another. — [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/meshy-raises-nearly-400-million-150000338.html); [Tech Funding News](https://techfundingnews.com/from-mit-research-to-1-5b-unicorn-ethan-hus-meshy-raises-400m-for-ai-powered-3d-creation/); [Naavik](https://naavik.substack.com/p/inside-meshys-400m-raise-for-3d-assets)
- Tripo AI (China) reportedly raised ~$200M in Series A/A+ (Jun 1, 2026) and $150M in Series A3 (Jul 2, 2026), plus $50M announced Mar 31, 2026. These come from a single aggregator and are unconfirmed. — [Startup Fortune](https://startupfortune.com/meshy-just-closed-the-biggest-ai-3d-funding-round-ever-and-half-of-big-tech-is-already-a-customer/); [Fundraise Insider](https://fundraiseinsider.com/blog/meshy-raises-400m-series-b-for-ai-3d-generation/)
- World Labs (Fei-Fei Li) announced a $1B round on Feb 18, 2026. Investors include Autodesk ($200M), AMD, Nvidia, Emerson Collective and Fidelity. Its product, Marble, generates 3D worlds from images, video or text. A World API launched in Jan 2026. A second $1B round in Nov 2026 appears only in a low-quality aggregator and is unconfirmed. — [The AI Track](https://theaitrack.com/world-labs-1b-autodesk-spatial-ai-3d/); [Tea4Tech](https://www.tea4tech.com/business/world-labs-raises-1b-series-c-for-spatial-ai-world-models)
- Luma AI raised a $900M Series C at a $4B valuation in Nov 2025. It sunset Genie (text-to-3D) and the Flythroughs app around Jan 1, 2026, and now focuses on video, images and a creative agent. The 3D Capture iOS app is still listed. — [radiancefields.com](https://radiancefields.com/platforms/luma-ai); [supavoxel](https://supavoxel.com/vs/luma-genie); [aijournalnow](https://aijournalnow.com/luma-ai-genie/)
- Alphabet/Google acquired Common Sense Machines (Cambridge, MA; 2D-image-to-3D-asset models). The deal closed Jan 24, 2026, terms undisclosed, and the team reportedly joined Google DeepMind. — [GuruFocus](https://www.gurufocus.com/news/8548308/google-acquires-common-sense-machines-to-enhance-ai-capabilities?mobile=true); [PitchBook](https://pitchbook.com/profiles/company/437186-35)
- AMI Labs (Yann LeCun's world-model company) announced a $1.03B seed in Mar 2026, part of a 2026 world-model funding wave. — [Wikipedia](https://en.wikipedia.org/wiki/Advanced_Machine_Intelligence_Labs); [capitalandcompute](https://capitalandcompute.net/blog/world-model-funding-wave-2026/)
- Polycam: last round was an $18M Series A (Feb 2024). Headcount was ~47–49 in Aug 2026 (third-party estimate). — [Tracxn](https://tracxn.com/d/companies/polycam/__dAnlbEUZ1WaNOvZedtx8UUnViMs06AAa4jHziGB8ASI/funding-and-investors); [PitchBook](https://pitchbook.com/profiles/company/471700-81)

#### Inferences
- General-purpose image-to-3D (Meshy, Tripo, DeepMind/CSM) will likely be the base layer. Value is moving toward domain-specific accuracy: true dimensions, real SKUs, correct PBR materials, and links to price and availability. That supports the candidate's startup thesis but means building on, or partnering with, these engines rather than competing on generation.
- Big players are consolidating (Google–CSM, Luma leaving 3D). Startup employers in pure text-to-3D are fewer but better funded (Meshy, Tripo, World Labs).

#### Gaps
- No 2026 status found for Kaedim, Spline, Odyssey or NVIDIA Omniverse hiring.
- Meshy's HQ is disputed (Sunnyvale vs Beijing). Verify before planning commutes.

### T3. 3D commerce and furniture visualization: AI "master assets from photos" now ships

#### Takeaway
Furniture 3D vendors now advertise AI-generated assets from reference images. Cylindo is the clearest example, and Threekit now calls itself "AI-native CPQ" (configure-price-quote). This is the area closest to the candidate's idea.

#### Cited Findings
- Cylindo offers three asset routes: Cylindo-made master assets for complex configurable products, AI master assets made from reference images, or the customer's own 3D files. "AI Master Assets" and "Quickshot" (images generated from Cylindo 3D data) are reported as 2026 launches. Pricing is on request, and model-creation fees may apply. — [Imersian](https://www.imersian.com/blog/best-3d-product-configurators-furniture); [furni360 comparison](https://furni360.com/en/best-3d-furniture-configurators)
- Threekit presents itself as AI-native CPQ software for manufacturers, which overlaps with the candidate's "price/shipping metadata and quoting" concept. — [Zolak](https://zolak.tech/blog/best-product-configurator); [Imersian](https://www.imersian.com/blog/best-3d-product-configurators-furniture)
- VNTANA is mainly a 3D asset pipeline (from CAD, design files or scans), not a photo-to-model service. — [decorviz](https://decorviz.ai/resources/best-tools-for-furniture-retailers/)
- 3D Cloud by Marxent (Miamisburg, OH; rebranded from Marxent in Feb 2022) offers configurators, a 3D Sectional Configurator, a 3D Room Planner with "Design from Photo," 360 spins, renders and WebAR. Customers include Lowe's, Ashley, Macy's, HNI and La-Z-Boy. — [Software Advice](https://www.softwareadvice.com/product-configurator/3d-cloud-profile); [Retail Tech Innovation Hub](https://retailtechinnovationhub.com/home/2022/2/22/marxent-rebrands-to-3d-cloud-rolls-out-new-products)
- Smaller vendors sell model-making plus configurators. Example: Furni360 from €149/month (up to 10 models) plus one-off model prep. Others: Mimeeq, Polymuse, Sayduck, Zolak. — [furni360](https://furni360.com/en/best-3d-furniture-configurators); [Polymuse](https://polymuse.tech/blog/furniture-configurator-platforms); [Sayduck](https://www.sayduck.com/post/top-10-virtual-photography-3d-rendering-tools-for-ecommerce-2026)
- No published benchmarks of PBR material accuracy for these tools were found. — [glamar roundup](https://www.glamar.io/blog/best-ar-try-on-solutions-for-furniture-brands-in-2026) (absence noted in search summary)

#### Inferences
- Competition is crowded for brand-facing configurators but thin for the candidate's angle: designer/architect-facing, any-brand, faithful assets inside archviz tools (Enscape, D5, Twinmotion, SketchUp), with live price and lead time. Possible partners and channels (BK, unverified): Chaos Cosmos asset library (Enscape/V-Ray), SketchUp 3D Warehouse manufacturer catalogs (Trimble), BIMobject, and FF&E spec platforms (Programa, Fohlio, Material Bank).
- (BK, 2023, unverified) Chaos (Enscape/V-Ray/Corona) acquired Cylindo in 2023. If true, Cylindo's AI master assets could feed archviz tools directly, making Chaos/Cylindo the closest incumbent to the candidate's idea and a top target employer.

#### Gaps
- Could not verify the Chaos–Cylindo relationship, Hover's 2026 status, Wayfair's 3D team, or IKEA Kreativ (Bay Area-origin Geomagical Labs, BK) status this session.

### T4. Construction tech funding and AEC software

#### Takeaway
Construction tech kept funding flowing in 2026 while overall proptech shrank, but the headline numbers are skewed by mega-deals. Design-to-construction software for homebuilders (Higharc) and BIM challengers (Motif, Arcol, Snaptrude) are where design-side jobs are.

#### Cited Findings
- Cemex Ventures counts ~$7.5B into construction tech in Q3 2026 across 92 deals. Autodesk's $3.6B acquisition of MaintainX is nearly half of that. — [Cemex Ventures](https://www.cemexventures.com/construction-tech-investment-q3-2026/)
- CRETI: construction tech was the largest proptech category in 2026 (~$1.8B in the cited period). CRETI forecasts total 2026 proptech funding of $10–12B, down from $16.7B in 2025. — [Briefs](https://www.briefs.co/news/proptech-venture-funding-slid-in-2026-but-construction-tech/); [Briefs](https://www.briefs.co/news/construction-tech-led-proptech-funding-in-2026-pulling-in-ro/)
- Construction robotics investment was $1.36B through Q3 2025, more than double the $612M for all of 2024 (Zacua Ventures report). — [buildwcg](https://www.buildwcg.com/blog-posts/construction-robotics-2026-adoption-production-zacua-report)
- Example 2026 rounds: TerraFirma $290M Series B; SoftBank $225M into Autonomous Solutions. — [Bricks & Bytes](https://bricks-bytes.com/funding-ma/latest-construction-technology-funding-rounds-7th-dec-2026/)
- Higharc (AI/parametric design-to-build platform for homebuilders) raised a $95M Series C led by Insight Partners on Jun 30, 2026, bringing its total to $170M+. — [PR Newswire](https://www.prnewswire.com/news-releases/higharc-raises-95m-series-c-to-scale-ai-for-homebuilding-302814598.html)
- Motif (ex-Autodesk execs, next-gen architecture design/BIM) raised $46M seed + Series A (CapitalG, Redpoint) in Jan 2025. — [TechCrunch](https://techcrunch.com/2025/01/30/ex-autodesk-execs-snag-46m-to-build-the-next-gen-of-architecture-design/)
- Arcol (browser-based "BIM 2.0") is expanding from architects to general contractors (AEC Magazine coverage). Snaptrude's CEO has raised ~$21M. — [AEC Magazine: Arcol unleashed](https://aecmag.com/bim/arcol-unleashed-bim-2-0/); [AEC Magazine: Arcol for GCs](https://aecmag.com/bim/arcols-play-for-general-contractors/)
- Hypar (parametric/generative building design) raised $5.5M in Jun 2023. TestFit does constraint-based site feasibility. cove.tool does energy, daylight, carbon and cost analysis. Augmenta automates code-compliant building systems design (including electrical). No 2026 news found for any of these. — [aecplustech](https://www.aecplustech.com/blog/top-generative-design-tools-aec-how-far-have-they-come); [dancumberlandlabs](https://dancumberlandlabs.com/blog/revit-construction/); [stack-match](https://stack-match.io/compare/hypar-vs-testfit)
- Commentary: AEC software incumbents face an "AI-driven turning point." — [ENGtechnica](https://engtechnica.com/aec-software-giants-face-an-ai-driven-turning-point/)

#### Inferences
- Higharc's $95M is the strongest 2026 hiring signal among AEC design-software startups and fits "architectural product development." The BIM challengers (Motif, Arcol, Snaptrude) are more likely to hire architects or designers as product designers, solutions engineers or customer success.

#### Gaps
- No 2026 funding or hiring confirmed for Arcol, TestFit, Hypar, Snaptrude, Augmenta or cove.tool.

### T5. Prefab / modular / ADU in California: failures, survivors, wildfire rebuild, and ADU policy

#### Takeaway
California ADU permits reached a record in 2025, and LA wildfire rebuilds are pulling factory-built housing into the mainstream. Prefab is still financially fragile: Boxabl went public with a going-concern warning, Mighty Buildings and Connect Homes left the consumer ADU market, and the Vallejo factory formerly called Factory_OS warned it might close. The survivors (Samara, Cover, Villa, Abodu, Plant Prefab) are the realistic design/DFM employers.

#### Cited Findings
- **ADU permits:** California issued a record ~41,800–42,000 ADU permits in 2025, +7% vs 2024 (41,844 / 41,831 / 42,005 depending on source), and ~24,467 ADUs were completed in 2025. One outlier source says 28,400. LA city figures conflict (12,335 vs 7,912). None of these were checked against HCD primary data. — [backyardadu.net](https://backyardadu.net/statistics/); [backyardadu.net dataset](https://backyardadu.net/ca-adu-permits-state-of-the-market/); [aduwizard](https://aduwizard.com/data-hub); contradicted by [yesnewsy](https://yesnewsy.com/california-adu-legislation-drives-backyard-building-surge/)
- **AB 1033** (effective Jan 1, 2024) lets cities opt in to selling ADUs separately as condos. As of Sept 25, 2026, one tracker lists four opt-in cities: San Jose, San Diego, San Francisco, Berkeley. Another says fewer than 15 cities by mid-2026. — [aduwizard CA laws](https://aduwizard.com/adu-laws/california/); [adurealtorca](https://adurealtorca.com/california-adu-laws-2026/)
- **SB 1211** allows up to 8 detached ADUs on a lot (up from 2). Its effective date is reported as Jan 1, 2025 or Jan 1, 2026 depending on source. (BK: it applies to lots with existing multifamily buildings.) — [propgpt](http://www.propgpt.com/blog/california-just-allowed-8-adus-per-lot-here-s-why-every-real-estate-investor-in-america-should-care); [aduwizard CA laws](https://aduwizard.com/adu-laws/california/)
- **LA wildfire rebuild (Jan 2025 Eaton/Palisades fires):** On Feb 6, 2026, Governor Newsom announced funding to help LA fire survivors get pre-built housing. — [Gov. of California](https://www.gov.ca.gov/2026/02/06/governor-newsom-announces-funding-for-la-fire-survivors-to-access-pre-built-housing-to-further-speed-recovery-and-maintain-neighborhood-character)
- Samara placed its first factory-built wildfire-rebuild ADU in Altadena in Jan 2026 and plans a series of LA rebuild units through 2026, donated through the nonprofit Steadfast LA. Cover's Palisades rebuild used non-combustible steel panels. Villa has projects in Altadena, Pacific Palisades and Malibu. — [a-du.homes](https://a-du.homes/blog/20260128-samara-la-fire-rebuild-adu); [Fast Company](https://www.fastcompany.com/91445960/prefab-housing-rebuild-effort-altadena); [Wildfire LA, Mar 2026](https://www.wildfirela.org/2026/03/07/a-faster-path-home-why-factory-built-rebuilds-are-gaining-ground-in-altadena-and-the-palisades/); [Casita Coalition toolkit](https://www.casitacoalition.org/adus-and-fire-recovery-toolkit)
- **Boxabl** (Las Vegas) began trading on Nasdaq as BXBL on Jul 20, 2026, after a SPAC merger valuing it at $3.5B. It later flagged going-concern doubt, with a net loss of $35.9M and operating cash outflow of $24.9M for the nine months to Sept 30, 2026. It has built 800+ units; its "waitlist" of ~50,000 is expressions of interest, not orders. — [Inman](https://www.inman.com/2026/07/20/boxabl-nasdaq-publicly-traded-tiny-home-modular/); [Construction Physics reading list 11/28/2026](https://www.construction-physics.com/p/reading-list-11282026)
- **Mighty Buildings** (Oakland, 3D-printed ADUs) reportedly listed itself for sale in Jan 2025 after layoffs and no longer sells ADUs to homeowners. **Connect Homes** is described as defunct. A 2026 buyer's guide lists Samara, Abodu, Villa, Plant Prefab, Studio Shed and Cover as "safe to shop." — [therenology](https://www.therenology.com/guides/adu/prefab); [ownadu](https://www.ownadu.com/guides/prefab-adu); [growthnavigate](https://www.growthnavigate.com/boxable-competitors)
- **Harbinger Production (formerly Factory_OS)**, Vallejo, CA: in Feb 2026 it warned it might close and lay off ~280–290 workers if it didn't win new contracts within 75 days. No later update found. — [Vallejo Sun](https://www.vallejosun.com/vallejo-modular-home-manufacturer-to-close-laying-off-all-employees/); [Daily Republic](https://www.dailyrepublic.com/news/solano-county/updated-modular-housing-firm-hopes-new-work-will-stave-off-closure/article_ef991caa-229c-4c89-a2d2-de383a7ed9cc.html)
- Other 2026 distress: Smart Modular Canada went bankrupt (reported Dec 18, 2026). Nonna Homes reportedly stopped building and had its license suspended in early 2026 (Substack essay only, low reliability). — [TBNewsWatch](https://tbnewswatch.com/local-news/smart-modular-canada-closes-doors-13149948); [Substack](https://nicolasboullosa.substack.com/p/the-housing-ladder-broke-ages-ago)
- Veev (Bay Area modular) shut down earlier (BK: late 2023). — [ProBuilder](https://www.probuilder.com/construction/off-site-construction/article/55221208/modular-home-building-pioneer-veev-to-shut-down)

#### Inferences
- Demand (record ADU permits, fire rebuilds, state money) is real, but the capital-heavy factory model keeps failing. The survivors are design-led, standardized-product companies (Samara, Cover, Abodu, Villa) that fit a furniture/product designer's DFM, vendor-coordination and design-to-production skills. Their roles are mostly on-site or hybrid in the Bay Area (Samara, Abodu, Villa: BK) or LA (Cover, Plant Prefab: BK).
- Check runway and funding status before accepting an offer at any prefab company.

#### Gaps
- No 2026 funding or hiring data found for Samara, Abodu, Villa, Cover or Plant Prefab specifically. No mass-timber or robotic-fabrication employers in California were verified this session.

### T6. AI expert-data / annotation platforms as a short-term income bridge

#### Takeaway
This is the fastest realistic income bridge: remote, hourly, US-wide, no sponsorship issues. Published pay for architects and CAD experts clusters around $70–100/hr, with a wide spread ($20–140/hr). Work is project-based and can stop without notice, so treat it as a bridge, not a job.

#### Cited Findings
- Mercor announced a $750M Series D at a $20B valuation on Nov 10, 2026 (up from $10B in Oct 2025). It reports a gross run rate over $2B (Jul 2026); experts reportedly keep ~60–70%. — [VCPost](https://www.vcpost.com/articles/130918/20261112/mercor-raises-750-million-20-billion-valuation-doubling-its-worth-just-over-year.htm); [olympusservices brief](https://olympusservices.net/briefs/mercor/); [Wikipedia](https://en.wikipedia.org/wiki/Mercor)
- Mercor's experts page advertises $45–200/hr for recent projects, with an average contracted rate of ~$137/hr (other sites say $90–109/hr). Contracts are hourly, remote and paid weekly. — [Mercor experts](https://www.mercor.com/experts/); [Mercor AI trainer pay](https://www.mercor.com/resources/experts/ai-trainer-salary-hourly-rates/)
- A third-party tracker (31 rates across 16 platforms): civil engineers and architects typically $85/hr (range $50–140); industrial/quality engineers $85/hr; CAD designers/drafters $70/hr. No industrial-designer category was found. — [origindatapartners](https://origindatapartners.com/guides/ai-training-pay-rates); [aitrainergigs](https://aitrainergigs.com/guides/ai-trainer-salary)
- Outlier (Scale AI) doesn't publish rates; estimates for generalist work are ~$15–35/hr. Scale agreed to a $12.5M California settlement over contractor classification, with a final approval hearing on Oct 30, 2026. — [Medium comparison](https://medium.com/@automation.labs/mercor-vs-outlier-vs-dataannotation-in-2026-the-real-hourly-pay-d2da1c0f56ba); [sidehustlenation](https://www.sidehustlenation.com/get-paid-to-train-ai/)
- Forbes (Sept 13, 2026): non-technical domain experts can earn "up to $200/hr" training AI. — [Forbes](https://www.forbes.com/sites/rachelwells/2026/09/13/how-to-get-paid-up-to-200hr-training-ai-without-a-tech-background/)
- CAD-specific AI-training postings in 2026 are listed under "Notable current postings" below. Tasks vary: building models, reviewing AI designs, or recording CAD-task demonstrations for computer-use agents. — [OpenTrain AI](https://www.opentrain.ai/jobs/cad-design-expert--cmwapj0vr00a008l6v38guej3/); [parailabs](https://parailabs.com/projects/stem/freecad-mechanical-cad-expert-ai-computer-use-trainer-3854)

#### Inferences
- 3D/CAD "computer-use" training (recording expert CAD sessions in FreeCAD, SolveSpace, SolidWorks, etc.) is a growing task type. Rhino/Fusion/Grasshopper experts should look for matching listings.
- Realistic plan: apply to 3–5 platforms in Jan 2027. Expect onboarding tests and uneven hours (5–20 h/wk is typical for Handshake-style projects). At $70–100/hr for 10–20 h/wk, that's ~$3–8k/month, which can fund a 1–3 month search or MVP work.

#### Gaps
- No verified 2026 pay data for Surge/DataAnnotation, Turing, micro1 or Handshake AI expert programs. The search budget ran out before these could be checked.

---

## Organizations

Fit scale: ★★★ strong / ★★ good / ★ stretch. "Verified 2026" means 2025–2026 status was confirmed through search this session.

### A. CAD / 3D design software (incumbents and established)

**1. Autodesk** — San Francisco (BK); SF is ~2–2.5 h from Monterey — CAD/BIM/PLM incumbent. ★★★
- What: Fusion (product design and manufacturing), Forma (AEC cloud), Flow (M&E), AutoCAD/Revit.
- Status (verified 2026): ~1,000 layoffs (~7%, mostly sales), Jan 2026 ([CG Channel](https://www.cgchannel.com/2026/01/autodesk-lays-off-a-further-1000-staff/)); neural CAD + AU 2026 agentic AI ([Autodesk](https://adsknews.autodesk.com/en/pressrelease/autodesk-advances-agentic-ai-in-its-three-industry-clouds/)); $200M into World Labs ([AI Track](https://theaitrack.com/world-labs-1b-autodesk-spatial-ai-3d/)); MaintainX acquisition ~$3.6B, Q3 2026 ([Cemex Ventures](https://www.cemexventures.com/construction-tech-investment-q3-2026/)).
- Why fit: the candidate uses Fusion. Neural CAD and the Assistant need industrial-design domain experts. Japanese is useful for APAC go-to-market.
- Roles: Fusion UX/product designer, design or technical evangelist, technical marketing/content creator, customer success/technical account manager, AI data/evaluation specialist, Autodesk Research.
- Mode: hybrid/remote varies by role (BK).
- Careers: https://www.autodesk.com/careers

**2. PTC (Onshape)** — Boston HQ (BK); Onshape is cloud-native, many roles remote (BK) — CAD/PLM. ★★
- Status (verified 2026): FeatureScript MCP server (Aug 2026), Onshape Labs (Jul 2026), Kepware/ThingWorx sale to TPG closed Mar 2026 ([PTC](https://www.ptc.com/en/news/2026/onshape-launches-featurescript-mcp-server); [Stock Titan](https://www.stocktitan.net/news/PTC/ptc-completes-divestiture-of-kepware-and-thingworx-mllea3nno3ng.html)).
- Why fit: the refocus on CAD and AI may create technical content, education, application engineer and customer success roles.
- Roles: application/solutions engineer, technical content/education, customer success.
- Careers: https://www.ptc.com (careers section)

**3. Robert McNeel & Associates (Rhino/Grasshopper)** — Seattle (BK); distributed team (BK) — CAD. ★★★ (fit) / ★ (hiring likelihood)
- Status: Rhino 8.33 released Jul 7, 2026. Rhino 9 has not been released ([Wikipedia](https://en.wikipedia.org/wiki/Rhinoceros_3D)). No hiring information found.
- Why fit: the candidate is a Rhino/Grasshopper and Fab Lab educator, and McNeel has strong Japan/Asia reseller ties (BK).
- Roles: technical support, training/education, Japan/Asia market liaison, Rhino.Inside or Grasshopper community. Also authorized Rhino trainer (ART) freelance work (BK).
- Careers: https://www.mcneel.com (no jobs page verified)

**4. nTop (nTopology)** — New York (BK); some remote US roles (BK) — implicit/lattice design software. ★★★ (fit)
- Status: no 2025–2026 news found this session. Unverified.
- Why fit: directly matches the candidate's interest in generative lattice design plus fabrication experience.
- Roles: application engineer, customer success engineer, technical content/education.
- Careers: https://www.ntop.com

**5. Carbon** — Redwood City (~1.5–2 h from Monterey, BK) — 3D printers and lattice design software. ★★
- Status: CA WARN notice for 78 workers, Sept 2025; ~303 employees as of Sept 2026; no layoffs in the last 12 months (third-party estimate) ([PlainLayoffs](https://plainlayoffs.com/employer/carbon); [6figr](https://6figr.com/company/carbon)).
- Why fit: lattice design (Carbon Design Engine, BK), product DFM, consumer products such as footwear and saddles (BK).
- Roles: application/design engineer, design for additive manufacturing, customer success, program manager.
- Mode: on-site/hybrid at Redwood City (BK).
- Careers: https://www.carbon3d.com

**6. Shapr3D** — Budapest HQ (BK) — Parasolid-based CAD for iPad/Mac/Windows. ★
- Status: conflicting signals. One board says the 2026 careers page has no open roles; others show an Aug 2026 "Future Shaprs" Budapest posting ([Simplify](https://simplify.jobs/c/Shapr3D); [Glassever](https://glassever.com/jobs/future-shaprs-job-4); [RemoteOK](https://remoteok.com/remote-jobs/remote-future-shaprs-shapr3d-1136770)).
- Roles: community, education, design advocate (remote US possible but unverified).
- Careers: https://www.shapr3d.com/careers

**7. Plasticity** — indie (BK: solo founder plus small team) — NURBS modeling for artists. ★ (community, freelance only)
- Status: active product, $175 one-time Indie license ([theinterregnum](https://theinterregnum.net/alternatives/rhino)). No hiring evidence.
- Use as a portfolio/tutorial channel rather than an employer.
- Site: https://www.plasticity.xyz

**8. Chaos (V-Ray, Enscape, Corona; possibly Cylindo)** — Sofia/global; US offices (BK) — archviz rendering. ★★★ (fit with startup idea)
- Status: not verified this session. Cylindo's 2026 AI master-assets launch is verified ([Imersian](https://www.imersian.com/blog/best-3d-product-configurators-furniture)); the Chaos ownership of Cylindo (2023) is BK.
- Why fit: archviz plus furniture 3D is the candidate's startup thesis. Chaos Cosmos asset library (BK).
- Roles: product manager or specialist (assets/Cosmos), 3D content lead, customer success, solutions engineer.
- Careers: https://www.chaos.com

**9. D5 Render** — China-based (BK) — real-time archviz. ★
- Status: unverified. Possible fit for Mandarin plus archviz community/education roles.
- Site: https://www.d5render.com

**10. Matterport (CoStar Group)** — Sunnyvale; a move to Palo Alto area was planned in 2025 (~75–100 min from Monterey) — 3D capture / digital twins. ★★
- Status: acquired by CoStar (2025). CoStar layoffs in Feb 2026 hit mostly Richmond photo/video and Homes.com content teams; no Matterport-specific 2026 cuts found ([Real Deal 2025](https://therealdeal.com/san-francisco/2025/05/19/behind-the-deal-on-the-matterport-costar-merger); [Real Estate News](https://www.realestatenews.com/2026/02/19/costar-confirms-layoffs-following-investor-criticism-ai-push)).
- Roles: 3D product design, solutions, AI/3D data quality.
- Careers: https://matterport.com / https://www.costargroup.com/careers

**11. Trimble (SketchUp, 3D Warehouse)** — Westminster CO HQ; Sunnyvale office (BK) — AEC software. ★★ (BK, unverified)
- Why fit: 3D Warehouse manufacturer catalogs are a channel for the candidate's "real purchasable furniture" models.
- Roles: content/partnerships, product specialist.
- Careers: https://www.trimble.com

### B. AI-CAD and design-AI startups

**12. Vizcom** — HQ unverified (BK: SF Bay Area) — AI sketch-to-render/3D for industrial designers. ★★★
- Status: $27M Series B (Oct 2025), ~$52M total ([Vizcom](https://vizcom.com/blog/announcing-our-series-b)).
- Why fit: the core users are industrial and furniture designers. The startup needs designer-practitioners for product, design advocacy, workflow content and model evaluation.
- Roles: design advocate/evangelist, product designer, customer success (enterprise ID teams), AI training-data/evaluation designer.
- Site: https://vizcom.com

**13. Backflip AI** — HQ unverified (BK: Boston/SF; founder from Markforged) — scan/mesh to parametric CAD. ★★★
- Status: $30M Series A (Dec 2024); reported GA Aug 3, 2026, with Fusion add-in plus web app ([llms.blog](https://www.llms.blog/posts/best-ai-cad-tools)).
- Why fit: Fusion plus reverse-engineering plus DFM. Close to the candidate's photo/scan-to-3D thinking.
- Roles: design/application engineer, solutions engineer, technical content, CAD data/evaluation.
- Site: https://www.backflip.ai

**14. Zoo (formerly KittyCAD)** — remote-first US (BK) — AI-native CAD (Design Studio, Zookeeper, KCL). ★★
- Status: Zookeeper 2026; KCL 3 Oct 2026; last confirmed funding 2023 ([DE247](https://www.digitalengineering247.com/article/zoo-introduces-zookeeper-agent-for-cad-design/products); [CB Insights](https://www.cbinsights.com/company/kittycad)).
- Roles: mechanical/industrial design expert for evaluation and examples, developer relations/content, community.
- Note: no new funding since 2023 was found. Check runway.
- Site: https://zoo.dev

**15. Adam (formerly AdamCAD)** — SF (YC W25, BK) — text-to-CAD copilot. ★★
- Status: $4.1M seed; MCP/API in beta ([Apollo Technical](https://www.apollotechnical.com/ai-cad-tools/); [llms.blog](https://www.llms.blog/posts/best-ai-cad-tools)).
- Roles: founding design engineer / CAD expert, community, product design. Early-stage, likely SF on-site.
- Site: unverified (BK: adam.new)

**16. Leo AI** — Israel/US (BK) — AI copilot for mechanical engineers. ★★
- Status: $5M seed, $9.7M total ([Apollo Technical](https://www.apollotechnical.com/ai-cad-tools/)).
- Roles: mechanical design domain expert, solutions/customer success (US).
- Site: unverified (BK: getleo.ai)

**17. Mach9** — HQ unverified (BK: Pittsburgh) — AI CAD for civil/survey. ★
- Status: $34M Series A, Oct 2026 ([TechCrunch](https://techcrunch.com/2026/10/21/mach9-raises-34m-after-pivoting-to-ai-cad-software/)).
- Fit is weaker (civil, not product), but freshly funded and likely hiring solutions and customer roles.

**18. CADDi** — Tokyo HQ; US office (BK) — manufacturing AI (drawings plus supplier data). ★★★ (language/manufacturing fit)
- Status: $114M Series D at $1.2B, Sept 2026 ([Ventureburn](https://ventureburn.com/caddi-raises-114-million-to-build-ai-factory-platform/); [CADDi](https://caddi.com/en-us/news/announcements/)).
- Why fit: Japanese native, factory/vendor coordination in Japan and China, and DFM/drawings experience.
- Roles: US customer success/solutions, bilingual program manager, domain expert for drawing AI.
- Careers: https://caddi.com/en-us/

### C. Generative 3D / spatial AI

**19. World Labs** — SF (BK) — spatial AI / world models (Marble, World API). ★★
- Status: $1B, Feb 2026 ([AI Track](https://theaitrack.com/world-labs-1b-autodesk-spatial-ai-3d/)).
- Roles: 3D/technical artist, design or creative evaluation, product design for 3D tools, solutions for architecture/archviz customers.
- Careers: https://www.worldlabs.ai

**20. Meshy** — Sunnyvale per one source (~75–90 min from Monterey) / Beijing per another — image/text-to-3D. ★★★
- Status: ~$400M Series B at $1.5B, Jul 2026 ([Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/meshy-raises-nearly-400-million-150000338.html)).
- Why fit: Mandarin plus 3D plus product design. The candidate's furniture/PBR use case is a natural "vertical solution" there.
- Roles: 3D product designer, technical artist (PBR/materials), solutions/partnerships (e-commerce, furniture), community/education.
- Site: https://www.meshy.ai

**21. Tripo AI (VAST)** — China (BK) — image/text-to-3D. ★★
- Status: reportedly ~$350M+ across mid-2026 rounds; single source, unverified ([Startup Fortune](https://startupfortune.com/meshy-just-closed-the-biggest-ai-3d-funding-round-ever-and-half-of-big-tech-is-already-a-customer/)).
- Roles: US partnerships/BD, solutions, community (Mandarin is an advantage).
- Site: https://www.tripo3d.ai

**22. Google DeepMind (former Common Sense Machines team)** — CSM was Cambridge, MA; DeepMind/Google roles in Mountain View (~1.5–2 h) (BK). ★
- Status: acquisition closed Jan 24, 2026 ([GuruFocus](https://www.gurufocus.com/news/8548308/google-acquires-common-sense-machines-to-enhance-ai-capabilities?mobile=true)).
- Roles: 3D data quality / rater programs (often through vendors), technical artist. Highly competitive.

**23. Luma AI** — Palo Alto (BK) — now video/creative agents. ★
- Status: Genie text-to-3D sunset ~Jan 2026 ([radiancefields.com](https://radiancefields.com/platforms/luma-ai)). Low 3D fit now.

**24. Polycam** — SF (BK) — photogrammetry/3D capture. ★★
- Status: ~47–49 staff, last raise Feb 2024 ([Tracxn](https://tracxn.com/d/companies/polycam/__dAnlbEUZ1WaNOvZedtx8UUnViMs06AAa4jHziGB8ASI)).
- Roles: product/design, customer success for AEC/real estate users.
- Site: https://poly.cam

**25. Kaedim** — London/US (BK) — image-to-3D with human artists in the loop. ★★ (contract 3D work)
- Status: unverified 2026. Has historically used freelance 3D artists (BK).
- Site: https://www.kaedim3d.com

**26. Spline** — SF/remote (BK) — browser 3D design tool. ★ (unverified)
- Site: https://spline.design

**27. NVIDIA (Omniverse, OpenUSD, generative 3D research)** — Santa Clara (~75–90 min). ★
- Status: unverified this session. Roles: technical product marketing, solutions architect (AEC/manufacturing digital twins), content. Very competitive.
- Careers: https://www.nvidia.com/en-us/about-nvidia/careers/

**28. Odyssey** — SF Bay Area (BK) — world models / generative 3D video. ★ (unverified)

### D. 3D commerce / furniture visualization (closest to the candidate's startup idea)

**29. Cylindo** — Copenhagen/US (BK; possibly a Chaos company) — furniture 3D product visualization. ★★★
- Status: AI master assets from reference images; Quickshot, 2026 ([Imersian](https://www.imersian.com/blog/best-3d-product-configurators-furniture)).
- Why fit: the closest existing product to "photo → faithful furniture 3D with PBR."
- Roles: 3D asset/material QA lead, solutions/customer success for furniture brands, product manager.
- Site: https://www.cylindo.com

**30. Threekit** — Chicago (BK); remote roles likely — 3D configurators, now "AI-native CPQ." ★★
- Status: 2026 positioning as AI-native CPQ ([Zolak](https://zolak.tech/blog/best-product-configurator)). Overlaps with the candidate's quoting/metadata idea.
- Roles: solutions engineer, 3D production manager, customer success (furniture/manufacturing).
- Site: https://www.threekit.com

**31. VNTANA** — Los Angeles (BK) — 3D asset optimization/pipeline from CAD. ★★
- Status: active ([decorviz](https://decorviz.ai/resources/best-tools-for-furniture-retailers/)).
- Roles: solutions/3D specialist, customer success.
- Site: https://www.vntana.com

**32. 3D Cloud by Marxent** — Miamisburg, OH; remote-friendly likely — furniture/home-improvement 3D configurators and room planner. ★★
- Status: active; customers include Lowe's, Ashley, La-Z-Boy ([Software Advice](https://www.softwareadvice.com/product-configurator/3d-cloud-profile)).
- Roles: 3D content/production lead, solutions, product.
- Site: https://www.marxentlabs.com

**33. Hover** — SF (BK) — 3D home models from phone photos (exteriors/interiors). ★★ (unverified 2026)
- Why fit: a photo-to-3D product for building and design.
- Site: https://hover.to

**34. Wayfair (3D/visual tech)** — Boston (BK); some remote — e-commerce 3D. ★ (unverified 2026)
- Careers: https://www.aboutwayfair.com/careers

**35. IKEA (Kreativ / former Geomagical Labs)** — Bay Area origin (BK, unverified) — AI room design. ★ (unverified)

### E. AEC software (computational / generative design, BIM)

**36. Higharc** — Durham, NC HQ (BK); remote-friendly (BK) — AI/parametric design-to-build for homebuilders. ★★★
- Status: $95M Series C, Jun 30, 2026, $170M+ total ([PR Newswire](https://www.prnewswire.com/news-releases/higharc-raises-95m-series-c-to-scale-ai-for-homebuilding-302814598.html)).
- Why fit: architectural product development; productized home plans; design systems/libraries.
- Roles: architectural designer (product content/plan libraries), product designer, solutions/implementation, design program manager.
- Site: https://higharc.com

**37. Motif** — NYC (BK) — next-gen architecture design/BIM. ★★
- Status: $46M (Jan 2025) ([TechCrunch](https://techcrunch.com/2025/01/30/ex-autodesk-execs-snag-46m-to-build-the-next-gen-of-architecture-design/)).
- Roles: product designer, architect-in-residence/domain expert, customer success.
- Site: https://motif.io (BK)

**38. Arcol** — NYC (BK) — browser BIM 2.0, expanding to GCs. ★★
- Status: active in AEC Magazine coverage ([AEC Magazine](https://aecmag.com/bim/arcols-play-for-general-contractors/)).
- Site: https://www.arcol.io

**39. Snaptrude** — SF/Bengaluru (BK) — collaborative BIM. ★
- Status: ~$21M raised ([AEC Magazine](https://aecmag.com/search/renderings/feed/rss2/)).
- Site: https://www.snaptrude.com

**40. TestFit / Hypar / cove.tool / Augmenta** — Dallas / Seattle / Atlanta / Toronto (all BK) — generative feasibility, parametric building systems, building analysis, automated building systems. ★
- Status: active products; no 2026 news ([aecplustech](https://www.aecplustech.com/blog/top-generative-design-tools-aec-how-far-have-they-come)).
- Roles: solutions/customer success for architects. Grasshopper skill is relevant to Hypar and TestFit.

### F. Prefab / modular / ADU (California)

**41. Samara (Backyard)** — Bay Area (Redwood City or Vallejo per conflicting sources; Airbnb spinout per BK) — factory-built ADUs. ★★★
- Status: Altadena rebuild ADU Jan 2026; LA series planned through 2026 ([a-du.homes](https://a-du.homes/blog/20260128-samara-la-fire-rebuild-adu); [CB Insights](https://www.cbinsights.com/company/samara-1)).
- Why fit: product/industrial design of a standardized home "product"; furniture and interior kits; DFM; factory coordination.
- Roles: product design engineer, industrial designer (interiors/fixtures), design program manager, factory/supplier quality.
- Mode: on-site/hybrid Bay Area (BK).
- Site: https://samara.com

**42. Abodu** — Redwood City (BK) — prefab ADUs. ★★
- Status: listed as active/"safe to shop" in a 2026 guide ([therenology](https://www.therenology.com/guides/adu/prefab)).
- Roles: product/design engineer, design program manager, supply chain.
- Site: https://www.abodu.com

**43. Villa Homes** — California (HQ unverified) — prefab ADUs; LA fire-zone projects. ★★
- Status: Altadena/Palisades/Malibu projects ([Fast Company](https://www.fastcompany.com/91445960/prefab-housing-rebuild-effort-altadena)).
- Site: https://www.villahomes.com

**44. Cover** — Los Angeles (BK) — steel-panel prefab homes/ADUs; Palisades rebuild. ★★ (LA is ~5 h from Monterey, so only if remote)
- Status: Palisades rebuild ([Wildfire LA](https://www.wildfirela.org/2026/03/07/a-faster-path-home-why-factory-built-rebuilds-are-gaining-ground-in-altadena-and-the-palisades/)).
- Site: https://cover.build

**45. Plant Prefab** — Rialto, CA (BK) — custom prefab homes/ADUs. ★
- Status: listed active, 2026 ([therenology](https://www.therenology.com/guides/adu/prefab)).
- Site: https://www.plantprefab.com

**Watch list / caution (prefab):** Boxabl (Las Vegas; Nasdaq BXBL; going-concern warning) ([Inman](https://www.inman.com/2026/07/20/boxabl-nasdaq-publicly-traded-tiny-home-modular/); [Construction Physics](https://www.construction-physics.com/p/reading-list-11282026)). Harbinger (formerly Factory_OS), Vallejo: closure risk, Feb 2026 ([Vallejo Sun](https://www.vallejosun.com/vallejo-modular-home-manufacturer-to-close-laying-off-all-employees/)). Mighty Buildings (for sale / exited ADU) and Connect Homes (defunct) ([therenology](https://www.therenology.com/guides/adu/prefab)). Also (BK, unverified) Dusty Robotics (Mountain View, layout robots) and Studio Shed (Colorado).

### G. AI expert-data platforms (remote contract income bridge)

**46. Mercor** — SF; remote contracts — expert marketplace for AI labs. ★★★ (bridge)
- $20B valuation (Nov 2026); $45–200/hr advertised ([VCPost](https://www.vcpost.com/articles/130918/20261112/mercor-raises-750-million-20-billion-valuation-doubling-its-worth-just-over-year.htm); [Mercor](https://www.mercor.com/experts/)).
- Target listings: architecture, industrial design, CAD/3D, product design, Japanese-language evaluation.

**47. Outlier (Scale AI)** — remote — generalist plus expert tasks. ★ (low published pay, ~$15–35/hr; classification settlement) ([Medium](https://medium.com/@automation.labs/mercor-vs-outlier-vs-dataannotation-in-2026-the-real-hourly-pay-d2da1c0f56ba)). Site: https://outlier.ai

**48. Handshake AI** — remote — expert AI trainer projects, e.g., a SolveSpace CAD trainer at 5–20 h/wk, pay TBD ([edtech.com listing](https://www.edtech.com/jobs/solvespace-specialist-ai-trainer-6694)). ★★

**49. OpenTrain AI** — remote — CAD expert listings at $40–120/hr ([OpenTrain](https://www.opentrain.ai/jobs/cad-assembly-design-expert--cmur9ya3j000706pbrqd9dhpz/)). ★★

**50. AfterQuery** — remote — "CAD Designer – AI Trainer" at $80–100/hr, contract, via Indeed ([Indeed](https://www.indeed.com/q-cad-modeling-jobs.html)). ★★

Not verified this session (BK leads): Surge AI / DataAnnotation, Turing, micro1, Invisible, Snorkel expert network. All recruit domain experts remotely.

---

## Notable current postings

All found through search-result summaries; pages were not opened. Dates and live status are unconfirmed, so check each listing.

| Posting | Platform | Pay (posted) | Mode | Source |
|---|---|---|---|---|
| CAD Assembly Design Expert | OpenTrain AI | $40–90/hr | Remote contract | [link](https://www.opentrain.ai/jobs/cad-assembly-design-expert--cmur9ya3j000706pbrqd9dhpz/) |
| CAD Design Expert (English) | OpenTrain AI | $88/hr flat | Remote contract | [link](https://www.opentrain.ai/jobs/cad-design-expert--cmwapj0vr00a008l6v38guej3/) |
| FreeCAD Expert (BIM & IFC focus) | OpenTrain AI | $30–120/hr | Remote contract | [link](https://www.opentrain.ai/jobs/freecad-expert-bim-and-ifc-focus--cmpw4sbcd006204ky66u59vmu/) |
| CAD Designer – AI Trainer | AfterQuery (via Indeed) | $80–100/hr | Remote contract | [Indeed search](https://www.indeed.com/q-cad-modeling-jobs.html) |
| SolidWorks CAD Modeler for AI Training | SaidGig | $40–100/hr; no prior AI experience needed | Remote | [link](https://www.saidgig.com/jobs/solidworks-specialist-a3d4b03a) |
| CAD Specialist for AI Model Training | SaidGig | $20–70/hr | Remote | [link](https://www.saidgig.com/jobs/cad-expert-4a3a4ccd) |
| CAD Expert (AutoCAD 2D/3D) | JT AI Labs | $20–70/hr | Remote (Europe-focused platform) | [link](https://www.jtlabs.ai/en/opportunities/af0383bc-1dac-45de-98d4-d1f4d9bbe3fc) |
| SolveSpace Specialist – AI Trainer | Handshake | TBD; ~5–20 h/wk | Remote, async | [link](https://www.edtech.com/jobs/solvespace-specialist-ai-trainer-6694) |
| FreeCAD / Mechanical CAD Expert, AI computer-use trainer | SME Careers (parailabs) | up to $30/hr; records CAD sessions | Remote | [link](https://parailabs.com/projects/stem/freecad-mechanical-cad-expert-ai-computer-use-trainer-3854) |
| Mercor expert projects (general) | Mercor | $45–200/hr; avg ~$137/hr | Remote, weekly pay | [link](https://www.mercor.com/experts/) |
| "Future Shaprs" (talent pool) | Shapr3D | not stated | Budapest / remote listing | [Glassever](https://glassever.com/jobs/future-shaprs-job-4); [RemoteOK](https://remoteok.com/remote-jobs/remote-future-shaprs-shapr3d-1136770) |

Benchmark pay for AI-training domain experts (third-party tracker): architects/civil engineers ~$85/hr typical ($50–140); CAD designers/drafters ~$70/hr — [origindatapartners](https://origindatapartners.com/guides/ai-training-pay-rates).

Full-time posted pay ranges (Autodesk, Vizcom, Higharc, Samara, Meshy, etc.): NOT retrieved. Careers pages (Ashby, Greenhouse, etc.) could not be opened. See Caveats.

---

## Caveats

- **Tool limits this session:** WebFetch was blocked for every host tried (dealroom.co, cemexventures.com, jobs.ashbyhq.com, prnewswire.com, techcrunch.com, vallejosun.com). The shared WebSearch budget ran out after ~25 searches. So:
  1. Every cited fact comes from search-result summaries, not full-page reads. Numbers should be checked on the linked page before publication.
  2. No careers page was opened. Open roles and full-time pay ranges for target companies are NOT verified. The org list gives role types to target, not confirmed openings.
  3. Some organizations requested in the brief could not be checked for 2026 status: nTop, Chaos/Enscape, D5, Kaedim, Spline, Odyssey, NVIDIA Omniverse hiring, Hover, Wayfair, IKEA, Surge, Turing, micro1, Abodu/Villa/Plant Prefab specifics, and mass-timber or robotic-fabrication firms. These are marked (BK) or "unverified."
- **(BK) items** (HQ cities, remote policies, Chaos–Cylindo ownership, SB 1211 multifamily scope, Veev closure date, etc.) are pre-2026 background knowledge and need verification.
- **Conflicting data flagged inline:** CA 2025 ADU permits (≈42k vs 28.4k); Meshy HQ (Sunnyvale vs Beijing); Samara HQ (Redwood City vs Vallejo); Zoo Zookeeper launch month; SB 1211 effective date; a possible second World Labs $1B round (Nov 2026, unconfirmed); Tripo amounts (single source); Autodesk layoff % (7% vs 9%).
- **Aggregator quality:** many trend numbers come from secondary aggregators or affiliate blogs (AI-trainer pay, ADU stats, AI-CAD roundups). Higher-quality sources used where available: Autodesk/PTC newsrooms, TechCrunch, Inman, Gov.ca.gov, Fast Company, AEC Magazine, DEVELOP3D.
- **Monterey practicality:** daily commuting is only realistic to the San Jose / Sunnyvale / Santa Clara cluster (~75–90 min): Meshy (if Sunnyvale), NVIDIA, Matterport. Peninsula (Redwood City / Palo Alto: Carbon, Abodu, Luma, Matterport's planned move) and SF (Autodesk, World Labs, Vizcom/Adam if SF) suit remote-first or 1x/week hybrid roles. LA-based prefab (Cover, Plant Prefab, VNTANA) needs remote arrangements.
- **Prefab employer risk:** several 2025–2026 prefab failures and distress signals. Check funding and runway before joining.
- **Expert-data work:** project-based, can end without notice. California has an active contractor-classification dispute (Scale AI $12.5M settlement), so expect 1099 status with no benefits.
