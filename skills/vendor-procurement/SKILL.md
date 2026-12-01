---
description: >
  This skill should be used when the user needs to understand vendor
  relationships, technology procurement decisions, build-vs-buy tradeoffs,
  vendor lock-in, data ownership, or software cost structures in a municipal
  context, or wants to know what open-source or self-hosted alternatives exist
  for a municipal software category. Triggers include any mention of vendor
  lock-in, data portability, build vs buy, technology procurement, contract
  evaluation, SaaS costs, open-source alternatives, vendor replacement,
  self-hosted options, migration from a vendor product, or when assessing
  whether a municipality should own vs rent its software infrastructure.
---

# Vendor Procurement

The knowledge behind the `vendor-evaluate` and `vendor-renewal-watcher` workflows: how to decompose what a vendor sells, how to judge lock-in, when building beats buying, which contract terms deserve attention, and what the open-source landscape looks like for each category of municipal software. (Earlier versions split this across two vendor knowledge skills; it is one skill now.)

## State-Specific Requirements

Read `state-references/{STATE}.md` (the state abbreviation from `municipal.local.md`, e.g. `state-references/IL.md`) before giving procurement guidance: competitive bidding thresholds, joint purchasing statutes and cooperative purchasing authority live there, not in this skill.

Check the state reference's freshness metadata (`last_verified`, `freshness_window_days`, `status`) before relying on any threshold or public-records point. If the reference is missing, past its window, or lacks metadata, treat it as background only and recommend verification against current statutes, the local procurement ordinance, staff, or the municipal attorney.

Cite a bidding threshold, statute or code section only when it is printed in the supplied materials, a code section actually retrieved, or the state reference, and say which. Otherwise write "confirm the governing threshold with the clerk, purchasing staff or attorney". Check `municipal.local.md` for local purchasing ordinances and IT staffing capacity before recommending a procurement path.

## What this skill's knowledge is, and is not

The category landscape, vendor names, tier placements and decomposition patterns below are general background written at a point in time. They are a starting map for questions, not findings about any particular vendor or contract. When an analysis uses them, tag the point `[not in the materials]` (general background) and check anything a decision turns on against the actual contract, the vendor's current documentation, or a named public source. This skill states no market prices or typical spend figures: cost claims in an output come from the contract, quote or budget in front of you, with the page.

## Overview

Municipalities spend significant portions of their budgets on software and technology services, often through multi-year SaaS contracts with specialized govtech vendors. These relationships can deliver real value — but they can also create dependencies that erode municipal control over public data, inflate costs over time, and limit the organization's ability to adapt to rapidly changing technology.

This skill provides frameworks for evaluating vendor relationships, understanding what municipalities are actually paying for, and assessing whether alternatives — including open-source and in-house approaches — are feasible.

## The Municipal Software Landscape

### How Municipalities Acquire Software

Most municipal software follows one of three procurement paths:

**Enterprise SaaS contracts**: Annual subscriptions for cloud-hosted platforms. The vendor provides the software, hosting, maintenance, and support. The municipality configures the platform for its needs. Common for ERP, CRM, permitting, FOIA management, agenda management, and utility billing.

**Custom development**: A software consultant builds a bespoke application for the municipality. The city may own the code, or the consultant may retain IP rights. Common for citizen portals, internal tools, and integrations between systems.

**Cooperative purchasing**: The municipality buys through a state master contract or cooperative purchasing agreement (e.g., NASPO, U.S. Communities). Reduces procurement overhead but limits negotiation on terms.

### The Consolidation Pattern

The govtech vendor landscape has consolidated rapidly. A small number of platform companies — Granicus, CivicPlus, Tyler Technologies, Accela — have acquired dozens of niche products and bundled them into suites. This consolidation has consequences:

- **Cross-selling pressure**: Once a city uses one product in a suite, the vendor pushes additional products with integration advantages
- **Switching cost compounding**: Leaving one product means disrupting integrations with the others
- **Pricing leverage**: As the vendor's footprint grows within a municipality, their negotiating position strengthens at each renewal
- **Innovation slowdown**: Acquired products often receive less investment post-acquisition, maintained at "good enough" rather than advancing with the market

