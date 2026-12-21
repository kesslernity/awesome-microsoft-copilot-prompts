# Awesome Microsoft Copilot Prompts 🍳

**What broke, dated.** In August 2026 a reader ran one of these prompts and Copilot refused it as an ungrounded employee assessment. Eight prompts now carry a note saying what was run, what was not, and which half survives.

[![Prompts](https://img.shields.io/badge/prompts-601-blue)](prompts/)
[![Categories](https://img.shields.io/badge/categories-18-green)](prompts/)
[![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue)](LICENSE)
[![What broke](https://img.shields.io/badge/what%20broke-dated%2C%20with%20fixes-purple)](https://www.kesslernity.com/what-broke?utm_source=github&utm_medium=readme&utm_campaign=fail_line&utm_content=awesome-microsoft-copilot-prompts-badge)

A curated collection of **601 Microsoft Copilot prompts** for enterprise professionals, each one checked against Microsoft's published Responsible AI guidance. By me, not by Microsoft. From inbox intelligence to role-specific workflows, these prompts help you get the most out of Microsoft 365 Copilot.

> "An amazing library of more than 300 Copilot prompts for business teams."
>
> Jared Spataro (Microsoft, AI at Work), [25 February 2026](https://jspataro.substack.com/p/when-ai-stops-assisting-and-starts). He was citing this free repo, which held 300+ prompts then and holds 601 now. He was not citing any paid product.

**Start here, free:** [Copilot on One Page](https://www.kesslernity.com/copilot-on-one-page?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=hero) is the four-step loop every prompt below assumes. One page, printable, and it names the step most people skip.

**Then, if you're rolling Copilot out:** [The Copilot Rollout Bundle, $134](https://store.kesslernity.com/l/copilot-rollout-bundle/BUNDLEQ4?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=hero_next): The M365 Copilot Deployment Kit, The Real Cost of Copilot and The Honest M365 Copilot Kit together. Use code BUNDLEQ4 for 15% off until 31 December 2026.

**Same idea on another platform:** [49 prompts for Mistral Vibe](https://github.com/kesslernity/awesome-mistral-vibe-prompts?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=sibling_mistral), filed by the mode each one can run in.

**Free tools, same author:** [AI Seat Index](https://aiseatindex.com/?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=free_tools) (enterprise AI seat prices, minimums and governance terms, each sourced and dated) · [EOL Watch](https://eolwatch.dev/?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=free_tools) (cloud service retirements and end of support dates across Azure, AWS, GCP and OCI, each linked to its source)

## 📬 AI at Work Newsletter

Tested prompts for Microsoft 365 Copilot. One role at a time. Plus verified GenAI news and one insight you won't find in a changelog. Biweekly, 4-minute read.

**What you get every two weeks:**
- **What Happened**: 3-4 verified GenAI news items that affect how you work (source-linked, fact-checked)
- **Prompts That Work**: 3-5 role-specific M365 Copilot prompts tested on real teams (plus what didn't work)
- **The Takeaway**: One insight on human+AI collaboration that changes how you think about your workflow

👉 **[Subscribe free](https://newsletter.kesslernity.com/?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=hero)**. No spam, no fluff, unsubscribe anytime.

## 🎓 Free AI Course

Want to go beyond prompts? **AI Quick Start Essentials** is a free 35-minute course covering responsible AI use and practical human+AI collaboration workflows.

👉 **[Start the free course](https://trainings.kesslernity.com/?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=hero)**: no credit card, you just need an account.

## 🏛️ Organizational Prompts: Import-Ready Starter Library

Microsoft 365 Copilot now lets IT admins publish a curated prompt library to the whole tenant, surfaced to users in Copilot Chat, Teams, and Edge. The catch in Microsoft's own rollout: it ships a bulk CSV importer with no prompts in it.

So I carved a starter library from this repo into Microsoft's exact import format.

👉 **[Organizational prompts import pack →](organizational-prompts-import/)**: 44 production-safe prompts across 8 departments (Finance, HR, Sales, Marketing, Project Management, IT, Procurement, Customer Success), a mix of quick everyday prompts and richer structured ones, formatted into Microsoft's `prompt-import-template.csv`. Includes a one-page guide to the limits nobody mentions: the 1,000-prompt cap, the **only 4 can be pinned** reality, the per-field character limits, and the two gotchas that reject an import.

> [!NOTE]
> This feature is **generally available**: it rolled out worldwide through July 2026 (Microsoft 365 Roadmap ID 486695, Message Center MC1396361). No new licence, it uses the existing Microsoft 365 Copilot add-on. Note that prompts only appear in Copilot Chat once an admin publishes at least one.

---

## 📊 Quick Stats

- **601 Total Prompts** across 30 specialized collections
- **26 Power User Prompts** for advanced Copilot mastery
- **70 Outlook Prompts** for email intelligence and automation
- **66 Standalone Prompts** for any Copilot version
- **331 Role-Specific Prompts** covering 20 business functions
- **Checked against Microsoft's published Responsible AI guidance**, every prompt

## 🚀 Quick Start

### Example: Turn Your Inbox into a Strategic Intelligence System

**Prompt:** "Inbox Intelligence Officer"

```
Analyze all emails I received in the last 30 days. Create a full intelligence briefing including:
1) Key actors and recurring senders
2) Communication tone by sender (supportive, neutral, demanding)
3) Topic clusters and themes
4) Unresolved threads requiring action
5) Projects that appear across multiple emails
6) Status score for each project (on track, at risk, blocked)
7) People I need to engage with more frequently

Format as an executive briefing.
```

**Use Case:** Strategic email management
**Works In:** Outlook Copilot
**Target Users:** Executives, Managers, Project Managers

[See 70 more Outlook prompts →](prompts/outlook/)

### Example: Excel Data Analysis Without Being a Data Scientist

**Prompt:** "Data Storyteller"

```
Analyze this dataset and tell the data story:
1) Key trends over time
2) Notable outliers or anomalies with potential explanations
3) Correlations or relationships between variables
4) Segments or clusters in the data
5) Unexpected findings
6) Business implications of each insight
7) Recommended actions based on analysis

Create visualizations for top 3 insights and provide narrative explanations suitable for presentation.
```

**Use Case:** Business intelligence and reporting
**Works In:** Excel Copilot
**Target Users:** Business Analysts, Managers, Data Analysts

[See more Excel prompts →](prompts/power-users/README.md)

## Use it from your AI tool

This library and the other ten free Kesslernity libraries (1,298 Copilot and AWS Quick prompts, agents, skills and flows) can be searched from your AI tool through a free MCP server at `https://mcp.kesslernity.dev/mcp`. No account, no key, and it only reads.

- **Claude Code:** `claude mcp add --transport http kesslernity https://mcp.kesslernity.dev/mcp`
- **Claude:** Customize > Connectors > Add custom connector, then paste the address.
- **Copilot Studio:** in your agent, Tools > Add a tool > New tool > Model Context Protocol. Paste the address as the server URL and choose None for authentication.

Then ask for a job in your own words, like "a prompt to catch up on email after a holiday". Questions about rolling Copilot out, governance or cost also bring up The M365 Copilot Deployment Kit ($97), a paid product.

## 🔄 Copilot vs ChatGPT: Key Differences

Even when using the same underlying model (GPT-4/GPT-5), **Copilot behaves differently**:

| Aspect | Microsoft Copilot | ChatGPT |
|--------|-------------------|---------|
| **Safety filters** | Enterprise-grade, strict | Consumer-level, more permissive |
| **Data access** | Your M365 organizational data | No access to your files/emails |
| **Vision capabilities** | Restricted/simplified pipelines | Full multimodal reasoning |
| **Reasoning depth** | Optimized for fast, safe answers | Allows exploratory reasoning |
| **Uncertain results** | Prefers "no result" over guessing | May provide probabilistic answers |
| **Best for** | Business documents & structured data | Creative writing & coding |

### What Copilot Does Well ✅
- Compare structured documents
- Summarize long technical PDFs
- Cross-reference requirements across files
- Answer questions when tags/metadata are explicit
- Reason over text-heavy documents

### What Copilot Struggles With ⚠️
- Dense visual tagging in schematics
- Implicit symbol recognition
- Ambiguous labels in images
- Vision-first analysis without supporting text
- Engineering drawings, P&IDs, EPC schematics

## 📚 Complete Collection (601 Prompts)

### 🎓 Power Users & Advanced Techniques

- [**AI for Microsoft Copilot Power Users**](prompts/power-users/README.md) (26 prompts)
  + Advanced email intelligence
  + Excel data intelligence
  + Outlook email mastery
  + PowerPoint presentation power
  + Teams meeting intelligence
  + Word document excellence

### 📧 Email & Communication Mastery (82 prompts)

- [**Copilot Inbox Management: Action Mode**](prompts/outlook/inbox-management-action-mode.md) (12 prompts) 🆕
  + Triage & prioritization
  + Non-responder detection & follow-up
  + Inbox rules & automation
  + Post-vacation & absence recovery
  + Context-aware draft assembly
  > Generally available since the September to October 2026 release notes. Copilot acts on your inbox (drafts, rules, triage), not just chat, and confirms before touching more than five emails or an inbox rule.

- [**Advanced Outlook Automation**](prompts/outlook/advanced-automation.md) (20 prompts)
  + Cognitive load & workload management
  + Compliance & knowledge extraction
  + Email battle planning & prioritization
  + Inbox intelligence & strategic analysis
  + Relationship & stakeholder intelligence
  + Risk detection & early warning systems

- [**Advanced Outlook Prompt Pack**](prompts/outlook/advanced-prompts.md) (50 prompts)
  + Collaboration & communication
  + Customer relations
  + Decision support
  + Documentation & reporting
  + Meeting preparation & follow-up
  + Problem solving
  + Risk & compliance

### 🏢 Enterprise & Quick Start (66 prompts)

- [**Copilot Enterprise Prompts (Standalone)**](prompts/enterprise/standalone-prompts.md) (16 prompts)
  + Analysis & reasoning frameworks
  + Business writing templates
  + Data processing & extraction
  + Document analysis & comparison
  + Image analysis (with limitations noted)
  + Technical documentation

- [**Copilot Quick Start Essentials**](prompts/quick-start/essentials.md) (50 prompts)
  + Analysis & problem-solving
  + Content creation
  + Learning & research
  + Planning & organization
  + Writing & communication

### 👔 Role-Specific Collections (349 prompts)

#### Business Operations & Support

- [**Administrative & Executive Assistants**](prompts/role-specific/admin-executive-assistants.md) (17 prompts)
  + Board support, calendar management, correspondence
  + Document management, event & travel coordination
  + Meeting support, process documentation
  + **Includes ⚠️ Administrative Copilot Guardrails**

- [**Commercial Operations**](prompts/role-specific/commercial-operations.md) (18 prompts)
  + Baseline management, bid management, contract tracking
  + Document control, delay analysis, distribution control
  + **Includes ⚠️ Commercial Operations Copilot Guardrails**

- [**Project Leadership**](prompts/role-specific/project-leadership.md) (18 prompts)
  + Budget management, change tracking, client communication
  + Cost reporting, decision support, stakeholder management
  + **Includes ⚠️ Leadership Copilot Guardrails**

#### Revenue & Growth

- [**Sales & Business Development**](prompts/role-specific/sales-business-development.md) (16 prompts)
  + Account management, competitive analysis, lead qualification
  + Outreach sequences, pipeline management, proposal follow-up
  + **Includes ⚠️ Sales Copilot Guardrails**

- [**Marketing & Communications**](prompts/role-specific/marketing-communications.md) (16 prompts)
  + Campaign management, content creation, event marketing
  + Social media, PR, internal communications
  + **Includes ⚠️ Marketing & Communications Copilot Guardrails**

- [**Customer Success & Support**](prompts/role-specific/customer-success-support.md) (16 prompts)
  + Account health monitoring, QBR preparation, renewal management
  + Escalation handling, onboarding support, expansion opportunities
  + **Includes ⚠️ Customer Success & Support Copilot Guardrails**

#### Professional Services

- [**Consulting & Professional Services**](prompts/role-specific/consulting-professional-services.md) (16 prompts)
  + Advisory services, client management, deliverable development
  + Engagement management, workshop facilitation
  + **Includes ⚠️ Consulting Copilot Guardrails + Client Confidentiality Warnings**

- [**Engineering & Construction**](prompts/role-specific/engineering-construction.md) (16 prompts)
  + Field documentation, meeting prep, problem resolution
  + Project communication, quality management, site coordination
  + **Includes ⚠️ Engineering Copilot Guardrails + ⚠️ Construction Safety Guardrails**

#### Corporate Functions

- [**Finance**](prompts/role-specific/finance.md) (16 prompts) · **NEW**
  + Month-end close prep, variance stories, budget-vs-actual, board & exec reporting
  + Audit prep, AR/AP, cash & treasury, FP&A assumptions, capex justification
  + **Includes ⛔ Finance Copilot Guardrails: verify every figure against the GL**

- [**HR & People**](prompts/role-specific/hr-people.md) (16 prompts) · **NEW**
  + Job descriptions, interview sets, onboarding, performance feedback drafts
  + Engagement & exit themes, ER case organization, comp research prep, people comms
  + **Includes ⛔ HR Copilot Guardrails: never decides on people; bias review required**

- [**Finance, HR & Analytics (combined)**](prompts/role-specific/finance-hr.md) (18 prompts)
  + Budgeting and variance explanation, audit support research, data definition and quality research
  + Employee engagement themes, BI development, dashboard feedback, data governance
  + **Includes ⚠️ Finance & HR Copilot Guardrails and confidentiality warnings**
  + Shares no prompts with the Finance, HR & People or Data & Analytics collections above; it works across all three at once

- [**HSE, Legal & Compliance**](prompts/role-specific/hse-legal-compliance.md) (20 prompts)
  + Safety procedures, incident research, environmental compliance
  + Contract negotiation, claims management, legal research
  + **⛔ CRITICAL HSE GUARDRAILS - Safety authorization boundaries**
  + **Includes ⚠️ Legal & IT Copilot Guardrails**

- [**In-House Legal & Contracts**](prompts/role-specific/legal-contracts.md) (18 prompts) · **NEW**
  + Contract abstraction, clause comparison, redline prep, NDA & policy drafting
  + Obligations tracking, matter status, dispute chronology, regulatory & privacy review
  + **⛔ CRITICAL LEGAL GUARDRAILS - "Copilot retrieves and drafts; lawyers advise and decide"**

- [**IT & Service Desk**](prompts/role-specific/it-service-desk.md) (16 prompts) · **NEW**
  + Incident & change prep, CAB, runbooks, KB articles, outage & change comms
  + Service-desk triage, M365/tenant policy research, access context, vendor support
  + **Includes ⛔ IT Copilot Guardrails: "Copilot researches; IT decides and executes"**

- [**Data & Analytics**](prompts/role-specific/data-analytics.md) (16 prompts) · **NEW**
  + Dataset profiling, anomaly exploration, insight & report-commentary drafts
  + KPI & data-dictionary definitions, report/dashboard requirements, chart advice
  + **Includes ⛔ Data & Analytics Guardrails: "Copilot explores and drafts; the analyst verifies and concludes"**

- [**Data Privacy (DPO)**](prompts/role-specific/data-privacy.md) (16 prompts) · **NEW**
  + DPIA & ROPA drafts, DSAR intake & response prep, breach assessment prep
  + Transfer (TIA) prep, processor due diligence, privacy notices, lawful-basis options
  + **Includes ⛔ Data Privacy Guardrails: never determines lawfulness, breach notifiability, or DPIA risk; no personal data in prompts**

- [**Trade Compliance**](prompts/role-specific/trade-compliance.md) (16 prompts) · **NEW**
  + Export classification prep, restricted-party & sanctions screening prep, red-flag review
  + End-use statements, licence determination & application prep, customs/HS, TCP, audit
  + **Includes ⛔ Trade Compliance Guardrails: never classifies, screens, or clears; trade compliance decides**

- [**Risk, Ethics & Compliance**](prompts/role-specific/risk-ethics-compliance.md) (16 prompts) · **NEW**
  + Policy & code-of-conduct drafting, COI & gifts review prep, ABAC third-party due diligence
  + Speak-up intake, investigation chronology, controls mapping, risk register, board reporting
  + **Includes ⛔ GRC Guardrails: never rules, finds, or accepts risk; investigations stay confidential**

#### Security Operations

- [**Microsoft Copilot for Security**](prompts/security-copilot/README.md) (35 prompts) · **NEW**
  + How Copilot for Security works + SCU billing mechanics explained
  + SCU-optimized prompting guide: what costs less vs. what burns compute
  + [SOC Operations](prompts/security-copilot/soc-operations.md): incident triage, threat hunting, identity investigation, vulnerability management, DLP
  + [Security Reporting](prompts/security-copilot/security-reporting.md): board reports, CISO briefings, compliance posture, audit responses, patch compliance
  + **⚠️ Requires Copilot for Security license, NOT included in M365 Copilot (except E5/E7 SCU allocation)**

#### Automation & Scheduled Workflows

- [**Copilot Cowork: Agentic Workflows**](prompts/cowork/README.md) (28 prompts) · **NEW**
  + Outcome-focused prompts for M365 Copilot's agentic execution layer
  + Cowork plans, executes multi-step tasks, and asks for approval before taking action, unlike Chat
  + Scheduled: Monday briefing, Friday digest, daily inbox scan, commitment tracker, calendar triage
  + One-time: stakeholder update, pre-meeting research, post-meeting capture, executive pre-read
  + Project & portfolio: risk sweep, cross-project digest, competitive signal sweep
  + Document generation: MOM from notes, presentation from brief
  + Delegation Brief format + "show sources before drafting" pattern explained
  + **⚠️ Requires M365 Copilot + admin enablement (Cowork is off by default) + Anthropic enabled as sub-processor · GA worldwide since 16 June 2026, metered in Copilot Credits on top of the licence · EU tenants: Anthropic off by default**

- [**Scheduled Prompts**](prompts/scheduled-prompts/README.md) (15 prompts) · **NEW**
  + 5-step setup guide for scheduling prompts in M365 Copilot Chat
  + Daily productivity: morning briefing, calendar prep, end-of-day commitment tracker
  + Sales & BD: weekly pipeline pulse, prospect follow-up, competitive intelligence digest
  + Project management: weekly status brief, Monday blocker check, Friday team summary
  + Finance, HR, and Executive briefing prompts
  + **⚠️ Requires M365 Copilot paid add-on ($30/user/month) · Up to 10 scheduled prompts per user · GA since January 2026**

#### Specialized Functions

- [**Research & Development**](prompts/role-specific/research-development.md) (16 prompts)
  + Prior art research, experiment tracking, literature review
  + Publication planning, competitive research, lab management
  + **Includes ⚠️ R&D Copilot Guardrails + IP & Confidentiality Warnings**

- [**Procurement & Vendor Management**](prompts/role-specific/procurement-vendor.md) (16 prompts) · **NEW**
  + Sourcing & RFx requirements, tender criteria, supplier comparison prep
  + Vendor scorecards & risk, due diligence, negotiation prep, spend & savings, renewals
  + **Includes ⛔ Procurement Copilot Guardrails: "Copilot prepares; procurement decides and awards"**

- [**Supply Chain & Logistics**](prompts/role-specific/supply-chain-logistics.md) (16 prompts)
  + Supplier management, shipment tracking, inventory optimization
  + Disruption management, customs support, S&OP planning
  + **Includes ⚠️ Supply Chain & Logistics Copilot Guardrails**

## 💡 How to Use These Prompts

### 1. Find Your Use Case

Browse by role or search for your specific need (e.g., "email prioritization", "data analysis", "meeting prep").

### 2. Copy & Customize

Each prompt is designed to work immediately but customize the placeholders:

- `[TOPIC]` → your specific subject
- `[TIMEFRAME]` → your desired period
- `[METRIC]` → your KPI or measurement
- `[ACCOUNT NAME]` → specific client or project

### 3. Run in Copilot

Paste the prompt into the appropriate Microsoft 365 app:

- **Outlook:** Use in Outlook Copilot chat or sidebar
- **Excel:** Use in Excel Copilot sidebar for data analysis
- **Word:** Use in Word Copilot drafting or editing
- **PowerPoint:** Use in PowerPoint Copilot designer
- **Teams:** Use in Teams Copilot chat for meeting intelligence

### 4. Iterate & Improve

Copilot learns from context. If the first result isn't perfect, provide feedback:
- "Make it more concise"
- "Focus on Q4 data only"
- "Add risk assessment"
- "Format as a table"

### 5. When a Prompt Does Not Work

Five things to check before you blame the prompt.

1. **Check which Copilot you are in.** Prompts that read your mail, chats or files need Microsoft 365 Copilot with full Microsoft 365 integration. They will not work in the free Microsoft Copilot web version, ChatGPT or other assistants. The [standalone prompts](prompts/enterprise/standalone-prompts.md) are the ones written for copilot.microsoft.com and Copilot in Edge.
2. **Check the licence and the admin switch.** Copilot for Security needs its own licence, not included in M365 Copilot. Cowork is off by default until an admin enables it, and EU tenants also need Anthropic enabled. Scheduled prompts need the paid M365 Copilot add-on.
3. **Fill every placeholder and name the source.** Replace `[TOPIC]`, `[TIMEFRAME]` and the rest, and say which file, thread or period Copilot should read.
4. **Read "no result" as an answer.** Copilot often returns nothing rather than guess. Point it at the file or the place the data lives. Drawings, P&IDs and other image-first material need supporting text before Copilot can reason over them.
5. **Expect a refusal when a prompt judges a person.** Copilot refused a prompt here that sorted named colleagues by tone, calling it an ungrounded employee assessment. Ask about threads and your own commitments instead. Prompts with the same risk carry a warning note.

For answers that look right and are not, the free field guide below has a failure triage table: [Free Copilot Reference Guides](#-free-copilot-reference-guides).

## 🔥 Most Popular Prompts

1. **360° Relationship Mapper** - Map stakeholder relationships from email patterns
2. **Early Warning System** - Predict which topics will become future problems
3. **Dashboard Insight Generator** - Turn Excel data into executive dashboards
4. **Email Battle Plan Generator** - Strategic inbox prioritization
5. **Context Fusion Engine** - Synthesize project status across all communications
6. **Escalation Radar Detector** - Early crisis detection from email sentiment
7. **Meeting Prep Intelligence Pack** - Comprehensive meeting preparation
8. **QBR Preparation** - Quarterly business review content from communications
9. **Deal Progress Summary** - Complete deal tracking from scattered emails
10. **Shipment Issue Summary** - Logistics intelligence from multiple sources

[See all power user prompts →](prompts/power-users/README.md)

## 🌐 Free Copilot Reference Guides

This repo gives you the prompts. The free field guide covers what a prompt cannot: which Copilot you are actually on, what each feature does, and what to do when an answer comes back wrong.

- 30 reference guides, one per feature
- A decision map for picking the right Copilot
- A failure triage table for answers that look right and are not
- Browser-readable and print-ready
- **No account required**

👉 **[Read the field guide →](https://www.kesslernity.com/guides?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=guides_block)**

### If you are the one rolling this out

> "An amazing library of more than 300 Copilot prompts for business teams."
>
> Jared Spataro (Microsoft, AI at Work), [25 February 2026](https://jspataro.substack.com/p/when-ai-stops-assisting-and-starts).

He was citing this free library. He did not review or endorse anything in this section, and the
library is free and stays free.

The prompts are the easy half. The rest of a rollout is not in any prompt library: who gets a
licence, what Copilot can already see before you tune anything, which prompts you publish to the
whole tenant, and what you say to the person who asks whether it read their private files.

- **[The Copilot Rollout Bundle, $134](https://store.kesslernity.com/l/copilot-rollout-bundle/BUNDLEQ4?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=paid_block_bundle)**, recommended if you are rolling Copilot out
  across a tenant. The Deployment Kit, The Real Cost of Copilot and the Honest Kit together,
  $134 instead of $165. Use code BUNDLEQ4 for 15% off until 31 December 2026: $113.90.
- **[The M365 Copilot Deployment Kit, $97](https://store.kesslernity.com/l/kpfpi/KITORG26?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=paid_block_kit)** on its own: 29 field guides, a 90-day rollout
  roadmap, 10 paste-ready agent templates, a governance checklist and the ROI conversation for the
  budget meeting. One-time, no subscription, and the licence covers internal use across your
  organisation rather than one seat. Use code KITORG26 for 15% off until 31 December 2026: $82.45.
- **[From Decision to Deployment, $39](https://store.kesslernity.com/l/oocxx/DOORQ4?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=paid_block_door)** if the question is still whether to
  automate a workflow at all. Two short books, $39 rather than $48 apart: a 5-question pre-flight
  check, a use-case scoring matrix, a 12-signal red-flag list and three scripts for saying no, then
  12 instruction-block patterns, the 8 named ways those blocks break, and a reusable scaffold.
  Code DOORQ4, 15% off until 31 December 2026: $33.15.
- **[The IT AI Stack, $29](https://store.kesslernity.com/l/it-ai-stack?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=paid_block_it_stack)** if the prompts have landed and the
  question is now which IT work should stay a prompt, which deserves an agent, and which should
  never run unattended. 100 IT activities sorted into five operating modes, ten agents built and
  run on a Microsoft 365 test tenant against pre-calculated answer keys, eleven workflows that put
  a named person on the decision, and a 30-day sprint. $99 for the organisation licence, which is
  the same files under internal-use rights with no seat cap.
- **Above the ladder, one organisation licence each, no seat count:** [System 1: Rollout & Adoption, $299](https://store.kesslernity.com/l/system-1-rollout-adoption?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=system1_paid_block), [System 2: AI FinOps & Process Triage, $449](https://store.kesslernity.com/l/system-2-finops-process-triage?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=system2_paid_block), [System 3: Agent Security, Governance & Continuity, $499](https://store.kesslernity.com/l/system-3-security-governance-continuity?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=system3_paid_block), the [Departmental Pack, $249](https://store.kesslernity.com/l/departmental-pack?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=departmental_pack_paid_block) (the five AI Stacks at organisation edition), or the [Complete Suite, $895](https://store.kesslernity.com/l/complete-enterprise-ai-suite?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=complete_suite_paid_block) with all of it.

**Which one first:** the Bundle if you own the rollout end to end, the Kit alone if someone else already owns the cost model.

## 🤝 Contributing

Have a Copilot prompt that has made your work easier? I would like to add it.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:

- Prompt format requirements
- Testing standards: say where you ran it and what happened
- Documentation expectations
- Review process

**Quality bar:** I only accept prompts that:

1. Solve real business problems
2. State where they were run and what happened (a prompt nobody has run is labelled as such)
3. Include clear use cases and target personas
4. Work specifically with Microsoft Copilot (not generic AI prompts)

## 📖 Prompt Engineering Tips

New to Copilot? Here's how to get better results:

### The 4-Question Formula

Transform vague requests into specific prompts:

1. **WHAT** - What exactly do you want? (Be specific)
2. **WHO** - Who is this for? (Audience matters)
3. **WHY** - What's the business context? (Purpose drives output)
4. **HOW LONG** - How detailed? (Scope the response)

**Example:**
❌ "Summarize my emails"
✅ "Summarize emails from the last 7 days related to the Q1 budget review. I need bullet points for my VP, keep it under 5 key points highlighting any blockers."

### Give Copilot Context

- Reference specific data: "Based on the spreadsheet I just opened..."
- Mention timeframes: "In emails from this month..."
- Specify format: "Create as a table" or "Write as a memo"
- Include audience: "For technical team" vs "For executive review"

### Iterate Don't Restart

If the output isn't right:

- Add constraints: "Make it shorter" or "Focus only on risks"
- Provide examples: "Like the format we used last quarter"
- Correct mistakes: "The deadline is March 15, not May 15"
- Request specific changes: "Add a risk assessment section"

## 🔐 Governance & Guardrails

Every role-specific collection includes **critical guardrails** explaining:

- ✅ What Copilot IS good for in that role
- ❌ When NEVER to use Copilot (safety, compliance, legal)
- ⚠️ System limitations and integration notes
- 📝 Golden rules for responsible usage

**Example guardrails included:**
- **HSE/Safety:** ⛔ NEVER for permit-to-work or safety authorization
- **Legal:** NEVER for legal advice or contract interpretation
- **Finance:** NEVER for financial calculations or budget approvals
- **Sales:** NEVER for pricing decisions or contract terms
- **Engineering:** NEVER for engineering calculations or design approval

[See example guardrails →](prompts/role-specific/hse-legal-compliance.md#-hse-critical-guardrails---read-first)

## 📱 Stay Updated

- ⭐ **Star this repo** to get updates when new prompts are added
- 🔔 **Watch releases** for curated prompt pack releases
- 🐦 **Follow on X/Twitter:** [@kesslernity](https://x.com/kesslernity) for Copilot tips and enterprise AI insights
- 💼 **Follow on LinkedIn:** [Mathieu Kessler](https://linkedin.com/in/mathieukessler) for enterprise AI deployment strategies
- 🏢 **Kesslernity on LinkedIn:** [company Page](https://www.linkedin.com/company/kesslernity/?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=stay_updated) for Copilot governance and rollout notes as they ship
- 📺 **Subscribe on YouTube:** [@Kesslernity](https://www.youtube.com/@Kesslernity?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=stay_updated) for Copilot walkthroughs and agent builds

## 📄 License

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).

**This means:**

- ✅ You can use these prompts freely (personal or commercial)
- ✅ You can modify and build upon them
- ✅ You can share them with others
- 📌 You must give appropriate credit
- 📌 Any derivatives must use the same license (stay open-source)

**In practice:**

- Use these prompts in your company ✅
- Build internal tools with them ✅
- Share improvements with the community ✅
- Create a closed-source product repackaging them ❌

## More from Kesslernity

This repo is free and stays free. If it's useful, here's the rest of the toolkit.

**Free**
- 📑 **Copilot skills for Excel and PowerPoint**: 24 custom skills in the open Agent Skills format, 12 for each app. Reconcile a pack, audit formulas, build an outline, check numbers. Upload one or deploy them org-wide. [Free on GitHub](https://github.com/kesslernity/awesome-copilot-office-skills?utm_source=github&utm_medium=repo&utm_campaign=office-skills)
- 📬 **AI at Work**: a short biweekly briefing on Microsoft Copilot and enterprise AI, with tested prompts and one honest insight. [newsletter.kesslernity.com](https://newsletter.kesslernity.com/?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=footer)
- 📄 **Copilot on One Page**: the one-page cheat sheet for getting real answers out of Copilot. [Free download](https://www.kesslernity.com/copilot-on-one-page?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=footer)
- ✅ **Day-0 Readiness Gate**: eight pass-or-fail checks to settle before the first Copilot licence goes out. [Free download](https://www.kesslernity.com/copilot-day0-readiness?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=day0)
- 🔢 **Did the paste truncate?**: paste an agent instruction block and the character count it shipped with, and find out whether the instructions in the box are the ones you tested. Runs in your browser, nothing uploaded, no signup. [Free tool](https://www.kesslernity.com/tools/instruction-fence-count?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=tool_fence_count)
- ⊘ **Should this process exist?**: before you automate a process, check the process should exist at all. Ten evidence questions, six gates, and the first one that catches it decides. Runs in your browser, nothing you type leaves the page, no signup. [Free tool](https://www.kesslernity.com/tools/triage-floor?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=tool_triage_floor)
- 📺 **YouTube**: Copilot walkthroughs, agent builds, and what actually changed in the roadmap this month. [@Kesslernity](https://www.youtube.com/@Kesslernity?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=footer)

**The rest of the free Copilot repos**
- [awesome-copilot-studio-agents](https://github.com/kesslernity/awesome-copilot-studio-agents): ready-to-deploy Copilot Studio agents
- [awesome-copilot-chat-agents](https://github.com/kesslernity/awesome-copilot-chat-agents): Copilot Chat agents, no premium licence needed
- [awesome-copilot-cowork-skills](https://github.com/kesslernity/awesome-copilot-cowork-skills): Cowork skills
- [awesome-copilot-agent-skills](https://github.com/kesslernity/awesome-copilot-agent-skills): Agent Skills for Copilot and Cowork

**Evaluating something other than Copilot?**
- [awesome-mistral-vibe-skills](https://github.com/kesslernity/awesome-mistral-vibe-skills?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=mistral_lane): 137 Agent Skills for Mistral Vibe
- [awesome-mistral-vibe-agents](https://github.com/kesslernity/awesome-mistral-vibe-agents?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=mistral_lane): 17 agent profiles, each one checked against the loader
- [awesome-mistral-vibe-prompts](https://github.com/kesslernity/awesome-mistral-vibe-prompts?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=mistral_lane): 49 prompts for Vibe Work, scheduled tasks and Chat

Same bar, a different runtime. Vendor-neutral is only worth saying if you have read more than one vendor's documentation.

Independent. Not affiliated with Microsoft or Mistral AI.

## 🙏 Acknowledgments

Built by [Mathieu Kessler](https://linkedin.com/in/mathieukessler).

**Special thanks to:**
- Everyone who filed issues and improvements
- Microsoft 365 admins who provided governance feedback
- Role-specific subject matter experts who validated use cases

**Made with care for people who want to work smarter, not harder.**

---

## 🔗 Quick Links

- **[Free Copilot Guides](https://www.kesslernity.com/guides?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=quicklinks)** - 30 reference guides, no account required
- **[LinkedIn](https://linkedin.com/in/mathieukessler)** - Connect with Mathieu
- **[Kesslernity on LinkedIn](https://www.linkedin.com/company/kesslernity/?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=quicklinks)** - Copilot governance and rollout notes
- **[X/Twitter](https://x.com/mayeu20)** - Daily AI productivity tips
- **[YouTube](https://www.youtube.com/@Kesslernity?utm_source=github&utm_medium=readme&utm_campaign=prompts_repo&utm_content=quicklinks)** - Copilot walkthroughs and agent builds
- **[Contributing Guide](CONTRIBUTING.md)** - Submit your own prompts
- **[License](LICENSE)** - CC BY-SA 4.0

---

**⚡ Pro Tip:** Bookmark this repo and check back monthly. I add prompts as run notes and reader reports come in, and every miss goes on the what-broke page with its fix.

---

Checked against Microsoft's own pages before publication. Since August 2026, three rival labs' models try to break every listing before I decide what ships. Misses, dated, with fixes: [kesslernity.com/what-broke](https://www.kesslernity.com/what-broke?utm_source=github&utm_medium=readme&utm_campaign=fail_line&utm_content=awesome-microsoft-copilot-prompts)

---

Free to use under this repository's license. No account, no email.

Running Copilot inside one organization? Ready-made rollout, cost and agent-security kits: [kesslernity.com/store](https://www.kesslernity.com/store?utm_source=github&utm_medium=readme&utm_campaign=awesome-microsoft-copilot-prompts&utm_content=footer)

Delivering Copilot work for clients? [Partner Practice](https://www.kesslernity.com/partners?utm_source=github&utm_medium=readme&utm_campaign=awesome-microsoft-copilot-prompts&utm_content=footer) licenses the kits for paid client work.
