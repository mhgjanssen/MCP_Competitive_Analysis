# Weekly MCP Competitive Update – December 25, 2026 to January 1, 2027

**To:** mjan@stibosystems.com
**Subject:** Weekly MCP Competitive Update – December 25, 2026 to January 1, 2027

---

Hi Mark,

Here is this week's concise MCP competitive intelligence update. The week between Christmas and New Year was, as expected, a quiet one — most movement came from post-TechEd non-English trade-press pickup for SAP, a third-party Datawiza SAP MCP Server / Agent Gateway validating the SAP ecosystem before SAP's own Enterprise AI Gateway GA, and small platform-hygiene releases from Inriver and Pimcore. Profisee Anywhere's formal GA press release has still not shipped as of January 1.

## 1. Executive Summary

- **SAP MDG / BDC** gets its first wave of **non-English trade-press validation** of the SAP Enterprise AI Gateway + BDC Ontology Manager + SAP Reltio + Iceberg/Dremio architecture (Portal ERP France Dec 29, Portal ERP Germany Dec 30), plus a Dec 29 SAP Community deep-dive formalising the SAP Business AI Platform (BAIP) pattern with MCP + A2A as the interoperability standard for non-SAP systems and third-party agents.
- **Datawiza** launches a commercial **SAP MCP Server + Agent Gateway** (SAP Insider, Dec 29). Third-party MCP servers for SAP are now reaching the market **ahead of** SAP's own Enterprise AI Gateway Q1 2027 GA — a sign that the SAP MCP ecosystem is forming without waiting for SAP's control plane.
- **Profisee Anywhere** formal GA press release **still has not shipped** as of January 1, 2027. The Nov 18 Microsoft Ignite statement of "generally available December 2026" remains the latest primary source; Profisee's news page confirms it.
- **Inriver** Dec 26–27 release (published Dec 29) retires the **Linear Workflow Builder** in favour of the Visual Workflow Builder as the only option for new workflows. Housekeeping around the Winter 2026 governed-workflow story; no MCP/Agent delta.
- **Pimcore 2026.4.1** is still in flight: Dec 28–29 PRs opened against the milestone continue to harden the Twig sandbox and workflow notifications, but 2026.4.1 has not been tagged and no Agent Bundle / MCP feature changes are in the pipeline for it.

## 2. Key Updates This Week

### Company: SAP MDG
**Status:** Updated

**Summary:** Three post-TechEd validation pieces landed in the reporting window. (1) **Dec 29 — Portal ERP France ("SAP prépare une passerelle commune pour contrôler les agents d'IA connectés à son ERP")** formalises the external-analyst framing of SAP Enterprise AI Gateway (Q1 2027 GA — auth, policy, spend, audit trail for agents/models/apps), SAP Knowledge Graph + BDC Ontology Manager (beta Q1 2027), and names Reltio / Dremio / Prior Labs as the 2026 acquisitions underpinning it. Explicitly calls out **MCP (tool access) and A2A (agent-to-agent)** as the open-standard layer under the plan. (2) **Dec 30 — Portal ERP Germany ("SAP öffnet die Business Data Cloud für Apache Iceberg und bindet Dremio sowie Reltio ein")** gives the parallel German-language cut — BDC Iceberg + Polaris universal catalog + BDC Connect + SAP Reltio + BDC Ontology Manager — all positioned as preconditions for agents that "act autonomously with more control over data." (3) **Dec 29 — SAP Community "Architecting the Agentic Enterprise with SAP Business AI Platform (BAIP)"** formalises the BAIP pattern: agents reach SAP and non-SAP systems **"via open standards — specifically the Model Context Protocol (MCP), the Agent-to-Agent (A2A) protocol — so third-party AI agents can participate securely in end-to-end workflows without duplicating data."** Additionally, **Datawiza's Dec 29 SAP Insider profile** introduces a commercial **SAP MCP Server + Agent Gateway** pairing — identity check at Entra/Okta/Ping, read-only by default, field-level hiding of sensitive OData fields, per-user vs. shared service account identity mapping into SAP, audit log keyed to SAP's own log IDs. The first third-party SAP MCP + gateway combination to reach market ahead of SAP's own Enterprise AI Gateway GA in Q1 2027.