### The AI Layer Complication

As AI capabilities are added to municipal software, the vendor dependency question deepens:

- **Model lock-in**: If a vendor's AI features are hardcoded to a single model provider (e.g., OpenAI), the municipality inherits that dependency without choosing it
- **Opaque reasoning**: Proprietary AI features may not allow the municipality to inspect how decisions or recommendations are generated
- **Training data questions**: What data was the system trained on? Does the vendor use municipal data to improve models for other clients?
- **Update cadence mismatch**: Underlying AI models improve rapidly (new modalities, better reasoning, lower costs), but vendor product updates follow their own slower roadmap

## Technical Decomposition Framework

### Purpose

Most municipal software can be decomposed into functional components, many of which are commodity capabilities available from multiple sources or as open-source. The decomposition makes the vendor's value proposition legible — revealing where the vendor provides genuine value and where they're applying markup to commodity infrastructure.

### Component Categories

**Commodity**: Well-understood capability available as open-source or from multiple commercial providers. Examples: web forms, email delivery, PDF generation, database storage, user authentication, basic reporting dashboards.

**Configured commodity**: Standard technology that requires meaningful domain-specific configuration for a government context. Examples: workflow engines configured with statutory deadlines, form builders configured with jurisdiction-specific fields, notification systems configured with compliance-required language.

**Proprietary**: Genuinely unique vendor capability that would be expensive or difficult to replicate. Examples: specialized compliance certifications (CJIS, FedRAMP), deep integrations with other government platforms, proprietary algorithms trained on large datasets. *Genuine proprietary value is rarer than vendors suggest.*

**Markup**: The vendor is reselling or wrapping a third-party service at a premium. Examples: AI chatbot wrapping an OpenAI API, SMS service wrapping a Twilio API, analytics wrapping a standard BI tool. The vendor's value-add is the government-context configuration and support, not the underlying technology.

### Decomposition Process

1. **List the deliverables** from the contract scope of work
2. **For each deliverable**, identify the core technical function (what does it actually do?)
3. **Categorize** each function: commodity, configured commodity, proprietary, or markup
4. **Identify open-source alternatives** for commodity and configured-commodity components
5. **Assess the vendor's value-add** — what, specifically, does the vendor provide beyond the commodity capability?
6. **Estimate the configuration gap** — how much work would it take to achieve the vendor's configuration using open tools?

### Common Decomposition Patterns

**Municipal chatbot** (e.g., Citibot, Polly):
| Component | Category | Notes |
|-----------|----------|-------|
| LLM / NLP engine | Markup | Wraps OpenAI, Anthropic, or similar API |
| RAG pipeline over city content | Configured commodity | Vector DB + embeddings + prompt engineering |
| Web chat widget | Commodity | Many open-source options |
| SMS integration | Markup | Wraps Twilio or similar |
| CRM integration | Configured commodity | API integration with Salesforce, etc. |
| Analytics dashboard | Commodity | Standard BI/reporting |
| Multi-language support | Markup | Wraps model's native multilingual capability |
| Government-context training | Configured commodity | Prompt engineering + content curation |

**FOIA management system** (e.g., NextRequest, GovQA):
| Component | Category | Notes |
|-----------|----------|-------|
| Request intake form | Commodity | Web form with file upload |
| Workflow/state machine | Configured commodity | Request lifecycle with statutory deadlines |
| Document management | Commodity | File storage with metadata |
| Redaction tools | Configured commodity | PDF redaction with exemption tagging |
| Public portal | Commodity | Status page with search |
| Email notifications | Commodity | Triggered emails |
| Reporting | Commodity | Standard dashboards |
| Compliance engine | Configured commodity | Jurisdiction-specific deadline calculations |

