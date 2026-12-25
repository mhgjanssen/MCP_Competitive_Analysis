# Weekly MCP Competitive Update – December 18, 2026 to December 25, 2026

**To:** mjan@stibosystems.com
**Subject:** Weekly MCP Competitive Update – December 18, 2026 to December 25, 2026

---

Hi Mark,

Here is this week's concise MCP competitive intelligence update.

## 1. Executive Summary

- **Profisee** opened an explicit **"semantic layer for AI"** narrative with CDO Malcolm Hawker's five-layer model (definitions → thesaurus → taxonomy → ontology → knowledge graph) sitting on top of governed master data — the clearest MCP-adjacent context architecture Profisee has published to date, paired with a Data Hero Summit poll showing only 17% of attendees have agentic AI in production.
- **Reltio** published a hands-on "manage Reltio configurations like code" guide for the Reltio IDE in VS Code and Cursor, showing the AI agent authoring entity types, match rules, LCAs and workflows from Reltio-specific playbooks and reference models, with Git versioning and a mandatory human review step before anything reaches the tenant.
- **Salsify** issued its first public confirmation (Dec 16 customer blog) that **outbound MCP integration** — "connect your Salsify data and agents to the other AI tools your team uses" — ships in early 2027 alongside multi-agent orchestration, brand knowledge, Angie personalisation and AutoFix.
- **BARC analysts** formalised the **SAP MDG + Reltio co-existence architecture inside SAP BDC** as the reference view, with SAP AI Agent Hub named as the central entry point for discovering, verifying and governing agents, MCP servers and LLMs — moving the message from SAP marketing into independent analyst commentary.
- MCP-governance momentum this week is **vendor-authored rather than shipped product**: Profisee adds the semantic layer, Reltio adds a developer control plane, Salsify previews outbound MCP, SAP's architecture is externally endorsed. The story heading into NRF 2027 is now "what does each vendor's MCP *context* look like," not "do they have MCP."

## 2. Key Updates This Week

### Company: Reltio
**Status:** New

**Summary:** Dec 22, 2026 Reltio Community blog by Snehil Kamal, "Manage Reltio Configurations like Code: A Practical Guide to the Reltio IDE." Formally documents the Reltio IDE extension for VS Code and Cursor as the place where Reltio configurations (entity types, attributes, match rules, lifecycle actions, workflows, RDM) are authored, versioned in Git, reviewed and deployed. Explicit AI-agent behaviour: the Reltio IDE does not host a model; it supplies the AI agent in the editor (Cursor or Copilot) with Reltio-specific playbooks and reference models so a prompt like "Create an Employee entity type with the relevant attributes and a reference attribute to Organization" produces the entity type, attributes, reference attribute and relation type as proposals in local files. The guide also calls out a human-in-the-loop review step before deployment, per-workspace customisable playbooks, and an instruction to keep secrets out of the chat. The Dec 19 ai-news.cz writeup of Microsoft Ignite session ODSP2207 ("Give AI agents data they can trust") delivered by Reltio's Guhan Sivaji adds a public Ignite-floor framing of Reltio's intelligent data graph + autonomous MDM agents + MCP server as the remedy for fragmented master data under agents.

**Why it matters:** Positions the Reltio IDE as a competitive **developer-side MCP surface** that converts governed MDM configuration into an agentic-coding workflow — parallel to Informatica's Kiro preview and Inriver's three new developer MCP servers, but rooted in Reltio's own configuration model.

