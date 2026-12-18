# Weekly MCP Competitive Update – December 11, 2026 to December 18, 2026

**To:** mjan@stibosystems.com
**Subject:** Weekly MCP Competitive Update – December 11, 2026 to December 18, 2026

Hi Mark,

Here is this week's concise MCP competitive intelligence update.

## 1. Executive Summary

- Reltio pushed **2026.2.3.0 to production (Dec 18)**, adding **agent plans for custom agents**, the ability to **stop a running agent mid-execution without losing results**, **bulk AI-assisted review of job records in long-running tasks**, and **knowledge-base search inside the Data Explorer agent** — further sharpening Reltio's "built on MCP" autonomous-agent control plane.
- Pimcore **Platform 2026.4 formally shipped (GitHub Dec 15, launch blog Dec 16)**, confirming the Pimcore Agent GA, MCP over OAuth 2.0 with service users, and 3-year LTS designation that were pre-reported last week via press coverage.
- Informatica delivered its **Dec 15 Tech Tuesday "Context and Trust in Action"**, formally introducing the new **IDMC AI Agent Engineering service** and demoing CDGC MCPs (Metadata Search, Catalog Discovery, Curation) + a **CLAIRE Data Quality MCP** that AI-generates data quality rules inside Claude Desktop.
- SAP executives publicly confirmed the **SAP MDG + SAP Reltio complementary MDM architecture inside SAP BDC** in two primary sources this week (Dec 15 The New Stack with Irfan Khan and Dominik Metzger; Dec 18 SAP Community Japan advent blog) — the clearest external framing yet of why SAP bought Reltio.
- Akeneo accelerated its governance-first 2027 content cadence with **four new publications (Dec 11, Dec 17, Dec 17, Dec 18)** — including a formal "B2A commerce" framing and a Product Data Readiness Scorecard — positioning governed product data as the prerequisite for agentic commerce.

## 2. Key Updates This Week