**Why it matters:** External validation is now following two tracks — independent analysts translating the architecture (BARC Dec 23, Portal ERP Dec 29/30), and the partner ecosystem starting to **ship its own MCP servers and gateways for SAP before SAP ships its own control plane**. Both are signals that SAP's agent architecture is crystallising into a real buying conversation ahead of Q1 2027.

**Source:**
- [SAP prépare une passerelle commune pour contrôler les agents d'IA connectés à son ERP (Portal ERP France, Dec 29, 2026)](https://portalerp.com/fr/actualites/sap-prepare-une-passerelle-commune-pour-controler-les-agents-d-ia-connectes-a-son-erp)
- [SAP öffnet die Business Data Cloud für Apache Iceberg und bindet Dremio sowie Reltio ein (Portal ERP Germany, Dec 30, 2026)](https://portalerp.com/de/nachrichten/sap-oeffnet-die-business-data-cloud-fuer-apache-iceberg-und-bindet-dremio-sowie-reltio-ein)
- [Architecting the Agentic Enterprise with SAP Business AI Platform (BAIP) (SAP Community, Dec 29, 2026)](https://community.sap.com/t5/technology-blog-posts-by-members/architecting-the-agentic-enterprise-with-sap-business-ai-platform-baip-sap/ba-p/14548840)
- [Connect AI Agents to SAP With Access Controls — Datawiza (SAP Insider, Dec 29, 2026)](https://sapinsider.org/map/datawiza-connects-ai-agents-to-sap/)

### Company: Inriver
**Status:** Updated

**Summary:** Dec 26–27 release notes, published Dec 29, 2026. The **Linear Workflow Builder option is removed** — only the Visual Workflow Builder is now available when creating a new workflow, consolidating the governed-workflow story introduced with the Spring 2026 visual workflow builder and the Winter 2026 Inspire Review Agent. Workflow read-only mode now lets users expand and collapse user-assignment items to view full rich-text instructions. Bug fixes include a language fallback so Portal displays field names correctly when a selected language is removed, and a fix so saving an entity no longer clears hidden field values. No MCP or Inspire Agent feature changes this cycle.

**Why it matters:** Rail-straightening, not a new MCP or Agent delta — but by retiring the Linear builder Inriver closes one of two workflow authoring paths and commits fully to Visual Workflow Builder as the single substrate for Winter 2026 governed AI workflows (Review Agent, agentic critique loop, Inspire).

**Source:**
- [Release notes: Dec 26th – Dec 27th, 2026 (Inriver Community, Dec 29, 2026)](https://community.inriver.com/hc/en-us/articles/32904342056220-Release-notes-Dec-26th-Dec-27th-2026)

## 3. Notable Patterns

- **SAP's MCP ecosystem is now forming ahead of SAP's own control plane.** Datawiza's Dec 29 commercial SAP MCP Server + Agent Gateway is the first third-party MCP + gateway combination to reach market for SAP, and it lands 3+ months before SAP's own Enterprise AI Gateway Q1 2027 GA. Expect more partner-built SAP MCP servers / gateways to publish in January ahead of NRF-adjacent investor conversations.
- **Post-TechEd validation has moved into non-English trade press.** Portal ERP France (Dec 29) and Portal ERP Germany (Dec 30), both independent EU trade outlets, now carry the "SAP Enterprise AI Gateway + BDC Ontology Manager + Reltio + Iceberg/Dremio" architecture in local-language form. This is the stage at which a vendor architecture becomes a buyer-level conversation in non-English-speaking markets.
- **The holiday-week "agentic PXM" silence is itself a signal heading into NRF 2027 (Jan 10–12).** Akeneo, Salsify, Syndigo and Pimcore are all confirmed NRF 2027 exhibitors (Syndigo booth #4138 with two Big Ideas stage sessions including the 7-Eleven x Microsoft demo; Akeneo booth #5463 with Agentic Ziggy demos). The quiet week between Christmas and NRF means PXM-vendor messaging will front-load into the week of Jan 4–9 — worth watching closely.

## 4. No Relevant Updates

- **Informatica** — No new primary blog in the reporting window. Dec 22 ERP Today + Dec 22 Dataquest India trade-press (AWS re:Invent + India POD) already captured in last week's report; no Jan 1 update.
- **Reltio** — Bi-weekly release pause Dec 25 – Jan 1 (release cadence calendar). 2026.2.4.0 is scheduled for DEV/TEST on Jan 8, 2027 and PRD on Jan 15. First Reltio Community Show of 2027 planned for mid-January. No new community blog Dec 26 – Jan 1.
- **Profisee** — **Profisee Anywhere formal GA press release still not shipped as of Jan 1, 2027**; Profisee news page last-updated entry remains Nov 18, 2026 Microsoft Ignite. Nov 18 statement of "generally available December 2026" has now been overtaken by the calendar.
- **Akeneo** — No new English-language blog or press release Dec 26 – Jan 1. NRF 2027 landing page (booth #5463, Agentic Ziggy demo + claw machine) live but unchanged since late October.
- **Salsify** — No new content Dec 26 – Jan 1. Dec 16 "What's Coming in 2027" customer blog (outbound MCP integration + multi-agent orchestration + Brand Knowledge + Angie personalisation + AutoFix) remains the anchor.
- **Syndigo** — No new primary content Dec 26 – Jan 1. Dec 9 "Frontier Commerce strategy for 2027" blog + Dec 2 Microsoft Copilot MCP live-demo recap still the most recent.
- **Pimcore** — Pimcore 2026.4.1 **still in flight** (changelog issue #927 reports 0/26 tasks completed). Dec 28 PR #19894 (workflow NotificationEmailService deprecation), Dec 29 PRs #19902/#19903 (asset-move bugfixes) opened against the 2026.4.1 milestone. No Agent Bundle / MCP feature changes in 2026.4.1; no new Pimcore blog post since Dec 16 2026.4 launch.

## 5. Suggested Follow-Up

- **Track third-party SAP MCP servers and gateways emerging ahead of SAP Enterprise AI Gateway GA.** Datawiza is the first (Dec 29); watch for more partners (especially Microsoft Entra, Okta, Ping Identity aligned) to announce in January before Q1 2027 SAP GA. This changes the shape of Stibo's conversation with joint SAP customers — the partner ecosystem, not SAP itself, may define the first operational MCP + identity model for SAP.
- **Expect a Profisee Anywhere GA press release between now and NRF 2027.** Profisee has missed its own stated December 2026 window by one day; a January catch-up press release is likely. If it lands as a simple calendar slip it is a minor update; if it ships with Microsoft quotes or a Purview-retirement narrative it is a bigger signal.
- **Front-load NRF 2027 monitoring (week of Jan 4–9).** The holiday-quiet period is ending and Akeneo (Agentic Ziggy live demos), Salsify (Angie + early-2027 outbound MCP preview), Syndigo (7-Eleven × Microsoft Foundry demo + Big Ideas sessions) and Pimcore (NRF exhibitor) are all scheduled to surface new NRF-specific content in that window. That's likely where the first material MCP / agentic-PXM deltas of 2027 will appear.

---

*Scope: Informatica, SAP MDG, Reltio, Profisee, Akeneo, Salsify, Inriver, Pimcore, Syndigo. Sources are publicly available; "MCP-adjacent" wording used when a source discusses AI agents, semantic access, or governed data access without explicitly naming MCP.*