**Source:**
- [Manage Reltio Configurations like Code: A Practical Guide to the Reltio IDE (Reltio Community, Dec 22, 2026)](https://community.reltio.com/blogs/snehil-kamal/2026/12/22/manage-reltio-configurations-like-code-a-practical-guide-to-the-reltio-ide)
- [ODSP2207: Give AI agents data they can trust — Ignite 2026 session (AI News CZ, Dec 19, 2026)](https://www.ai-news.cz/en/ignite/odsp2207/)

### Company: Profisee
**Status:** New

**Summary:** Two net-new long-form blog posts. (1) **Dec 18, 2026 — CDO Malcolm Hawker: "The Semantic Layer for AI: Why Truth Still Needs Meaning."** First time Profisee publicly articulates a formal **five-layer semantic model** — (1) Definitions, (2) Thesaurus, (3) Taxonomy, (4) Ontology, (5) Knowledge Graph — sitting on top of master-data golden records and feeding AI agents through retrieval-augmented generation. Explicit stance: "Reliable agent output depends on trusted master data and on clear definitions and relationships, and neither works alone." Cites Anthropic's own analytics internals (95% of business-analytics queries automated at ~95% accuracy) to argue that truth + meaning together close the "plausible but wrong" gap. Guidance is to scope each layer to one use case and expand only as it proves itself. (2) **Dec 22, 2026 — Benjamin Bourgeois: "The AI Adoption Gap: What 92 Data Hero Summit Attendees Told Us."** Live-poll data from the 2026 Data Hero Summit — 60% of attendees are at copilot/chatbot stage, 17% have agentic AI in production, top blocker is business alignment and sponsorship (36%), data quality + governance combined reach 51%. Frames the difference between copilots (human reviews every answer) and agents (which act, so trusted master data becomes a funding prerequisite). MCP-adjacent throughout; MCP server is already in Profisee's platform story but is not re-named in either post.

**Why it matters:** Profisee is now positioning **semantic layer + MDM as the joint foundation for agentic AI**, in the same narrative slot Informatica, SAP and Reltio are competing for with knowledge graphs, Ontology Manager and intelligent data graph. Strengthens Profisee's buyer-side case for NRF 2027 regardless of whether the long-awaited Profisee Anywhere formal GA press release lands before year-end.

**Source:**
- [The Semantic Layer for AI: Why Truth Still Needs Meaning (Profisee blog, Dec 18, 2026)](https://profisee.com/blog/semantic-layer-ai/)
- [The AI Adoption Gap: What 92 Data Hero Summit Attendees Told Us (Profisee blog, Dec 22, 2026)](https://profisee.com/blog/ai-adoption-gap/)

### Company: SAP MDG
**Status:** Updated

**Summary:** Dec 23, 2026 BARC analyst piece by Larissa Baier and Dr. Carsten Bange ("SAP TechEd 2026: Business Context and AI Strategy"). First substantial independent-analyst commentary on the SAP TechEd 2026 architecture, formally endorsing the **MDG + Reltio co-existence model** inside SAP BDC: SAP MDG addresses governance at the point of data creation (particularly S/4HANA), SAP Reltio complements it with cross-system consolidation and harmonisation and is intended both to consume and to produce data products, with Q1 2027 named as the planned GA date for SAP Reltio data-product capabilities. The piece names **SAP AI Agent Hub (now GA) as the "central entry point for discovering, verifying and governing agents, MCP servers and LLMs,"** confirming MCP as a first-class object inside SAP's governance plane. Three governance blocks are called out: Agent Gateway (third-party/SAP agents), SAP Enterprise AI Gateway (Q1 2027 GA) for centralised auth/policy/routing/monitoring/usage/audit, and separate SAP-RPT-2 / Knowledge Graph / BDC Ontology Manager components (also Q1 2027). No explicit MCP 2026-07-28 statement.

**Why it matters:** Independent analyst validation of SAP's MCP architecture is a meaningful credibility step — it moves the "MDG + Reltio in BDC" narrative out of SAP's own marketing and into the external buyer-advice channel ahead of Q1 2027 GA.

**Source:**
- [SAP TechEd 2026: Business Context and AI Strategy (BARC, Dec 23, 2026)](https://barc.com/sap-teched-2026-business-context-ai-strategy/)

### Company: Salsify
**Status:** Updated

**Summary:** Dec 16, 2026 Salsify customer blog by Lizzie Davey — "Salsify Product Updates: New AI Features, Smarter Syndication, and What's Coming in 2027." First public written confirmation of Salsify's **early-2027 MCP roadmap** as an outbound/connective capability: "MCP integration: Connect your Salsify data and agents to the other AI tools your team uses." Pairs it with (a) **multi-agent orchestration inside Salsify** ("Build a team of AI agents inside Salsify, each with its own job"), (b) **brand knowledge** (upload brand guidelines, tone of voice, values and shopper profiles that Agents, Angie and Intelligence Suite all follow), (c) **Angie personalisation + memory**, and (d) **AutoFix** for retailer-schema change detection. Companion 2026 metrics: ~6M Intelligence Suite tasks completed in 2026; Angie interactions grew 132% Q2→Q3; Angie now handles >90% of mapping. Angie AutoMap is live for all customers today.

**Why it matters:** Clarifies that Salsify's existing **inbound** MCP (customer agents reach Salsify data via `app.salsify.com/mcp`) will be joined by an **outbound** MCP posture in early 2027, closing a visible gap vs. Syndigo, Informatica, Reltio and Pimcore. Salsify also now explicitly names a multi-agent product direction, positioning it closer to Reltio Autonomous Agents and Pimcore Agent.

**Source:**
- [Salsify Product Updates: New AI Features, Smarter Syndication, and What's Coming in 2027 (Salsify customer blog, Dec 16, 2026)](https://www.salsify.com/customer-blog/whats-coming-in-2027)

### Company: Informatica
**Status:** Updated

**Summary:** Second trade-press wave for the Nov 30 AWS re:Invent announcements. Dec 22 **ERP Today** piece ("Informatica Expands AI Agents' Access to Governed Data on AWS") treats the AWS Quick plugin + expanded MCP servers (AgentCore, Agent Registry, Quick) + Kiro preview as the ERP-side story, and explicitly flags the open question of how a person's access rights carry through an MCP request — the first external critical read on Informatica's MCP identity model. Dec 22 **Dataquest India** ("Informatica launches India data delivery point on AWS to address data residency needs") frames the India POD GA around BFSI data-residency + MCP-governed agentic AI, naming "more than 20 MCP servers integrated with AWS through Amazon Bedrock AgentCore and AWS Quick." Companion social activity through the week (Dec 18 "93% of organisations plan to implement AI agents within two years" e-book; Dec 21 supply-chain-AI e-book; Dec 23 G2 Winter 2027 MDM Leader badges) keeps the "trusted data for agents" drumbeat. No new primary Informatica blog Dec 19–25.

**Why it matters:** External reviewer is starting to question how an MCP request carries a user's identity — a signal that NRF 2027 buyer questions will push harder on per-user authorisation than on protocol support, which strengthens the case for the Informatica Trust/Gov Gateway + identity integrations already documented.

**Source:**
- [Informatica Expands AI Agents' Access to Governed Data on AWS (ERP Today, Dec 22, 2026)](https://erp.today/informatica-expands-ai-agents-access-to-governed-data-on-aws/)
- [Informatica launches India data delivery point on AWS to address data residency needs (Dataquest India, Dec 22, 2026)](https://www.dqindia.com/data-and-ai/informatica-india-point-of-delivery-aws-data-residency-12920681)

## 3. Notable Patterns

- **"Semantic layer under the MCP" is becoming the shared vocabulary.** Profisee's Dec 18 five-layer model (definitions → thesaurus → taxonomy → ontology → knowledge graph) over MDM golden records now sits alongside Informatica's AI-Ready Data Intelligence scorecard, SAP's Knowledge Graph + BDC Ontology Manager, Reltio's intelligent data graph and Akeneo's Adaptive Data Model + harness — vendors are converging on "truth + meaning" rather than "MCP + MDM" as the next-level sell.
- **Developer-side MCP surfaces continue to proliferate.** Reltio's Dec 22 "configurations as code" guide for the Reltio IDE (Cursor + VS Code + Git + playbooks) joins Inriver's three new developer MCP servers (Knowledge Base / Remoting / IIF, Dec 2), Informatica's Kiro Agentic Data Engineering Plugin preview (Nov 30), and Pimcore's AI Guidepost — making MCP an IDE productivity surface for implementers in parallel with the end-user agent surface.
- **Analyst and trade-press validation is replacing vendor-side announcements as the week's center of gravity.** BARC on SAP (Dec 23), ERP Today on Informatica (Dec 22), DQ India on Informatica (Dec 22), AI News CZ on Reltio's Ignite session (Dec 19) — in a traditionally quiet holiday week, the MCP-governance story is now being carried by third parties rather than by vendor newsrooms.

## 4. No Relevant Updates

- **Akeneo** — French-language localisations of the Dec 11 and Dec 18 governance blogs (last-updated Dec 22 and Dec 23 respectively) only; no net-new English or thought-leadership content Dec 19–25.
- **Inriver** — Dec 19–20 release notes (published Dec 21; Language Roles assignable at Role level, extension-triggered permission refresh, workflow workspace-context fix, Excel export string-integrity fix) and Dec 12–13 Inspire Agent parallel-job throughput; both are incremental platform hygiene, not MCP/agent deltas on top of the Dec 2 Winter 2026 release.
- **Pimcore** — No new blog since Dec 16 "Platform Version 2026.4" launch post; 2026.4.1 still in-progress per the public changelog as of Dec 12 (3 security fixes + 1 Studio Backend security fix in progress). No Agent Bundle or MCP delta Dec 19–25.
- **Syndigo** — No new primary product/MCP content Dec 19–25; most recent post is Dec 16 "Where Product Data Breaks" (Syndigo 101 series).
- **Profisee Anywhere formal GA** — still no dedicated GA press release as of Dec 25; Nov 18 Microsoft Ignite statement of "generally available December 2026" remains the latest primary source.

## 5. Suggested Follow-Up

- Benchmark Stibo's **AI-ready-data narrative** against Profisee's new five-layer semantic model (Dec 18) — specifically whether Stibo's materials should name the sequence "definitions → thesaurus → taxonomy → ontology → knowledge graph" over governed master data, which Profisee has now anchored publicly.
- Evaluate whether Stibo should match **Reltio's "configurations as code" developer MCP posture** (Reltio IDE in Cursor + VS Code + Git + playbooks + reference models) or counter it with a different implementer story heading into NRF 2027.
- Track Salsify's **outbound MCP integration** closely from early January 2027 onward — this is the first commitment from a tracked vendor to let its own agents reach *out* to third-party AI tools through MCP, rather than only exposing data *into* MCP, and it will shape how competitive the "Stibo data in any agent" messaging needs to be by Q2 2027.

---

*Scope: Informatica, SAP MDG, Reltio, Profisee, Akeneo, Salsify, Inriver, Pimcore, Syndigo. Sources are publicly available; "MCP-adjacent" wording used when a source discusses AI agents, semantic access, or governed data access without explicitly naming MCP.*
