# Weekly MCP Competitive Update – November 20, 2026 to November 27, 2026

Hi Mark,

Here is this week's concise MCP competitive intelligence update.

## 1. Executive Summary

- Syndigo widened its post-Ignite MCP story with a Nov 23 partnership with SmartLinks (Prove Anything) — a bidirectional PIM integration that pushes governed product data onto the physical product itself via QR / NFC / RFID / GS1 Digital Link, extending "trusted data for AI" from the digital shelf into post-purchase and traceability.
- Informatica formalised its role in Salesforce's agentic stack in a Nov 24 blog (co-authored with LTIMindtree): a four-layer model — CRM = System of Engagement, Data 360 = System of Context, Informatica = System of Trust, Agentforce = System of Action — sharpening the "trust layer under the agent" message its MCP-everywhere narrative had been missing.
- Inriver formally republished its November Product Release (Nov 25 community update), confirming the new Inspire Review Agent (brand voice / compliance / quality / translation / fact-check / custom) runs inside Workflows and announcing legacy UI retirement on January 4, 2027.
- Pimcore shipped v2026.3.7 on Nov 24 — a heavy security maintenance release (13 GHSA patches, XSS hardening, Twig sandbox, WebDAV authorization). No Agent Bundle or MCP feature changes; the agent surface continues to stabilise rather than expand this week.
- Post-Ignite week was quiet on net-new MCP announcements from Reltio, SAP MDG, Profisee, Akeneo and Salsify — Reltio's bi-weekly release train is paused Nov 27–Dec 4 and the next catalysts are Informatica's Dec 1 MCP Tech Tuesday, Reltio's Dec 2 autonomous-agents Community Show and Profisee Anywhere GA in December.

## 2. Key Updates This Week