### Reltio — New
**Summary:** Reltio 2026.2.3.0 reached production Dec 18, 2026 (DEV/TEST Dec 11). Four autonomous-agent additions: (1) **Agent plans for custom agents** — the Builder Assistant now generates a visible, step-by-step execution plan from an agent's instructions, tools and capabilities, which a user can review, refine in natural language, and lock in to improve accuracy, latency and cost. (2) **Stop running agents mid-execution** without losing completed results; the Execution Details card shows record counts at stop time and remaining records stay in Pending. (3) **Bulk review of job records in automated long-running tasks** — select multiple Needs-Review or Processing-Failed records from a completed job, converse with an AI agent to propose a resolution plan, approve it, and a child job applies the changes only to those selected records. (4) **Knowledge-base search inside the Data Explorer agent** — the embedded in-Hub assistant can now ground its answers in Unstructured augmentation knowledge bases (contracts, policies, documents) alongside structured profiles, with inline source citations.
**Why it matters:** Reltio is systematically closing the "operate at scale" gap on top of its MCP-based autonomous agents — plans add explainability, stop-mid-run adds credit safety, bulk review turns the review queue into an agent workflow, and knowledge-base search extends the Hub-embedded agent across structured and unstructured data in one conversation.
**Source:**
- [2026.2 bi-weekly Release Notes — 2026.2.3.0 RN, 18-Dec-2026 (Reltio docs)](https://docs.reltio.com/en/reltio/release-notes-at-a-glance/2026.2-release-notes/2026.2-bi-weekly-release-notes-rn)
- [Bulk review job records (Reltio docs, updated Dec 11, 2026)](https://docs.reltio.com/en/products/autonomous-agents/autonomous-agents-overview/automated-long-running-tasks/bulk-review-job-records)

### Pimcore — Updated
**Summary:** Pimcore Platform Version 2026.4 was formally released on GitHub Dec 15, 2026 (v2026.4.0 tag) with the Dec 16 launch blog "AI at the Core, Power for Business Users, Built for the Long Term" by Product Manager Patrick Heigl. Confirms what pre-release coverage flagged last week: **Pimcore Agent GA in Enterprise** (natural-language work over product/asset/master data and configuration, always scoped to the signed-in user's permissions, with proposals routed through Change Control); **MCP interoperability** via three streams — Datahub Simple REST MCP (read-only, field-level restriction), custom MCP servers, and the Pimcore Agent itself using the same internal MCP tools; **OAuth-authenticated access** from Claude, Copilot, ChatGPT and other assistants with dedicated **service users** (`serviceuser` type with `datahub:read` scope, `client_credentials` grant, per-configuration allow-list). 2026.4 is also designated an **LTS release with 3 years of extended support** (Enterprise + Enterprise PaaS). The Dec 15 GitHub tag also folds in the GHSA-jj2j-6288-h853 thumbnail path fix plus WebDAV and template-sandbox hardening.
**Why it matters:** Pimcore now has a complete, documented, open-standard MCP posture end-to-end (identity type, OAuth scope, field-level restriction, HITL, LTS) that enterprise buyers can evaluate against hosted MCPs from Informatica, Reltio and Syndigo.
**Source:**
- [Pimcore Platform Version 2026.4: AI at the Core, Power for Business Users, Built for the Long Term (Pimcore blog, Dec 16, 2026)](https://pimcore.com/en/resources/blog/pimcore-platform-version-2026-4)
- [v2026.4.0 release tag (GitHub, Dec 15, 2026)](https://github.com/pimcore/pimcore/releases/tag/v2026.4.0)
- [Datahub Simple REST — MCP Server Integration (Pimcore docs)](https://docs.pimcore.com/platform/next/Datahub_Simple_Rest/MCP_Server/)
- [Service Users (Pimcore docs)](https://docs.pimcore.com/platform/next/Studio_Backend/Installation_and_Configuration/Service_Users/)

### Informatica — Updated
**Summary:** Dec 15, 2026 Tech Tuesday "Context and Trust in Action: A Deep Dive into Governance & Data Quality MCPs" delivered (Khadarvali Shaik, Paul Urban, Vivek Singh). Formally introduces the **AI Agent Engineering service in IDMC** and walks through the CDGC MCPs — **Metadata Search** (fast asset lookups), **Catalog Discovery** (filtered complete catalog searches), **Curation** (enriches assets with glossary terms, classifications, business metadata) — plus the **CLAIRE Data Quality MCP**, all connected to Claude Desktop. Live demos: configure and connect Informatica MCPs in Claude Desktop; trace any attribute/glossary term/table/column through lineage, transformations, reports, glossary, owners and related assets; check an asset's data quality score and **have the LLM generate a Data Quality rule for it**. Companion piece to the Dec 1 "Context and Trust in Any UI" session (Snowflake Cortex Code, Databricks Genie, Claude Desktop).
**Why it matters:** First time Informatica names an "AI Agent Engineering" service as the IDMC home for its MCP catalog, and the DQ-rule-generation demo is the strongest "MCP writes back into the catalog" story Informatica has publicly shown. Reinforces the Dec 1 "MCP as context in the native UI" thesis with a governance- and DQ-specific second episode.
**Source:**
- [Context and Trust in Action: A Deep Dive into Governance & Data Quality MCPs (Informatica Success)](https://success.informatica.com/explore/tt-webinars/context-and-trust-in-action--a-deep-dive-into-governance---data-.html)
- [Tech Tuesdays Webinar — on-demand recording (ON24)](https://event.on24.com/wcc/r/5561893/A81CCB0F1C64FB781B1C55804C0317FE)

### SAP MDG — Updated
**Summary:** Two primary sources this week formalise the SAP MDG + SAP Reltio complementary MDM architecture inside SAP BDC. (1) **Dec 15 The New Stack** piece by Frederic Lardinois ("It's never just SAP") quotes SAP president of Industry AI Dominik Metzger and SAP data & AI leader Irfan Khan explaining that **"SAP's own Master Data Governance tool only ever handled this for its core ERP system … That's a big reason SAP bought Reltio"**, and confirming Reltio is "now generally available in Business Data Cloud, where it reconciles records across SAP and third-party systems." (2) **Dec 18 SAP Community Japan advent blog** (Advent Calendar 2026) lays out the same architecture end-to-end: MDG = **central governance at the data source** (S/4HANA), Reltio = **cross-source data unification plus data quality & profiling**, both reachable inside SAP BDC with capacity-unit-based procurement, and SAP Reltio integrated data-product capabilities on track for **Q1 2027 GA**. No MCP 2026-07-28 statement.
**Why it matters:** This is the most explicit public positioning yet of why SAP bought Reltio (non-SAP + cross-source), sold directly by SAP executives rather than Reltio marketing — important framing for how SAP's MCP-governed MDM story will land at NRF 2027.
**Source:**
- ["It's never just SAP": what SAP's own executives really think about AI agent context (The New Stack, Dec 15, 2026)](https://thenewstack.io/sap-agents-business-context/)
- [SAPのマスタデータ管理戦略の進化; SAP Reltioが実現する新たな価値 (SAP Community, Dec 18, 2026)](https://community.sap.com/t5/technology-blog-posts-by-sap/sap%E3%81%AE%E3%83%9E%E3%82%B9%E3%82%BF%E3%83%87%E3%83%BC%E3%82%BF%E7%AE%A1%E7%90%86%E6%88%A6%E7%95%A5%E3%81%AE%E9%80%B2%E5%8C%96-sap-reltio%E3%81%8C%E5%AE%9F%E7%8F%BE%E3%81%99%E3%82%8B%E6%96%B0%E3%81%9F%E3%81%AA%E4%BE%A1%E5%80%A4/ba-p/14544528)

### Akeneo — Updated
**Summary:** Four net-new publications continue the governance-first 2027 narrative. (1) **Dec 11 blog "Before You Buy Another AI Tool: 7 Questions Commerce IT Should Ask"** — anchor question is "Can it show us who changed what, and why?", formalising decision lineage as the evaluation criterion for AI tools; cites Anthropic's "harness" framing (permissions + memory + guardrails + orchestration + trusted data) as the discipline commerce IT has already built into ERP/PIM/DAM. (2) **Dec 17 blog "B2A: When Your First Buyer Is an AI Agent"** — introduces "B2A" (business-to-agent commerce) as the new category: products now have two buyer types (humans and agents), agents read structured product data and commercial terms (specs, prices, stock, delivery, returns) and skip the hero image, and 85% of October 2026 observed AI-agent requests went to product/search pages. (3) **Dec 17 Journal du Net op-ed by Romain Fouache (Akeneo)** on agentic commerce rewriting the rules — same thesis in French-language trade press. (4) **Dec 18 blog "The Product Data Readiness Scorecard"** — 5-dimension scorecard (coverage/accuracy/consistency/completeness/trust) ending with "AI output is checked against your rules and traced to an owner." MCP-adjacent throughout (Akeneo MCP Server is the mechanism but is not named in these posts).
**Why it matters:** Akeneo is the most prolific tracked vendor on the governance-and-accountability thesis — four publications in one week — and is now explicitly defining a new category ("B2A") positioned to make governed product data the entry ticket for agentic commerce. Direct competitive pressure on Stibo's "trusted data for agents" narrative in Europe.
**Source:**
- [Before You Buy Another AI Tool: 7 Questions Commerce IT Should Ask (Akeneo blog, Dec 11, 2026)](https://www.akeneo.com/blog/before-you-buy-another-ai-tool-7-questions-commerce-it-should-ask/)
- [B2A: When Your First Buyer Is an AI Agent (Akeneo blog, Dec 17, 2026)](https://www.akeneo.com/blog/b2a-commerce-ai-agents/)
- [Achats en ligne: le commerce agentique réécrit les règles du jeu (Journal du Net, Dec 17, 2026)](https://www.journaldunet.com/retail/1560381-achats-en-ligne-le-commerce-agentique-reecrit-les-regles-du-jeu-a-marche-forcee/)
- [The Product Data Readiness Scorecard (Akeneo blog, Dec 18, 2026)](https://www.akeneo.com/blog/product-data-readiness-scorecard/)

### Salsify — Updated
**Summary:** Two webinars delivered Dec 15, 2026. (1) **"Prep for 2027: Using 2026 Features to Supercharge Next Year's Growth"** (Claudia Pereira + Randy Clough, 11 AM ET) — live demo of the advanced PXM Agent, automated workflows and AEO-optimized sites; year-end summary of what shipped on the Salsify platform in 2026. (2) **"Kerry's Journey: How Accurate Product Data Becomes a Path to Purchase for Every Channel"** (12 PM ET) with Liam Bucher (Kerry), Ken Fuller (ChannelSight) and Lauren Livak Gilbert (Digital Shelf Institute) — case study on the Salsify–ChannelSight integration for seamless catalog publishing, paid-media optimisation and agentic-search readiness, with coverage of Salsify Intelligence Suite and FAQ/use-case generation.
**Why it matters:** No new MCP-specific product announcement, but both sessions keep PXM Agent + AEO + agentic-shelf positioning in front of brand buyers heading into 2027 planning. MCP-adjacent framing; MCP is not explicitly named in either session description.
**Source:**
- [Prep for 2027: Using 2026 Features to Supercharge Next Year's Growth (Salsify webinar)](https://www.salsify.com/resources/webinar/prep-for-2027-salsify-year-end-recap)
- [Kerry's Journey: How Accurate Product Data Becomes a Path to Purchase for Every Channel (Salsify webinar)](https://www.salsify.com/resources/webinar/kerrys-journey-how-accurate-product-data-becomes-a-path-to-purchase-for-every-channel)

## 3. Notable Patterns

- **Reltio and Pimcore are converging on the same "agent plan + HITL + stop/rollback" control model**, independently landing within one week of each other (Reltio agent plans + stop-mid-run Dec 18; Pimcore Agent GA with Change Control proposals + Service User Dec 15–16). The governed-write control plane is becoming a shared blueprint, not a differentiator.
- **"MCP writes back into the catalog/graph" is the next frontier.** Informatica's Dec 15 demo of LLM-generated Data Quality rules via CLAIRE DQ MCP and Reltio's bulk AI-driven resolution of Needs-Review records both treat the MCP as a two-way surface that updates governed metadata, not just reads from it.
- **SAP's MDG + Reltio co-existence narrative is now being carried by SAP's own executives and SAP Community authors** (The New Stack Dec 15; SAP Community Japan Dec 18), not just by Reltio marketing — meaningfully strengthens the "two complementary MDM components in BDC" message heading into Q1 2027 GA.

## 4. No Relevant Updates

- **Profisee** — No formal Profisee Anywhere GA press release in search results this week; Nov 18 Microsoft Ignite announcement still names "generally available December 2026," but no new primary content published Dec 11–18.
- **Inriver** — Dec 5–6 and Dec 12–13 incremental community release notes (Print & Publish, Syndicate HTTP output, Shopify Adapter, Inspire Agent parallel-job throughput) do not materially change the MCP posture that landed with the Dec 2 Winter 2026 release.
- **Syndigo** — No new primary blog, press release, or product-page update Dec 10–18; Dec 9 "Frontier Commerce strategy for 2027" remains the latest post and was already reported last week.

## 5. Suggested Follow-Up

- Evaluate whether Stibo's autonomous-agent roadmap should match **Reltio's new "agent plan" explainability primitive** (visible execution steps + natural-language plan refinement) as a differentiator in NRF 2027 buyer questions on agent trust.
- Benchmark Stibo's MCP governance docs against **Pimcore 2026.4's now-public Service User + `datahub:read` OAuth scope + per-configuration allow-list model** — Pimcore has moved the open-core enterprise reference point for machine identities on MCP.
- Consider mirroring **Akeneo's "B2A commerce" category framing** or explicitly countering it, given that Akeneo is publishing a new governance/agentic-commerce thought-leadership piece almost every two days and is positioning governed product data as the entry ticket.