**Agenda management** (e.g., Legistar, Granicus):
| Component | Category | Notes |
|-----------|----------|-------|
| Agenda builder | Configured commodity | Document assembly with templates |
| Legislation tracking | Configured commodity | Version history and workflow |
| Public portal | Commodity | Searchable archive |
| Meeting minutes | Commodity | Document templates |
| Voting record | Commodity | Roll call tracking |
| Video integration | Markup | Wraps streaming/archival service |

## Lock-In Evaluation Framework

### The Five Dimensions of Vendor Lock-In

**1. Data lock-in**: Can the municipality extract its data in a usable format?
- Does the vendor provide a documented export API?
- What formats are available (open standards vs. proprietary)?
- Does the export include all data (records, metadata, audit trails, configurations)?
- What does the vendor's contract say about data ownership at termination?
- Is there a cost associated with data export?

**2. Platform lock-in**: How deeply is the vendor embedded in the municipality's operations?
- How many other systems integrate with this product?
- Would switching require reconfiguring adjacent systems?
- Are staff trained on vendor-specific interfaces that don't transfer?
- Does the vendor provide single sign-on or identity management that other systems depend on?

**3. Contract lock-in**: Do the contract terms favor the vendor at renewal?
- Auto-renewal provisions (what's the opt-out window?)
- Price escalation mechanisms (CPI-based? Uncapped?)
- Early termination penalties
- Multi-year commitments that outlast the underlying technology cycle

**4. Knowledge lock-in**: Does the vendor hold institutional knowledge the municipality can't access?
- Configuration settings that aren't documented or exportable
- Workflow customizations that live in the vendor's platform, not in municipal documentation
- Historical data about system performance and usage patterns
- Vendor staff who understand the municipality's setup better than municipal staff do

**5. Compliance lock-in**: Does the vendor's certification create regulatory dependency?
- CJIS, HIPAA, FedRAMP certifications that are expensive for alternatives to obtain
- Compliance documentation that references the specific vendor's architecture
- Audit trails that would need to be reconstructed during a migration

### Lock-In Classification

Name the tier in words and give the contract clause or document that puts it there ("Moderate: export is CSV only [contract §9.2]"). Where the contract or vendor documentation was not available, say the dimension could not be assessed; do not assign a tier from general impressions of the vendor.

**Critical**: The municipality cannot leave this vendor without significant data loss, service disruption, or cost. Immediate concerns include: vendor claims ownership of usage data, no export API exists, proprietary data formats with no migration path, or termination would violate compliance requirements.

**Moderate**: Switching is feasible but costly. The municipality could leave, but it would require meaningful effort: re-implementation of workflows, staff retraining, data migration from limited export tools, or renegotiation of adjacent integrations.

**Low**: The municipality retains effective control. Data is exportable in open formats, APIs are documented, contract terms are reasonable, and switching to an alternative would be a planned project rather than a crisis.

## Build-vs-Buy Decision Framework

### When Building Makes Sense

- The capability is primarily commodity technology with government-context configuration
- The municipality has technically capable staff (or access to a technical partner)
- The vendor's price significantly exceeds the cost of the underlying components
- Data ownership and portability are priorities
- The municipality wants to adapt the system faster than the vendor's update cadence allows
- The use case is shared across many municipalities (community-maintained open-source is viable)

### When Buying Makes Sense

- The capability requires genuine proprietary technology or specialized compliance
- The municipality has no technical staff and no access to a technical partner
- The vendor's price is reasonable relative to the value and the build-maintain cost
- Time-to-deploy is critical and the vendor can deliver faster
- The vendor's support relationship provides real value for a small staff

### When the Third Option Makes Sense

Open-source infrastructure with a support partner — not vendor-dependent, not fully DIY:

- The municipality wants to own and control the system but needs implementation help
- The capability is well-suited to open-source (commodity + configuration)
- A support organization exists that can provide maintenance and updates
- The municipality values data ownership, model agnosticism, and long-term cost control
- The staff is willing to build capacity over time rather than outsource permanently

### Build Feasibility Assessment Criteria

| Factor | Question | Assessment |
|--------|----------|------------|
| Technical complexity | How many components are commodity vs. proprietary? | [Count and ratio] |
| Staff capacity | Does the municipality have staff who could maintain this? | [Yes/With training/No] |
| Maintenance burden | What's the ongoing effort to keep it running? | [Hours/month estimate] |
| Risk tolerance | What happens if the build fails or stalls? | [Fallback plan] |
| Time horizon | How soon is the capability needed? | [Weeks/Months/Flexible] |
| Community support | Is there an active open-source community around the components? | [Strong/Moderate/Minimal] |

### Cost Comparison Methodology

Always compare total cost of ownership over a **3-year and 5-year horizon**:

**Vendor costs include:**
- Implementation/setup fees
- Annual subscription
- Price escalation over term
- Per-seat or per-unit overages
- Add-on modules (redaction, SSO, storage, analytics)
- Integration maintenance
- Training (initial and ongoing for staff turnover)

**Build costs include:**
- Development time (internal staff or contractor)
- Infrastructure (hosting, storage, domain, SSL)
- Third-party services (API costs for AI models, SMS, email delivery)
- Ongoing maintenance and updates
- Staff training and documentation
- Opportunity cost of staff time diverted from other work

**What cost comparisons don't capture** (say so in the output):
- Value of vendor support relationship (someone to call)
- Risk premium for self-managed systems
- Staff learning curve and productivity dip during transition
- Potential for scope creep in custom builds
- Political cost of a failed build attempt

## AI-Specific Assessment Criteria

When the vendor's product includes AI or machine learning capabilities, apply these additional evaluation criteria:

### Model Dependency
- Is the system locked to a single AI model provider?
- Can the municipality (or the vendor) switch models if a better option emerges?
- What happens to the system if the underlying model provider changes pricing, terms, or capabilities?

### Transparency
- Can the municipality see what data the AI was trained on?
- Are the AI's outputs explainable — can a staff member understand why the system produced a particular response?
- Does the vendor's system show its sources for AI-generated content?

### Data Usage
- Does the vendor use municipal data to train or improve models for other clients?
- Are resident interactions with AI systems logged and retained? By whom? For how long?
- Is resident data shared with the underlying model provider?

### Update Cadence
- How quickly does the vendor incorporate improvements in underlying AI models?
- Are new modalities (voice, vision, file upload) available as the underlying models add them?
- Who controls the update timeline — the municipality, the vendor, or the model provider?

### Cost Structure
- What is the vendor's AI cost relative to the underlying API cost? (This reveals the markup)
- Are there per-query or per-token costs that could scale unexpectedly?
- Does the vendor pass through model provider price decreases or only price increases?

## Contract Term Red Flags

### Terms That Should Concern Any Municipality

| Term | Why It Matters | What to Negotiate |
|------|---------------|-------------------|
| "Usage data is the confidential information of [Vendor]" | The vendor claims ownership of data about how your staff and residents use the system | Usage data should be the municipality's data |
| "Data will not be provided under any circumstances" after deletion | No data portability at contract end | Require data export in open formats upon termination |
| Auto-renewal with <90 day opt-out | Easy to miss the window and be locked in for another term | Require 180-day notice and explicit renewal approval |
| Uncapped annual escalation | Costs can increase unpredictably | Cap escalation at CPI or a fixed percentage |
| No API or "API available at additional cost" | Your data is trapped unless you pay more | Require API access as part of the base subscription |
| Vendor may modify terms unilaterally | The contract you signed isn't the contract you'll have next year | Require mutual agreement for term changes |
| Indemnification is one-sided (municipality indemnifies vendor) | The municipality bears legal risk for the vendor's product | Require mutual indemnification |

### Terms That Are Reasonable

- Annual price adjustments tied to a published index such as CPI, with a cap
- Vendor retains IP in the software platform itself (not in your data or configurations)
- Uptime SLAs with defined remedies for failures
- Defined support response times
- Reasonable limitation of liability (typically capped at contract value)

## Software Alternatives: Replacement Tiers

Every municipal software category falls into one of four tiers based on the current state of open-source alternatives:

### Tier 1 — Deploy and Configure
Mature open-source project exists. Needs municipal-specific configuration, compliance setup, and deployment guidance — but the core software works.

**What this means for the user**: You can realistically replace the vendor with an open-source alternative. The work is configuration and deployment, not software development. A technically capable IT generalist with good documentation can do this.

### Tier 2 — Municipal Wrapper Needed
Open-source building blocks exist but nobody has assembled them into a municipal-ready solution. Requires building the government-specific layer on top of existing tools.

**What this means for the user**: Replacement is feasible but requires development work — either a developer on staff, a contractor, or a community effort. This is a project, not a configuration task. Consider whether the vendor cost justifies the build effort.

### Tier 3 — Build from Scratch
No viable open-source starting point. The entire application would need to be purpose-built.

**What this means for the user**: This is a significant software development project. Unless your municipality has unusual technical capacity or this is a strategic priority, the vendor is probably the right answer for now. Watch for community efforts that may change this.

### Tier 4 — Keep the Vendor
The domain is too specialized, too compliance-heavy, or too deeply integrated for self-hosting to make sense. The vendor genuinely earns their fee here.

**What this means for the user**: This is not a good candidate for replacement. Focus negotiation on data ownership, portability provisions, and favorable contract terms. The lock-in and contract-term sections above are more relevant than replacement.

## Software Alternatives: Categories

The vendor and project names below are examples of each category as of this skill's writing. Products are acquired, renamed and abandoned; confirm a project is still maintained before recommending it as a starting point.

### Website / CMS
**Tier: 1 — Deploy and Configure**

**Current vendor landscape**: CivicPlus, Granicus (govAccess), Civic CMS, ProudCity

**Open-source alternatives**:
- **WordPress** — Very widely used. Extremely mature ecosystem. Multiple government-specific themes available. Largest plugin ecosystem of any CMS.
- **Drupal** — More complex than WordPress but more flexible. Australia's GovCMS is Drupal-based. Strong accessibility features. Better for complex site architectures.

**What the vendor adds (and what you'd need to configure yourself)**:
- ADA/WCAG 2.1 AA accessibility compliance — achievable with accessibility-focused themes and plugins, but requires deliberate configuration and testing
- Government-specific templates (meeting calendars, department pages, staff directories, news/alerts)
- Integrated agenda posting and document management
- Emergency alert integration
- Multi-language support

**Municipal configuration needed**:
- Accessibility-compliant theme selection and testing
- Meeting calendar integration
- Agenda packet archive page
- FOIA request portal / online form
- ADA compliance audit (automated + manual)
- SSL, security hardening, backup schedule
- Staff training on content management

**Deployment complexity**: Low-Medium. WordPress hosting is a commodity service. The real work is accessibility compliance and initial content migration.

**Recommended starting approach**: Managed WordPress hosting (WP Engine, Pantheon, or similar) + government accessibility theme + content migration from current site.

---

### Document Management / Records
**Tier: 1 — Deploy and Configure**

**Current vendor landscape**: Laserfiche, DocuWare, OpenText, Hyland OnBase

**Open-source alternatives**:
- **Paperless-ngx** — Modern, actively maintained document management. Excellent OCR, tagging, search. Large community. Self-hosted.
- **Alfresco Community Edition** — Enterprise-grade document management. More complex but more capable. Workflow engine included.

**What the vendor adds**:
- Records retention schedule automation (destroy-after-X-years by document type)
- FOIA response workflow integration
- Closed session document handling with restricted access
- Audit trail for compliance
- State-specific records retention rules pre-configured

**Municipal configuration needed**:
- Records retention schedule setup (from state reference or municipal records policy)
- Access control for sensitive documents (closed session materials, personnel files)
- FOIA tag/category for responsive record identification
- Backup and disaster recovery plan
- Integration with email archiving

**Deployment complexity**: Medium. The software is straightforward; the records management policies require attention.

**Recommended starting approach**: Paperless-ngx on a local server or VM. Start with one department as a pilot before municipality-wide rollout.

---

### GIS / Mapping
**Tier: 2 — Municipal Wrapper Needed**

**Current vendor landscape**: Esri (ArcGIS), Mapbox (via integrators)

**Open-source alternatives**:
- **PostGIS** — PostgreSQL extension for spatial data. Industry standard for open-source GIS data management.
- **QGIS** — Desktop GIS application. Full-featured alternative to ArcGIS Desktop.
- **GeoServer** or **MapServer** — Serve map data as web services.
- **MapLibre** / **OpenLayers** / **Leaflet** — Client-side web mapping libraries.

**What the vendor adds**:
- Integrated platform (data management + analysis + web publishing in one)
- Municipal-specific data models (parcels, zoning, utilities, addresses)
- Public-facing map portal (ArcGIS Hub)
- Integration with county assessor and state GIS data
- Mobile field data collection
- Pre-built municipal workflows (permit tracking on map, 311 visualization)

**Municipal wrapper needed**:
- Municipal parcel/zoning data model on PostGIS
- Public-facing web map portal (Leaflet or MapLibre + GeoServer)
- Integration with county GIS data feeds
- Staff-facing analysis tools

**Deployment complexity**: Medium-High. Requires GIS knowledge for initial setup. Many regional planning agencies provide technical assistance.

**Why this is Tier 2, not Tier 1**: The individual tools are mature and production-ready. But assembling them into a cohesive municipal GIS platform with a public-facing portal requires integration work that nobody has packaged as a turnkey solution.

---

### Constituent Services / 311 / CRM
**Tier: 2 — Municipal Wrapper Needed**

**Current vendor landscape**: CivicPlus (RequestTracker), SeeClickFix, PublicStuff, QAlert

**Open-source alternatives**:
- **Zammad** — Modern helpdesk/ticketing with email, phone, chat integration. Could be adapted for constituent services.
- **osTicket** — Simple, mature ticketing system. Lower complexity than Zammad.
- **ERPNext** — Open-source ERP with CRM module. Overkill for pure 311 but capable.

**What the vendor adds**:
- Public-facing intake portal (web + mobile app)
- Routing to departments based on request type
- GIS integration (pin requests on a map, route by geographic area)
- Status tracking and notifications to constituents
- Reporting dashboard for management
- Integration with municipal website

**Municipal wrapper needed**:
- Public intake form (web-based, mobile-responsive)
- Department routing rules
- Status notification system (email/SMS)
- Simple reporting dashboard
- Integration with municipal website and GIS

**Deployment complexity**: Medium. The core ticketing functionality exists; the public-facing portal and department routing are the municipal-specific parts.

---

### Agenda Management / Legislation Tracking
**Tier: 3 — Build from Scratch**

**Current vendor landscape**: Legistar (Granicus), PrimeGov, Municode Meetings, BoardDocs

**Open-source alternatives**: Essentially none that are production-ready.
- **Open Civic Data** — A data specification for legislative data, not deployable software.
- Research and civic-tech projects in this space have come and gone; none is a deployable, supported agenda management system. Check current status before citing one.

**What the vendor provides (and why it's hard to replicate)**:
- Full legislation lifecycle management (introduction → committee → hearing → vote → codification)
- Agenda packet assembly and publishing
- Voting record tracking
- Public meeting calendar with legal notice compliance
- Document versioning (ordinance amendments through readings)
- Integration with code publisher (Legistar → Municode)
- Public-facing legislative search
- Roll call vote recording

**Why this is Tier 3**: The workflow is genuinely complex — it tracks legislation through a multi-step process with legal requirements at each stage (notice periods, hearing requirements, reading requirements). No open-source project has implemented the full workflow.

**Future opportunity**: This is a high-value category where a well-executed open-source alternative could serve thousands of municipalities. CivicWork's municipal-pipeline project addresses part of this (code search and publishing). A full agenda management system is a significant but high-impact project.

---

### Permitting / Licensing / Code Enforcement
**Tier: 3 — Build from Scratch**

**Current vendor landscape**: Tyler Technologies (EnerGov), Accela, CityView, ViewPoint

**Open-source alternatives**: None production-ready for municipal permitting.

**What the vendor provides**:
- Permit application intake (public portal)
- Workflow routing (application → plan review → inspection → approval)
- Fee calculation and payment processing
- Inspector mobile app (field inspections)
- Code enforcement case management
- Integration with GIS (parcel-based)
- State building code compliance checklists
- License renewal tracking

**Why this is Tier 3**: Permitting workflows are deeply configurable per municipality (each has different permit types, review steps, fee schedules, and inspection requirements). The vendor earns their fee by providing a configurable workflow engine, not just software.

---

### Meeting Video / Streaming
**Tier: 1 — Deploy and Configure**

**Current vendor landscape**: Granicus (streaming + archive), Swagit, Cablecast

**Open-source alternatives**:
- **OBS Studio** — Free, professional-grade recording and streaming software.
- **YouTube Live** — Free streaming with automatic archiving and public access.
- **PeerTube** — Self-hosted video platform (if you want to avoid YouTube dependency).

**What the vendor adds**:
- Agenda-indexed video (click an agenda item, jump to that point in the video)
- Closed captioning
- Archival with searchable transcripts
- Integration with cable access channels
- Multi-camera switching

**Municipal configuration needed**:
- Camera setup (one fixed camera is sufficient for most small councils)
- OBS configured for streaming to YouTube
- YouTube channel setup with meeting playlist structure
- Closed captioning (YouTube auto-captions are adequate; professional captioning is better for ADA)
- Link from municipal website to YouTube archive

**Deployment complexity**: Low. A camera, a computer running OBS, and a YouTube account. The agenda-indexed video feature is the main thing you lose — weigh that against your current contract cost and staff capacity.

---

### Financial / ERP Systems
**Tier: 4 — Keep the Vendor**

**Current vendor landscape**: Tyler Technologies (Munis, Incode), BS&A Software, Caselle, Springbrook (Accela)

**Why this is Tier 4**:
- GASB fund accounting is a specialized domain with strict compliance requirements
- State-specific reporting formats (Annual Financial Report, tax levy calculations)
- Payroll integration with state and local pension systems
- Utility billing with complex rate structures
- Bank reconciliation, accounts payable/receivable
- Annual audit support and auditor access
- The consequences of financial system errors are severe (missed payroll, incorrect tax bills, audit findings)

**No credible open-source alternative exists** for municipal fund accounting. The closest general-purpose tools (ERPNext, Odoo) lack GASB compliance, fund accounting structure, and government-specific reporting.

**Recommended approach**: Focus contract negotiation on data ownership, export capabilities, and API access. Ensure the municipality can extract its financial data in standard formats. Negotiate favorable renewal terms. This is a category where the vendor genuinely earns their fee.

---

### Pension Administration
**Tier: 4 — Keep the Vendor**

This is administered by the pension fund or pension board, not typically a municipal vendor choice. Not a replacement candidate.

---

### Code Publishing
**Tier: 2 — Municipal Wrapper Needed**

**Current vendor landscape**: Municode (CivicPlus), American Legal Publishing, General Code (ICC)

**Open-source alternatives**:
- **CivicWork Municipal Pipeline** — Crawler, search, and export tools for municipal code data. Currently handles Municode-hosted codes. Open source.
- **State-decoded** — Open-source project for parsing and publishing legal codes. Inactive but architecturally relevant.

**What the vendor adds**:
- Professional codification (integrating new ordinances into the code structure)
- Legal accuracy verification (cross-reference checking, conflict detection)
- Hosted, searchable, mobile-responsive public code website
- Supplementation scheduling (regular updates as ordinances pass)
- Print publication (still required in some jurisdictions)

**Municipal wrapper needed**:
- Automated codification workflow (ordinance → integration → publication)
- Public-facing searchable code website
- Version history and track-changes
- Cross-reference linking

**Note**: CivicWork's municipal-pipeline already provides the data layer (crawler, FTS search, export). A full code publishing replacement would build on this foundation.

---

## Using the Alternatives Knowledge

When `vendor-evaluate` identifies the software category of the vendor being evaluated, this skill supplies the tier for that category, example open-source alternatives, the municipal-specific configuration a replacement would need, deployment complexity, and what is gained and lost by replacing the vendor.

When a user asks about alternatives for a category with no contract in hand: identify the category, give the tier and the reasoning, outline the starting approach for Tier 1 or 2, and for Tier 3 or 4 explain why and turn to contract negotiation instead.

### Key Principles

- **Honesty over advocacy**: Not everything should be replaced. Credibility depends on telling users when the vendor is the right answer.
- **Capacity-calibrated**: Recommendations must match the municipality's actual IT staffing from `municipal.local.md`. A replacement that requires a DevOps team is not realistic for a city with one IT generalist.
- **Plain language**: The user is a city manager or council member, not a developer. "Set up a PostgreSQL database with PostGIS extensions" means nothing. "Install mapping software on a server" is better.
- **Start small**: Always recommend a pilot before full migration. One department, one workflow, one use case — prove it works before committing.
- **Vendor respect**: Vendors provide real value. The goal is not to demonize vendors but to make the costs, tradeoffs, and alternatives legible so municipalities can make informed decisions.

## Using Connected Tools

Use `municipal-code` to look up procurement-related code provisions. See the `municipal-code-analysis` skill for the full MunicipalMCP tool reference.

**Common search patterns for vendor and procurement analysis** (use `search_municipal_codes` with these queries):
- Procurement thresholds: `"purchasing"`, `"procurement"`, `"competitive bidding"`, `"bid threshold"`
- Contract approval: `"contract approval"`, `"council approval"`, `"city manager authority"`
- Technology and IT: `"information technology"`, `"technology services"`, `"software"`
- Data and records: `"data ownership"`, `"public records"`, `"electronic records"`
- Professional services: `"professional services"`, `"consulting"`, `"sole source"`

**Workflow tip**: Procurement thresholds and approval requirements are often in the Administration or Finance title. Use `titles_only=true` to locate them.

Use web search to research vendors: product capabilities, published pricing, client base, and recent news about acquisitions or product changes. Tag what you find with the page and retrieval date. If web research is unavailable, say the vendor's current state was not checked.

If the municipality uses CivicAide and the connection is available, its record can show what the city and peer cities have printed about a vendor (packets, payments, votes). See `civicaide-mcp`; nothing here depends on it.

When connected tools are unavailable or unauthenticated, work from uploaded contract documents and web search. Do not imply prior contracts, procurement documents, or historical approvals were reviewed unless they were actually retrieved.

**Optional and planned connectors** (plugin works without these):
- `document-management` (optional/configured when authenticated) — prior contracts and procurement documents
- `agenda-management` (planned; not yet implemented in this plugin) — historical contract approvals

## Municipal Configuration

Check `municipal.local.md` for:
- Contract authority thresholds
- Procurement ordinance requirements
- Current technology contracts
- IT staffing and capacity
- Budget context for technology spending
- Policy priorities related to technology, transparency, or digital services

## Related Skills

- `vendor-evaluate` - the workflow that applies this skill to a specific contract
- `vendor-renewal-watcher` - watches renewal windows, notice deadlines and escalation terms
- `peer-comparison` - how peer cities bought the same product or capability
- `public-finance` - contract cost analysis, budget impact, fiscal thresholds
- `policy-evaluation` - evaluation criteria, decision matrices, stakeholder analysis for procurement decisions
- `municipal-code-analysis` - procurement ordinance interpretation, contract approval requirements, purchasing authority
- `open-meetings-foia` - public-records questions raised by vendor-held data

## Key Questions for Vendor Assessment

1. What are you actually paying for? (Decompose the deliverable)
2. How much of this is commodity technology?
3. What does the vendor add beyond the commodity capability?
4. Can you get your data out? In what format?
5. What happens to your data if the contract ends?
6. Is the system locked to a single AI model?
7. How quickly does the vendor ship improvements available in the underlying technology?
8. What would it cost to build this with open-source tools?
9. Does your staff have (or could they develop) the capacity to maintain an alternative?
10. What are the switching costs if you decide to leave?