### Syndigo — New
Summary: Nov 23 blog from Syndigo Europe MD Karim Iskandar launches a bidirectional Syndigo PIM ↔ SmartLinks (Prove Anything) integration, delivered via Syndigo's App Marketplace. SmartLinks binds a digital identity to each physical product using QR codes, NFC, RFID or GS1 Digital Link; Syndigo supplies the governed product and supplier content behind those scans (authentication, traceability, ingredients, care instructions, warranty). Follows last week's Nov 18 Microsoft Ignite announcement of Syndigo's write-capable MCP for Copilot and Nov 24 Retailgentic podcast with CEO Simon Angove recapping the "three shelves" (physical / digital / AI) framing. New Nov 25 blog ("What holiday shoppers will and won't trust AI to do") adds timely PwC/Deloitte data: 36% of US consumers plan to use AI for holiday shopping, only 7% to complete the purchase, 83% walk away from inaccurate product data.
Why it matters: Syndigo is widening its "trusted data under the agent" story from AI assistants into physical-product interactions and regulated post-purchase use cases — a surface none of the other PIM/MDM vendors have publicly claimed yet, and an angle Stibo's MCP positioning should decide whether to match.
Source:
- [Syndigo and SmartLinks Team Up to Help Products Get Chosen (Syndigo, Nov 23, 2026)](https://syndigo.com/de/blog/syndigo-smartlinks-team-up-to-help-products-get-chosen/)
- [What holiday shoppers will and won't trust AI to do (Syndigo, Nov 25, 2026)](https://syndigo.com/blog/holiday-shoppers-ai-shopping-assistants-review/)
- [Syndigo CEO Simon Angove on Winning the AI Shelf (Retailgentic podcast, Nov 24, 2026)](https://www.retailgentic.com/p/syndigo-ceo-simon-angove-on-winning)

### Informatica — Updated
Summary: Nov 24 Informatica blog "Trusted Context for AI Agents: Governed Action with Agentforce" (co-authored with Moloy Kundu and Prathiba Gandikoti of LTIMindtree) introduces a formal four-layer model for the agentic Salesforce enterprise: CRM = System of Engagement, Data 360 = System of Context, Informatica + Einstein Trust Layer = System of Trust, Agentforce = System of Action. First time Informatica has publicly positioned itself as a distinct "trust" tier under Agentforce — validation, governance, masking, explanation, audit — rather than one of many MCP endpoints.
Why it matters: Positions Informatica as a layered-architecture incumbent inside the Salesforce agentic stack rather than just an MCP catalog. Directly relevant to Stibo's MCP positioning because it reframes the buying conversation from "which vendor's MCP server?" to "which vendor is the trust tier?" The Informatica Dec 1 Tech Tuesday "Context and Trust in Any UI: Augmenting Your Data and AI with Informatica MCP" will carry the same framing into product.
Source:
- [Trusted Context for AI Agents: Governed Action with Agentforce (Informatica, last updated Nov 24, 2026)](https://www.informatica.com/blogs/trusted-context-for-ai-agents-governed-action-with-agentforce.html)
- [Context and Trust in Any UI: Augmenting Your Data and AI with Informatica MCP (Dec 1 Tech Tuesday)](https://success.informatica.com/explore/tt-webinars/context-and-trust-in-any-ui--augmenting-your-data-and-ai-with-in.html)

### Inriver — Updated
Summary: Nov 25 formal community publication of the November 2026 Product Release ("Faster, Smoother Everyday Work, and AI That Applies Your Rules") confirms Inspire Review Agent is live: brand voice / compliance / quality / translation accuracy / fact-checking / custom review types, triggered via visual Workflows, returning percentage score + Pass / Needs Review / Fail verdict + summary + issues + recommendations. Results write back to PIM fields so the next workflow step can auto-route to an Inspire Agent for fix or assign a human. Requires both Inspire and Workflows and must be enabled by Inriver. Companion items: automated content-gap research from manufacturer sites + public PDFs, AI mapping suggestions in Syndicate Advance, EU AI Act prep (AI watermarking, content credentials, AI-generated content marking). New operational detail this week: legacy UI retires January 4, 2027.
Why it matters: Second explicit agent-in-workflow pattern in the PIM set after Akeneo's AI Harness — an AI agent that applies customer-defined rules, writes back to governed fields, and can chain into a fixing agent. MCP-adjacent (no explicit MCP claim) but uses Inriver's existing MCP servers (Query Manager, Code Writer, Knowledge Base, Remoting, IIF) as the data substrate.
Source:
- [November 2026 Product Release: Faster, Smoother Everyday Work, and AI That Applies Your Rules (Inriver Community, updated Nov 25, 2026)](https://community.inriver.com/hc/en-us/articles/31859162701468-November-2026-Product-Release-Faster-Smoother-Everyday-Work-and-AI-That-Applies-Your-Rules)

### Pimcore — Updated
Summary: v2026.3.7 released Nov 24, 2026 — a security-heavy maintenance release with 13 GHSA patches (stored XSS in Document\Link, Select / Numeric / Embed / Wysiwyg editable escaping, Twig sandbox blocks for Asset\Document::getText and Email header getters and pimcore_website_config, Workflow permission merging, Objectbrick validation, WebDAV MOVE source authorization, DocumentRouteHandler admin-request check, SVG thumbnail headers, non-canonical thumbnail path rejection, Ghostscript SAFER mode) plus fixes for video thumbnail config ordering, two-factor pending login treatment, paste-with-updated-references, content-main-document rewrite target, and fieldcollection round-trip. No Agent Bundle or Datahub Simple REST MCP feature changes.
Why it matters: MCP-adjacent. Pimcore is hardening the attack surface its MCP-exposed Studio sits on in the same week Microsoft Ignite hallway conversations are focused on prompt-injection and HTML-sanitisation gaps in agent UIs. Agent Bundle beta + Datahub Simple REST MCP remain the same functional baseline described in v2026.3.6.
Source:
- [pimcore/pimcore v2026.3.7 release (GitHub, Nov 24, 2026)](https://github.com/pimcore/pimcore/releases/tag/v2026.3.7)

## 3. Notable Patterns

- "Trusted data under the agent" is becoming the shared tagline. Syndigo (SmartLinks physical-product extension), Informatica (Agentforce System of Trust) and Inriver (Review Agent inside Workflows) all framed this week's news as the governance layer under the agent — a convergence directly relevant to how Stibo differentiates its MCP positioning.
- Agentic workflow is moving from "agent with tools" to "agent inside the vendor's workflow engine". Inriver's Review Agent chains into a fixing Inspire Agent inside Workflows; Akeneo's AI Harness (Autumn Release) does the same; Reltio autonomous agents run as scheduled Long Running Tasks. MCP is no longer the whole agent surface — the workflow engine is becoming an equally important control point.
- Security hygiene is now part of MCP competitiveness. Pimcore's v2026.3.7 security batch, Informatica's Three Pillars + Gov/Trust Gateway, and SAP's Enterprise AI Gateway all treat prompt-injection, HTML escaping and sandbox hardening as part of the MCP story — a shift that raises table-stakes for any vendor exposing MCP write operations.

## 4. No Relevant Updates

- SAP MDG — no net-new MCP / agent news this week; Nov 19 SAP Partner webinar "AI-Enabled Capabilities with SAP Reltio in SAP Business Data Cloud" (Design / Resolve / Govern / Act) covered previously announced material. SAP MDG + Reltio in BDC Q1 2027 GA still on track.
- Reltio — bi-weekly release train paused Nov 27–Dec 4; no new PRD this week after 2026.2.2.0 shipped Nov 20. Next catalyst: Dec 2 Community Show "Reltio autonomous agents in action" (Girish Kalburgi) and 2026.2.3.0 (DEV/TEST Dec 11 / PRD Dec 18).
- Profisee — no new primary content after Nov 18 Microsoft Ignite Anywhere press release; Anywhere GA still planned December 2026.
- Akeneo — no net-new primary content after Nov 16 Agentic PIM Playbook and Nov 18 Autumn Release walkthrough webinar; recent "5 Steps Before Deploying Your First AI Agent" (Nov 16) and "Vibe Coding" blogs continue the AI-harness governance thread.
- Salsify — no net-new primary content after Nov 18 "Product Data Is the Bottleneck" research paper and Nov 17 household-spending blog; Nov 12 Digital Shelf Summit panel recap remains the most recent MCP-adjacent piece.

## 5. Suggested Follow-Up

- Decide whether Stibo should make a public claim about product data on the physical product (QR / NFC / GS1 Digital Link) now that Syndigo has planted a flag there via SmartLinks — this is the one agent surface no other MDM vendor is publicly contesting.
- Stress-test Stibo's MCP positioning against Informatica's new four-layer Salesforce model (Engagement / Context / Trust / Action). If Stibo is implicitly fighting for the "trust" tier, that language and the Agentforce proof-point should probably be made explicit before Dec 1 Informatica Tech Tuesday.
- Monitor Dec 1 Informatica Tech Tuesday and Dec 2 Reltio Community Show for first live demos of post-Ignite MCP functionality in motion (Informatica Foundry MCP writes; Reltio multi-step autonomous agents) — both are likely to influence NRF 2027 messaging.

---
*Automated weekly MCP competitive intelligence digest. Sources are cited inline; classifications (New / Updated) are computed against the previous baseline.*
