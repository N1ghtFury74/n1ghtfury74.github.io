---
date: 2026-12-01
slug: mssp-cti-stack
authors:
  - n1ghtfury
categories:
  - Agentic Operations
  - Threat Intel & OSINT
  - Security Engineering
  - Tools
tags:
  - Threat Intelligence
  - MSSP
  - OpenCTI
  - MISP
  - AIL Framework
  - Architecture
  - AI-Augmented SOC
  - OT Security
  - Open Source
  - AWS
description: >
  Part 2 of the AI-augmented MSSP series: building the CTI stack that makes the process
  executable — OpenCTI, MISP, the AIL framework and Vulnerability-Lookup on two instances,
  AI working after ingestion on a context pack with enforced data rules, staged on triggers.
---
# The AI-Augmented MSSP — Building the CTI Stack (Part 2)

*A process with no stack is a document. A stack with no process is a feed subscription. This is the engineering half — what has to exist, in what order, and what it is allowed to send to a model.*

<!-- more -->

!!! warning "Start With Part 1"
    This post assumes the six PIRs, the lifecycle and the approval chain from
    **[Part 1](../../../11/28/mssp-cti-operating-process/)**. Everything here exists to make those
    executable. Read that first, or the tool choices will look arbitrary — because without
    the requirements, they would be.

<div class="grid cards" markdown>

-   :material-numeric-1-circle: **Part 1 — The Process**

    ---

    The managed CTI service model, the AI-augmented lifecycle, TGPC's profile, and the six
    PIRs that fall out of it.

    **Answers:** *what questions are we answering?* · *who decides?*

    [:octicons-arrow-left-24: Read Part 1](../../../11/28/mssp-cti-operating-process/)

-   :material-numeric-2-circle: **Part 2 — The Stack**

    ---

    The open-source tooling, the architecture, where AI sits relative to the knowledge
    graph, and the phased delivery that gets there.

    **Answers:** *what do we build, and in what order?*

    **You are here.**

</div>

!!! abstract "At a Glance"
    - **This is Part 2 of two.** It covers *the build* — tools, architecture, AI placement, infrastructure and staging
    - **Part 1** covers *the process* — the service model, the lifecycle, the client profile and the six PIRs
    - **The arc here:** what is missing today → stage it on triggers → tools per PIR → where AI sits → the architecture → compute → phases → decisions
    - **Everything in Stage 1 is open source and free.** OpenCTI Community Edition, MISP, the AIL framework, Vulnerability-Lookup, Shuffle, TruffleHog. Only model usage is pay-per-use
    - **Bottom line:** two EC2 instances, 24 vCPU, 96 GiB, ~2 TB, **no GPU**, in a region outside the Middle East. First IT/OT advisory in week 6, first validated claim in week 8, all six PIRs at CTI2 by week 26
    - **Read time:** ~34 minutes
    - **Audience:** CTI engineers and leads, security architects, anyone costing or building an intelligence platform
    - **Prerequisites:** Part 1. Familiarity with STIX/TAXII and containerised deployments helps

!!! quote ""
    **The tools are the same ones I would deploy for any client. What makes this a TGPC stack
    is configuration driven by TGPC's PIRs** — the Telegram channels watched, the OT vendor
    watchlists, the claim validation templates, the ATT&CK for ICS layers, and the people who
    receive each output.

??? abstract "Table of Contents — Part 2"
    1. **How to read this part**
    2. **What has to exist** — the three capabilities the PIRs depend on and that do not exist today
    3. **Start small, grow on a trigger** — three stages, Community Edition first, free sources first
    4. **The PIRs and the tools that serve them** — domain coverage, then capability requirements per PIR
    5. **Lifecycle implementation** — where Part 1's control points and quality gates live in the tooling
    6. **AI-assisted analysis** — after ingestion, on available models, under enforced data rules
    7. **Standards and data exchange**
    8. **The architecture** — hosting region, two cloud accounts, data flows
    9. **The tool stack** — choices, alternatives, and the overlaps deliberately avoided
    10. **Compute and infrastructure** — documented baselines vs. estimates, growth triggers, recovery
    11. **Roles, phasing, risks and the decisions required**
    12. **Closing** — what this series does next

---

## How to Read This Part

Part 1 was deliberately tool-free. You could run that programme on a whiteboard and a shared
mailbox, badly, and it would still be a defined process. This part is the opposite: every
section exists because a specific requirement in Part 1 needs something to exist for it to be
executable.

The arc runs from **what is missing** through to **what gets switched on in which week**. I
have kept the mapping explicit throughout — every tool traces to a PIR, every control point
traces to a Part 1 gate, and every resource number is marked as either **documented** (a
figure a vendor publishes) or **estimated** (a judgement I made and am accountable for).

In one line: *what is missing → stage it → tools per PIR → where AI sits → the architecture →
the sizing → the phases.*

!!! info "Mapping Back to Part 1"
    | Part 1 section | Where this post implements it |
    |---|---|
    | The managed CTI service model and segregation | Stages, and the AI boundaries |
    | CTI-CMM domain mapping | Domain coverage |
    | Lifecycle, control points and quality gates | Lifecycle implementation |
    | TGPC client profile | Client intake and context pack |
    | PIR catalogue and workflows | Tools per PIR, and capability requirements |
    | Products, severity, escalation and approvals | Products and channels, severity |
    | Metrics | Metrics and maturity |
    | AI governance | AI-assisted analysis |
    | Roles | Roles and staffing |

---

## What Has to Exist

!!! question "The Problem"
    TGPC is in a sector that has been a primary target since the regional conflict began on
    **28 February 2026**. Three of the capabilities its PIRs depend on do not exist at
    Dhowline today — and two of the three are what the client is most exposed on.

The three gaps:

1. **Hacktivist and underground monitoring with claim validation.** PIR-02 and PIR-03 are both P1 and both depend on watching Telegram, leak sites and dark web markets continuously, then proving whether what is found is real.
2. **Early warning of destructive activity.** PIR-02 needs an indicators-and-warning list that is actually being watched, not a news alert.
3. **Vulnerability advisories matched to an IT *and* OT estate.** PIR-04 needs CISA ICS advisories and vendor CSAF matched against TGPC's own OT vendor families — locally, so the technology list never leaves.

**Approach — Open Source First, Grow Only on Evidence**

Stage 1 runs entirely on open-source tools and free data sources, within their published
terms. AI analysis uses external models Dhowline already has access to, on data already
ingested. Nothing in a later stage is bought in advance, and each stage is entered only when
a measured trigger fires.

**Engineering consideration — What Could Go Wrong**

- "Free" is a licensing claim, not an operational one. Free tiers carry terms that an MSSP specifically can breach — VirusTotal's public API may not be used in commercial products or business workflows, and abuse.ch may require a paid subscription for commercial use of some datasets. Those terms are checked before a source is wired in, not after.
- Starting small is only honest if the growth triggers are written down in advance. Otherwise "start small" becomes "permanently under-resourced".

**Output and handoff:**

- A two-instance footprint that serves six PIRs, with named triggers for every expansion.

<figure markdown>
  [![The three capabilities the PIRs depend on and that do not exist today — underground monitoring with claim validation, early warning of destructive activity, and advisories matched to an IT and OT estate — each with the PIRs that need it, the tools that close it and why it cannot wait](mssp-stack-diagrams/01-what-has-to-exist.png){ loading=lazy }](mssp-stack-diagrams/01-what-has-to-exist.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The gap** — the stack is written from what the PIRs need, not from what the vendors sell.</figcaption>
</figure>

The important distinction is that **this is not a cheap version of a real stack. It is the real stack, sized for one client, with the growth path already specified.**

---

## Start Small, Grow on a Trigger

### The Three Stages

| Stage | Trigger | Platform and tools | Data sources and AI | Hosting |
|---|---|---|---|---|
| **Stage 1 — Start** | Now; TGPC is the first CTI client | OpenCTI Community Edition, MISP, Tor, Lacus, AIL framework, AIL Telegram and Discord feeders, TruffleHog, Vulnerability-Lookup, Ransomware.live, Shuffle; ATT&CK Navigator and DeTT&CT from Phase 2 | Free and open sources within their terms; available external AI models | 2 EC2 instances, **no GPU** |
| **Stage 2 — Grow** | A second client joins the CTI service, or measured load exceeds Stage 1 | OpenCTI Enterprise Edition (client organisations, playbooks, PIRs, SSO, approval rights) | Paid API tiers where free limits or terms block use; Langfuse audit | Resize or split from measured data |
| **Stage 3 — Mature** | Coverage gaps or service levels prove the need | High availability; commercial dark web and Telegram monitoring if open-source coverage is not enough | Commercial feeds; optional own models for restricted data | More instances or GPU **only if justified** |

<figure markdown>
  [![The three delivery stages side by side with the trigger between each — Stage 1 on free open-source tools now, Stage 2 on OpenCTI Enterprise Edition when a second client joins, and Stage 3 adding high availability and commercial coverage only if the need is proven](mssp-stack-diagrams/03-the-three-stages.png){ loading=lazy }](mssp-stack-diagrams/03-the-three-stages.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The stages** — each trigger is something you measure, not a date in a plan.</figcaption>
</figure>

### OpenCTI: Community Edition Now, Enterprise Later

With one CTI client there is nothing to separate, so Community Edition is enough. It provides
the STIX 2.1 knowledge graph, connectors, cases and tasks, drafts, dashboards, TAXII 2.1
collections and live streams. The same installation is upgraded to Enterprise Edition by
applying a licence when a second client joins — **no rebuild and no data migration**.

What Enterprise Edition adds is specifically the MSSP problem from Part 1: one platform can
hold TGPC and the next client, each client is an organisation, intelligence is shared
explicitly with each one, common intelligence goes through a distribution organisation, and
client administrators manage their own users. It remains **one knowledge graph with visibility
controls**, not separate databases. A client that needs full isolation gets its own instance —
the Dedicated tier.

| Capability | Stage 1 (Community Edition) | Stage 2 (Enterprise Edition) |
|---|---|---|
| **Several clients on one platform** | Not available; one client | Organisation segregation, client administrators |
| **Automation inside the platform** | Shuffle | OpenCTI playbooks; Shuffle kept for ticketing, email and chat |
| **PIR records** | PIR labels and a PIR register | Native OpenCTI PIRs |
| **Approval of AI and analyst drafts** | Procedural: named approver recorded on the case task | Draft creation and approval separated by role |
| **Single sign-on** | Local accounts behind the VPN | SSO configured in the platform |
| **Report distribution** | Exported reports sent by Shuffle or by hand | Dissemination lists and email templates |
| **Audit of user activity** | Object history and VPN logs | Activity monitoring (audit logs) |

!!! warning "The approval gate is procedural in Stage 1, and that is a real weakness"
    Part 1's quality gate 6 requires a named human approver against every AI-assisted output.
    In Stage 1 that is enforced by process — the approver's name is recorded on the case task
    — not by the platform, because Community Edition cannot separate draft creation from
    approval by role. It works, it is auditable, and it is weaker than a technical control.
    Enterprise Edition closes it. I would rather say that plainly than describe a procedural
    control as if it were an enforced one.

### Free Data Sources and APIs First

Every free source is used within its published terms. Two matter particularly for an MSSP,
because "commercial use" describes exactly what Dhowline is doing.

| Source | Free tier used in Stage 1 | Limitation | Move to paid: when and how |
|---|---|---|---|
| **OpenCTI** | Community Edition | No organisation segregation, playbooks, PIRs, SSO, separated approval or audit logs | Second CTI client, or audit and SSO required: Enterprise licence |
| **VirusTotal** | **Not wired into Stage 1 workflows** | Public API: 4 requests/minute, 500/day; **not for commercial products or business workflows** | Automated enrichment needed: VirusTotal Premium API |
| **abuse.ch** | Feodo Tracker and SSL Blacklist (CC0) | Commercial use of URLhaus, ThreatFox and MalwareBazaar may need a paid subscription | Those feeds needed in production: commercial subscription |
| **Ransomware.live** | API PRO with a free key (fair use) | Keyless free API is for personal use only | Terms require it or more features needed: PRO+ plan |
| **GitHub code search** (TruffleHog) | Free account token | Code search limited to 10 requests/minute | Coverage insufficient: commercial code monitoring |
| **CISA KEV, EPSS, CISA ICS advisories** | Free | None significant | Not applicable |
| **NVD and vendor CSAF** (via Vulnerability-Lookup) | Free; free NVD API key | Rate-limited without a key | Not applicable |
| **Telegram** (AIL Telegram feeder) | Free API with research accounts | Flood limits per account; closed channels need approved access | More research accounts, then commercial Telegram coverage |
| **Dark web** (AIL framework) | Open source | Only sources we find and can access | Closed sources needed: commercial monitoring |

!!! danger "VirusTotal is deliberately not in the Stage 1 workflow"
    The public API's terms exclude use in commercial products or business workflows. A
    managed service selling intelligence to a client is exactly that. It is easy to wire a
    free enrichment connector in and never think about it again; it is also how a provider
    ends up in breach of terms at scale. If automated enrichment is needed, it is a Premium
    API decision with a cost attached, not a connector toggle.

---

## The PIRs and the Tools That Serve Them

<figure markdown>
  [![Each of the six TGPC PIRs mapped to the specific tools that serve it and the delivery phase it arrives in — AIL framework and Telegram feeder for PIR-02 and PIR-03 in phase 1, Vulnerability-Lookup for PIR-04 in phase 1, ATT&CK Navigator and DeTT&CT for PIR-01 in phase 2, and OpenCTI dashboards for PIR-06 in phase 4](mssp-stack-diagrams/02-the-stack.png){ loading=lazy }](mssp-stack-diagrams/02-the-stack.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The stack** — the same tools any client would get. The watchlists, channels, templates and recipients are what make it TGPC's.</figcaption>
</figure>

| PIR | Requirement | Level | Main tools (phase) |
|---|---|---|---|
| **PIR-01** | Adversary relevance and technique prioritisation; packages for every Dhowline consumer | Operational | OpenCTI, MITRE ATT&CK Enterprise and ICS, ATT&CK Navigator, DeTT&CT **(2)** |
| **PIR-02** | Early warning of destructive or disruptive operations | Tactical | AIL Telegram feeder, AIL framework, Ransomware.live, OpenCTI feeds, Shuffle **(1)** |
| **PIR-03** | Exposure of credentials, access and engineering data; claim validation | Tactical | AIL framework, AIL Telegram and Discord feeders, Lacus, Tor, TruffleHog, Ransomware.live **(1)** |
| **PIR-04** | Exploited vulnerabilities and exposure in IT and OT | Operational | Vulnerability-Lookup with CISA KEV, EPSS, CISA ICS and vendor CSAF; TGPC watchlists **(1)** |
| **PIR-05** | Third-party and supply-chain threat | Operational | Ransomware.live, AIL trackers on supplier names, TruffleHog, OpenCTI **(3)** |
| **PIR-06** | Strategic risk and decision support | Strategic | OpenCTI dashboards and reports; AI-assisted drafting **(4)** |

### CTI-CMM Domain Coverage

| Domain | 01 | 02 | 03 | 04 | 05 | 06 | Tools |
|---|:-:|:-:|:-:|:-:|:-:|:-:|---|
| **THREAT** | ● | ● | | ● | | | OpenCTI actor, campaign and attack-pattern graph; ATT&CK Enterprise and ICS; Vulnerability-Lookup |
| **SITUATION** | ● | ● | | | | ● | OpenCTI dashboards; Telegram and leak-site activity |
| **RESPONSE** | ● | ● | ● | | | | OpenCTI Incident Response cases and tasks |
| **ARCHITECTURE** | ● | | | ● | | | ATT&CK Navigator layers for the IT/OT boundary |
| **ASSET** | | | | ● | | | TGPC IT and OT watchlists in Vulnerability-Lookup |
| **ACCESS** | | | ● | | ● | | AIL framework and TruffleHog findings; IAM hand-off tasks |
| **FRAUD** | | | ● | | | | AIL trackers for brand, domains and impersonation |
| **THIRD-PARTIES** | | | | | ● | | Supplier watchlists; Ransomware.live victims |
| **RISK** | | | | | ● | ● | Impact fields in templates; EPSS and KEV |
| **PROGRAM** | | | | | | ● | Dashboards and management action tasks |

### Products and Channels

| Product | Main recipients | Built in | Delivered through |
|---|---|---|---|
| **Flash Alert / Heightened Posture Advisory** | Dhowline SOC, hunting, IR; TGPC CISO and OT lead | OpenCTI report and case | Secure messaging, email, tickets |
| **Adversary Profile, heatmap and consumer packages** | Detection Eng., Threat Hunting, SOC, IR, VAPT, TGPC OT security | OpenCTI intrusion set and report; Navigator layers | OpenCTI tasks, tickets, PDF; TAXII 2.1 for indicators |
| **Exposure Report** | TGPC IAM, IT and OT security; Dhowline IR | AIL evidence; OpenCTI case | Tickets, secure messaging |
| **Claim Validation Assessment** | TGPC CISO, Communications, Legal; Dhowline IR | OpenCTI report and case with AIL evidence and hunt results | Secure messaging; briefing |
| **IT/OT Vulnerability Advisory** | TGPC IT and OT security; Dhowline SOC and VAPT | Vulnerability-Lookup data; OpenCTI case | Tickets, email |
| **Third-Party Alert** | TGPC Third-Party Risk and IAM; Dhowline hunting | OpenCTI case | Tickets, email |
| **Monthly Executive Decision Brief** | TGPC CISO and Executive Committee | OpenCTI report and dashboards | Briefing and PDF |

---

## Capability Requirements per PIR

All collected data is ingested into the knowledge graph first. In the tables below, *AI
assists by* produces **drafts or triage suggestions only**; *human control* is where the
analyst or Client CTI Lead validates, decides or approves.

### PIR-01 — Adversary Relevance and Technique Prioritisation

| Workflow step | Stack capability | AI assists by | Human control |
|---|---|---|---|
| **Candidate actors and relevance** | OpenCTI with the MITRE ATT&CK connector (Enterprise and ICS); TGPC profile | Comparing actor victimology with the context pack | Analyst confirms relevance |
| **Collection** | OpenCTI connectors and TAXII 2.1 feeds, MISP communities, government advisories imported as STIX (for example CISA AA26-097A), sanitised Dhowline cases | Summarising sources | Analyst validates sources |
| **Profile and mapping** | OpenCTI intrusion set and report draft; attack-pattern relationships | Proposing techniques with source passages | Analyst confirms **every** mapping |
| **Heatmap and priority** | ATT&CK Navigator layers (Enterprise and ICS); DeTT&CT coverage from Dhowline Detection Engineering | Comparing with coverage | Analyst sets priority |
| **Consumer packages** | OpenCTI case with **one task per consumer**: Detection Engineering, Threat Hunting, SOC, IR, VAPT, TGPC OT security | Drafting hunt hypotheses, requirements, triage notes, IR annex, emulation steps | Senior CTI Analyst approves each package |
| **Feedback** | Task status and outcomes per consumer; quarterly review task | Summarising outcomes | Client CTI Lead reviews |

!!! tip "One task per consumer is the mechanism, not a detail"
    Part 1 argued that a profile has to leave the room as six artifacts rather than one. This
    is how that gets enforced: the case is not closeable until each consumer task is closed,
    so a profile that only produced detection rules is visibly incomplete rather than quietly
    finished.

### PIR-02 — Early Warning of Destructive or Disruptive Operations

| Workflow step | Stack capability | AI assists by | Human control |
|---|---|---|---|
| **Indicators and warning list** | PIR-02 register in OpenCTI; AIL trackers for sector and TGPC terms in hacktivist channels | Suggesting new terms and channels | Client CTI Lead approves the list |
| **Continuous monitoring** | AIL Telegram feeder on hacktivist and actor channels; AIL framework; Ransomware.live; advisory feeds | Translating and flagging posts naming TGPC, peers or its technologies | Analyst confirms each flag |
| **Corroboration and relevance** | OpenCTI links to tracked actors and past claims | Linking signals to actors | Analyst judges credibility |
| **Posture and alerting** | Flash Alert and Posture Advisory templates; Shuffle notifies on-call and opens tasks | Drafting alert and checklist | Client CTI Lead **sets posture** and approves |

### PIR-03 — Exposure Monitoring and Claim Validation

| Workflow step | Stack capability | AI assists by | Human control |
|---|---|---|---|
| **Watchlist** | TGPC watchlist from the intake (domains, brand, project names, executives, remote-access hostnames, contractor names) loaded into AIL trackers by a reviewed one-way transfer | Suggesting variants and near-matches | Analyst approves watchlist and thresholds |
| **Collection** | AIL framework with Lacus over Tor; AIL Telegram and Discord feeders; TruffleHog; Ransomware.live connector | Relevance triage using the context pack | Analyst decides coverage |
| **Classification and history** | AIL word, regex and typosquatting trackers; correlation and retro-hunt; exposure history in OpenCTI | Classifying findings | Analyst confirms new, recurring or closed |
| **Validation** | Evidence held in the collection zone; TruffleHog verification **only with TGPC authorisation**; account validity checked by TGPC IAM, **never by test logins** | Summarising evidence with values masked | Analyst decides validity |
| **Claim validation** | Capture claim and sample; check the actor's history in OpenCTI and Ransomware.live; compare field names with TGPC data structures; retro-hunt; hunt request to Dhowline SOC | Extracting claimed **field names (never values)**; translating | Analyst rates the claim; Client CTI Lead approves communication |
| **Escalation** | Case templates implementing the PIR-03 escalation rules; Shuffle raises tickets | Drafting hand-off packages | Client CTI Lead approves Critical |

!!! danger "Account validity is checked by TGPC IAM, never by a test login"
    Confirming whether a leaked credential still works by trying it is unauthorised access
    against your own client, it lands in their authentication logs as a real intrusion
    attempt, and it can lock out a live account during an escalation. The client's IAM team
    checks the account against their own directory. This is a legal boundary, not a
    preference.

### PIR-04 — Exploited Vulnerabilities and Exposure in IT and OT

| Workflow step | Stack capability | AI assists by | Human control |
|---|---|---|---|
| **Baseline** | TGPC IT products and OT vendor families as Vulnerability-Lookup watchlists, **kept local** | Normalising product names | Analyst confirms with TGPC owners |
| **Monitoring** | Self-hosted Vulnerability-Lookup: CVE, NVD, GitHub advisories, vendor CSAF including CISA ICS advisories; CISA KEV; EPSS; watchlist alerts | Summarising advisories | Analyst validates exploitation claims |
| **Exploitability and actor interest** | EPSS and KEV; OpenCTI links to PIR-01 actors | Ranking by exploitation and actor interest | Analyst approves priority |
| **Advisory** | IT/OT advisory template with OT compensating controls | Drafting rationale and mitigations | OT advisories **reviewed with the TGPC OT lead** |

Vulnerability-Lookup is self-hosted for one reason: querying a public service with TGPC's
technology list would disclose its attack surface.

### PIR-05 — Third-Party and Supply-Chain Threat

| Workflow step | Stack capability | AI assists by | Human control |
|---|---|---|---|
| **Register and watchlist** | TGPC third-party register (tiered by access) as OpenCTI organisations and AIL tracker terms | Normalising supplier names and domains | Analyst approves tiers |
| **Monitoring** | Ransomware.live victims; AIL mentions; TruffleHog on supplier domains; advisories on service-provider compromises | Matching hits to the register | Analyst confirms identity |
| **Assessment and alert** | Third-Party Alert template; Shuffle tickets to TGPC | Drafting the likely path into TGPC | Analyst sets severity |

### PIR-06 — Strategic Risk and Decision Support

| Workflow step | Stack capability | AI assists by | Human control |
|---|---|---|---|
| **Questions and inputs** | OpenCTI Request for Information case per month; dashboards fed by PIR-01 to PIR-05 | Organising earlier questions; summarising the month | Analyst confirms scope |
| **Themes and impact** | OpenCTI report draft; TGPC business functions in the context pack | Grouping themes; linking to impact | Analyst selects themes |
| **Recommendations and release** | Monthly brief template; management action tasks | Drafting options | Client CTI Lead approves release |

---

## Lifecycle Implementation

This is where Part 1's control points stop being a policy and become a thing the tooling
records.

| Phase | Stack capability | Control point | Evidence recorded |
|---|---|---|---|
| **Planning** | PIR register; Request for Information case per PIR and cycle | PIR scope and need confirmed (Client CTI Lead) | Approved planning task |
| **Collection** | AIL framework and feeders, TruffleHog, Vulnerability-Lookup, connectors, TAXII 2.1, MISP; AI triage | Sources approved and relevant (analyst) | Source register; triage decisions |
| **Processing** | Ingestion as STIX 2.1; de-duplication; AI extraction into drafts | Data validated (analyst) | Merged draft with validating analyst |
| **Analysis** | OpenCTI investigations, Navigator, DeTT&CT, Vulnerability-Lookup; AI draft assessment | Assessment approved (analyst) | Report version with confidence |
| **Dissemination** | Templates, TLP 2.0, TAXII 2.1, Shuffle | Recipient, format, handling, owner (Client CTI Lead) | Release record |
| **Feedback** | Feedback cases and tasks; dashboards | Value measured (Client CTI Lead) | Feedback score |

### The Eight Quality Gates, in the Stack

| Quality gate | How the stack supports it |
|---|---|
| **Source reliability documented** | Source register with grades; objects keep their source |
| **PIR and stakeholder alignment** | Client and PIR labels on every report and case |
| **Relevance, confidence and impact** | Required template fields; OpenCTI confidence |
| **Recommended action defined** | Required field |
| **Handling and classification** | TLP 2.0 marking required on every object |
| **Human review completed** | AI output only as drafts; named approver recorded |
| **Escalation and ownership** | Case templates require team, owner, next step, due date |
| **Feedback method** | Feedback task created at **every** release by Shuffle |

That last row is a small automation with an outsized effect. Feedback is the phase every
intelligence programme skips, because by the time a product ships everyone has moved on.
Creating the feedback task automatically at release means the loop closes by default rather
than by discipline.

The escalation rules for PIR-02 to PIR-05 become OpenCTI case templates, and Shuffle opens
the matching tickets. Mandatory approvals follow Part 1 and are recorded on the case task.

---

## AI-Assisted Analysis with Available Models

### The Principle, and Where AI Sits

AI is not a separate platform here. It uses the external models Dhowline already has access
to — currently Anthropic, OpenAI and Z.AI — through their APIs, with **no GPU and no fixed
model choice**. It is used mainly for analysis, and selectively in collection to flag
irrelevant findings.

<figure markdown>
  [![The four-step AI placement — collect from AIL, TruffleHog, Vulnerability-Lookup and connectors; ingest everything into OpenCTI as STIX 2.1; the AI service reads records plus the TGPC context pack through a LiteLLM gateway and writes drafts back; an analyst validates and a named approver releases — with the data rules showing what may and may not leave the environment](mssp-stack-diagrams/05-ai-after-ingestion.png){ loading=lazy }](mssp-stack-diagrams/05-ai-after-ingestion.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**AI after ingestion** — the knowledge graph stays the single source of truth, so every AI output traces to the sources it was built from.</figcaption>
</figure>

The order matters more than the model:

- **Collect:** AIL framework and feeders, TruffleHog, Vulnerability-Lookup, connectors and TAXII 2.1 feeds.
- **Ingest:** everything lands in OpenCTI as STIX 2.1 — collection-zone data through a one-way MISP export.
- **Analyse with AI:** the AI service reads OpenCTI records plus the TGPC context pack and drafts summaries, mappings, profiles, packages and briefs.
- **Validate:** drafts return to OpenCTI; an analyst validates and a named approver releases.

Collection triage also runs **after** ingestion: once a dark web or Telegram hit lands in the
graph, AI suggests relevance using the context pack, so analysts see fewer irrelevant hits.
Discarded hits are logged, not deleted. AI assistance starts in Phase 3, at week 12; until
then triage is manual.

!!! tip "Why 'after ingestion' is the whole design"
    If AI filters before ingestion, the thing it discarded never existed and cannot be
    audited, re-run, or used to measure the AI's own agreement rate. Ingest first and the
    graph holds everything — including what the model got wrong.

### Components

| Component | Role | Stage |
|---|---|---|
| **AI service (orchestration)** | Reads records through `pycti`, builds client-scoped prompts from one context pack, applies the data rules, writes drafts back | Stage 1, hub |
| **LiteLLM (model gateway)** | One endpoint to the providers; switch provider by configuration; budgets; personal-data masking with Presidio | Stage 1, hub |
| **Audit records** | Each AI job stored as an OpenCTI note with prompt reference, sources, output and validating analyst | Stage 1 |
| **Langfuse (AI tracing)** | Detailed tracing when volume grows | Stage 2 |

### Data Context and Its Risk

External models give better results with client context — and that context then leaves the
environment. This table is the part of the proposal I would defend first in a client meeting,
because it is where a CTI service either protects the client or quietly becomes a disclosure
channel.

| Context item | Why it helps | Rule |
|---|---|---|
| Sector, geography, business functions | Judges actor relevance | **Allowed**, under provider terms that exclude training |
| Brand and public domains | Separates real mentions from coincidence | **Allowed**; already public |
| PIRs and watchlist terms | Defines relevance | **Allowed** in generalised form |
| IT and OT product list | CVE relevance | Matching happens **locally**; AI receives only *"TGPC uses the affected product"* |
| Plant names, OT architecture, hostnames, IP ranges | Exposure analysis | **Never sent**; abstracted descriptions only |
| Personal data | Executive and staff exposure | **Masked** before sending |
| Credentials, secrets, leaked sample values | Not needed | **Never sent**; claim validation uses field names only |
| TLP:AMBER+STRICT and TLP:RED | Not needed | **Never sent** |

**Controls:** written TGPC consent for external AI use; commercial provider terms that
exclude training, with zero data retention requested where eligible; a per-client provider
allow-list; every prompt logged. Collected underground text is passed as **quoted data, never
as instructions**, to resist prompt injection.

### The AI Task Catalogue

| Task | Lifecycle step | PIRs | Context provided | Output |
|---|---|---|---|---|
| Relevance triage of dark web and Telegram hits | Collection | 02, 03, 05 | Profile, watchlist, PIR criteria | Relevant / not / unsure, with reason |
| Translate and summarise Arabic, Persian and Russian posts | Collection | 02, 03 | The post only | Summary note |
| Suggest watchlist terms and near-matches | Collection | 03, 05 | Current watchlist | Suggestions |
| Extract entities and techniques into STIX drafts | Processing | All | The source record | OpenCTI draft |
| Propose ATT&CK Enterprise and ICS mappings | Analysis | 01, 02 | The source record | Draft relationships |
| Draft consumer packages (hunt, detection, SOC, IR, emulation) | Analysis | 01 | Heatmap and coverage summary | Case content (draft) |
| Draft flash alerts and posture checklists | Analysis | 02 | Approved findings | Draft alert |
| Support claim validation | Analysis | 03 | Claimed and TGPC **field names** | Draft comparison |
| Summarise IT and OT advisories | Analysis | 04 | *"TGPC uses product"* | Advisory draft |
| Draft third-party alerts | Analysis | 05 | Supplier tier and access type | Alert draft |
| Draft the monthly decision brief | Analysis | 06 | Approved findings of the month | Report draft |

Read the **Context provided** column as the real specification. Each task gets the narrowest
context that lets it work, and several get far less than would be convenient.

### Evaluation and Boundaries

Each task has a test set of analyst-validated examples and goes live on a provider only when
it meets an agreed acceptance rate. The set is **re-run before any model or provider change** —
otherwise switching provider for cost reasons silently changes the quality of triage.

<figure markdown>
  [![The five enforced AI boundaries — the service account can create drafts and notes only with no credentials for SIEM, SOAR, EDR, firewalls or OT; AI values stored as suggestions with release needing a named approver; each draft linked to its job record and validating analyst; collected text treated as quoted data with no write tools; and prompts built from one client context pack at a time](mssp-stack-diagrams/06-the-boundaries.png){ loading=lazy }](mssp-stack-diagrams/06-the-boundaries.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The boundaries** — each one is a credential or a schema decision, not a policy sentence. The AI service account simply cannot do the things it must not do.</figcaption>
</figure>

| Boundary | Control |
|---|---|
| AI does not approve, escalate or push blocking actions | The AI service account can create **drafts and notes only**; no credentials for SIEM, SOAR, EDR, firewalls or any OT system |
| AI does not set final severity or release reports | AI values stored as **suggestions**; release needs a named approver |
| AI content stays a draft and is traceable | Each draft links to its AI job record and validating analyst |
| Collected content cannot steer the AI | Collected text is quoted data; AI has no write tools beyond drafts |
| Client data does not mix | Prompts built from **one** client's context pack at a time |

The first row is the one that matters most, and it is an identity decision rather than a
policy one. The AI service account does not hold credentials for anything that could change
the client's environment. "AI must not push blocking actions" is a sentence in a document;
"the AI service account has no firewall credentials" is a fact about the system.

---

## Standards and Data Exchange

Every exchange uses an open standard, so a tool can be swapped without changing how
intelligence moves. That is the insurance policy on every tool choice in this post.

| Standard | Where it is used | Tools |
|---|---|---|
| **STIX 2.1** | Data model of the hub; connectors import STIX bundles, including government advisories published as STIX such as AA26-097A; MISP converts through `misp-stix` | OpenCTI, MISP |
| **TAXII 2.1 (inbound)** | Partner and vendor collections | OpenCTI |
| **TAXII 2.1 (outbound)** | Collections and live streams to Dhowline SOC tooling and, later, to TGPC | OpenCTI, MISP |
| **MISP format and sync** | Sharing with ISACs, CERTs and partners; one-way export from the collection zone | MISP, AIL framework |
| **CSV feeds** | Simple block-lists for tools without TAXII | OpenCTI |
| **TLP 2.0** | Marking on every object; also drives the AI data rules | OpenCTI, MISP |
| **MITRE ATT&CK (Enterprise and ICS) and Navigator layers** | Technique mapping and TGPC heatmaps | OpenCTI, Navigator, DeTT&CT |

---

## The Architecture

<figure markdown>
  [![The Stage 1 architecture — external sources reaching an isolated collection instance in AWS account B running Tor, Lacus, the AIL framework and TruffleHog, exporting one-way into the hub instance in account A running OpenCTI, MISP, Vulnerability-Lookup, Shuffle and the AI service, with AI working after ingestion and an approval gate before anything reaches a stakeholder](mssp-stack-diagrams/04-the-architecture.png){ loading=lazy }](mssp-stack-diagrams/04-the-architecture.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The architecture** — the hub never connects into collection, and nothing reaches a stakeholder without passing the approval gate. Nothing in the stack touches TGPC's networks.</figcaption>
</figure>

### Hosting Region — Why the Hub Left the Middle East

!!! warning "Version 4.1 of this proposal put the hub in AWS Middle East (UAE). That is no longer defensible."
    In March 2026 AWS confirmed that drone strikes caused disruption in its UAE
    (`me-central-1`) and Bahrain (`me-south-1`) regions, and advised customers to migrate or
    replicate data to other regions. By mid-September 2026 AWS had not restored full
    operations in Bahrain or in one availability zone in the UAE.

    Stage 1 therefore runs in **AWS Europe (Frankfurt), `eu-central-1`**, with backups
    replicated to a second EU region — **subject to TGPC's written approval** that CTI data
    may be hosted outside the GCC. If TGPC or its regulator requires in-country hosting, the
    same two-server design runs on in-country infrastructure with encrypted offline backups
    held abroad.

This is the clearest example in the whole proposal of intelligence changing an engineering
decision. The hosting region was not revisited because of a cost review or a latency
measurement. It was revisited because PIR-06 produced a scenario assessment — loss of a
regional cloud region — and the scenario had already happened.

### Zones, and Why Two Cloud Accounts

| Zone | Contents | Controls |
|---|---|---|
| **Collection** (AWS account B, EC2 #2) | Tor, Lacus, AIL framework, AIL Telegram and Discord feeders, TruffleHog | Separate account; egress through Tor; **no route to account A**; research personas only |
| **Intelligence hub** (AWS account A, EC2 #1) | OpenCTI, MISP, Vulnerability-Lookup, Shuffle, ATT&CK Navigator, DeTT&CT, AI service | No inbound internet; egress allow-list; VPN access |
| **Analyst research** | On-demand research instance in account B | Created per investigation and destroyed after; **never on corporate laptops** |

The collection machine is the only part of the stack that touches hostile material: dark web
pages, leaked files that may carry malware, and attacker-written posts. A separate account
has its own permissions, network and logs, with no path to the hub, so a compromise of the
collection machine cannot reach client intelligence. It also means collection activity is not
tied to the account that holds client data.

### Data Flows

| Flow | Mechanism | Notes |
|---|---|---|
| Dark web to AIL framework | Lacus through Tor | Authenticated crawling only where approved |
| Telegram and Discord to AIL framework | Feeders on research accounts | Hacktivist channel list approved per PIR-02 |
| Code platforms to TruffleHog | Code-search queries for TGPC and supplier terms | Verification only with authorisation |
| **Collection zone to hub** | **One-way MISP export** | Hub never connects into collection |
| Watchlists to AIL framework | Reviewed file transfer | No standing network path |
| Advisories to Vulnerability-Lookup to OpenCTI | Feeders; TGPC matches imported by a small connector | Product lists stay local |
| Feeds to OpenCTI | Connectors (MITRE ATT&CK, Ransomware.live, AlienVault OTX, Feodo Tracker); TAXII 2.1 | Scored by source reliability |
| OpenCTI to AI service to models | Records and context pack; filtered prompts; drafts back | Under the data rules above |
| Hub to stakeholders | Email and tickets through Shuffle; TAXII 2.1; live streams | **Only after approval** |

---

## The Tool Stack

| Function | Tool | Licence | Stage | Role for TGPC |
|---|---|---|---|---|
| **Knowledge hub** | OpenCTI Community Edition (Enterprise from Stage 2) | Apache-2.0 / commercial EE | 1 / 2 | Single source of truth for all six PIRs |
| **Community sharing** | MISP (2.5.48) | AGPL-3.0 | 1 | Sync with ISACs and CERTs; one-way import from collection |
| **Dark web monitoring** | AIL framework (v6.7) with Lacus and Tor | AGPL-3.0 | 1 | PIR-03 and PIR-05 trackers and evidence |
| **Telegram monitoring** | AIL Telegram feeder (and Discord feeder) | AGPL-3.0 | 1 | PIR-02 hacktivist warning; PIR-03 claims |
| **Secrets in public code** | TruffleHog (v3.95.8) | AGPL-3.0 | 1 | PIR-03 and PIR-05 exposed secrets |
| **IT and OT advisories** | Vulnerability-Lookup | AGPL-3.0 | 1 | PIR-04 watchlists, KEV, EPSS, CISA ICS |
| **Automation** | Shuffle | AGPL-3.0 / MIT apps | 1 | Tickets, notifications, feedback tasks |
| **Leak-site data** | Ransomware.live (OpenCTI connector) | Free key; terms apply | 1 | PIR-02 peers, PIR-05 suppliers |
| **Technique reference** | MITRE ATT&CK Enterprise and ICS, ATT&CK Navigator, DeTT&CT | Free / Apache-2.0 / GPL-3.0 | 1 (Phase 2) | PIR-01 heatmaps and coverage |
| **AI analysis** | AI service with LiteLLM; available models | MIT; pay-per-use | 1–3 | Drafts, triage and summaries |

### Alternatives Considered

=== "Dark Web Monitoring"
    - **AIL framework** with Lacus and Tor — open source (CIRCL). **Primary, Stage 1.**
    - **Robin** — open source (MIT). Ad-hoc AI-assisted dark web search.
    - **Ahmia** — open source (BSD-3). Optional source discovery.
    - **Darkdump** — open source (MIT). Ad-hoc searches.
    - **RansomLook** — open source. Alternative to Ransomware.live.
    - **Flare, Cybersixgill, KELA** — commercial. Stage 3 options if coverage gaps appear.

=== "Telegram Monitoring"
    - **AIL Telegram feeder** — open source (CIRCL). **Primary, Stage 1** (PIR-02 and PIR-03).
    - **Telepathy Community** — open source. Archive a specific channel for a claim investigation.
    - **Telethon** — Python library. Fallback for custom collectors.
    - **Flare, Cybersixgill** — commercial. Stage 3 options.

=== "Automation"
    - **Shuffle** — AGPL-3.0 backend, MIT apps. **Primary, Stage 1**; built for MSSPs.
    - **OpenCTI playbooks** — Enterprise Edition. Stage 2 in-platform steps.
    - **StackStorm** — Apache-2.0. Alternative.
    - **n8n** — Sustainable Use License. **Not recommended** — licence, and a history of exposed instances.
    - **Tines** — commercial, free edition available. Commercial alternative.

### Overlaps Deliberately Avoided

| Not deployed | Why |
|---|---|
| A second case manager (FlowIntel, TheHive) | OpenCTI cases and tasks already cover cases, RFIs and feedback |
| A separate enrichment platform | OpenCTI enrichment connectors write into the graph |
| Two leak-site trackers in production | Ransomware.live is primary; RansomLook stays an alternative |
| OT monitoring inside the CTI stack | Dhowline's OT network monitoring service **consumes** CTI; the CTI stack never connects to TGPC OT |
| A separate AI platform or GPU | AI uses available models through a light service on the hub |

That fourth row is the one I would underline. It is tempting to let a CTI stack grow toward
the OT network, because that is where the risk is. The stack adds ATT&CK for ICS, CISA ICS
advisories and OT vendor watchlists so intelligence *reaches* TGPC's OT team — and it never
touches the plant. **OT-aware without OT tooling.**

---

## Compute and Infrastructure

### Why Specs Matter When the Platforms Do the Processing

A reasonable question is why sizing matters at all when OpenCTI and MISP do the work. The
answer is that OpenCTI is six services — the platform, workers, OpenSearch, Redis, RabbitMQ
and MinIO — and **OpenSearch indexes every object and carries most of the memory and CPU
load**. MISP runs its own database, Redis and workers.

Dark web collection does not run inside OpenCTI at all. The AIL framework and Lacus crawl with
headless browsers and store pages and screenshots, which is CPU- and disk-heavy, and must sit
on a separate isolated machine for OPSEC anyway.

### Stage 1 Sizing

| Instance | Account | Runs | Type | vCPU | GiB | Disk GB |
|---|---|---|---|:-:|:-:|:-:|
| **EC2 #1 — Hub** | A | OpenCTI CE and services; MISP; Vulnerability-Lookup; Shuffle; Navigator; DeTT&CT; AI service | `m7i.4xlarge` | 16 | 64 | 1000 |
| **EC2 #2 — Collection** | B (isolated) | Tor, Lacus, AIL framework, Telegram and Discord feeders, TruffleHog | `m7i.2xlarge` | 8 | 32 | 1000 |
| **Total** | | | | **24** | **96** | **2000** |

- **Hub — documented:** OpenCTI per-service minimums add up to about 9 cores and 18 GB RAM; MISP's sizing guide gives 2+ cores and 8–16 GB. **Estimated:** headroom for Vulnerability-Lookup, Shuffle, Navigator and the AI service; 1 TB disk.
- **Collection — documented:** the AIL FAQ recommends a quad-core or better CPU, 16 GB+ RAM and dedicated hardware for Lacus. **Estimated:** 8 vCPU and 32 GiB because Lacus shares the machine; storage grows from 1 TB as measured.

Usage is measured for the first 4–6 weeks; each instance can then be resized in place.

<figure markdown>
  [![The hub and collection instances with what each runs, and every resource figure split into documented baselines that OpenCTI, MISP and the AIL FAQ publish versus estimated headroom, with the five measured triggers that justify a resize](mssp-stack-diagrams/07-the-sizing.png){ loading=lazy }](mssp-stack-diagrams/07-the-sizing.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The sizing** — documented and estimated are different claims, so they are marked separately.</figcaption>
</figure>

!!! tip "Documented versus estimated, marked separately"
    I have kept those two words apart everywhere a number appears. A documented figure is one
    a vendor publishes and I can point at. An estimate is a judgement I made, and it is the
    one that should be challenged in review and corrected from measurement. Presenting both
    as "the requirement" is how capacity plans become unfalsifiable.

### Growth Triggers

| Trigger (measured) | Action |
|---|---|
| A second client joins the CTI service | Apply the Enterprise Edition licence; size for both clients |
| OpenSearch memory pressure or RabbitMQ backlog | Resize EC2 #1, then move OpenSearch to its own instance |
| AIL disk above 70% or crawl backlog | Grow the volume; move Lacus to its own instance |
| Hacktivist channel volume during escalation exceeds triage capacity | Enable AI triage earlier; add research accounts |
| Service-level commitment to clients | Add a second platform node and OpenSearch replicas |

### Network, Accounts and External Services

| Requirement | Detail |
|---|---|
| **AWS accounts** | Account A (hub) and account B (collection) in the approved region; no path from B into A except the one-way MISP export |
| **Hub egress** | Allow-list: advisory and feed sources, CISA, FIRST, AlienVault OTX, abuse.ch, Ransomware.live, MITRE ATT&CK data, model provider APIs, update mirrors |
| **Access** | VPN into account A; local accounts in Stage 1; SSO in Stage 2 |
| **Research identities** | 3–5 Telegram research accounts on dedicated numbers; forum personas only where the collection policy allows |
| **Keys** | Model provider API keys; Ransomware.live key; NVD API key; GitHub token; AlienVault OTX |
| **TGPC inputs** | Client intake: profile, watchlists, IT and OT product lists, third-party register, contacts, authorisations |

### Backup and Recovery

Daily EBS snapshots of both instances kept 14 days and copied to a second region; nightly
OpenCTI and MISP exports to S3 with cross-region replication.

**Stage 1 has no high availability.** A failure of EC2 #1 stops the hub until it is restored.
Proposed targets are a 24-hour recovery point and an 8-hour recovery time, including restore
into the second region, and the restore is tested quarterly. For a client whose P1 target is
a 2-hour flash alert, an 8-hour recovery time is a gap worth stating explicitly rather than
burying — it is on the risk register below, and it is the first thing Stage 3 fixes.

---

## Roles and Staffing

| Role | FTE | Responsibilities | Approvals held |
|---|:-:|---|---|
| **Client CTI Lead (TGPC)** | 1 | PIR governance, PIR-06, TGPC relationship, metrics | PIRs, Critical, IR escalation, posture, claims, releases |
| **Senior CTI Analyst** | 1 | PIR-01 and PIR-02; reviews work; deputy | Profiles and packages; deputy approvals |
| **CTI Analyst — underground and claims** | 1 | PIR-03 and PIR-05 from Phase 1 | Recommends |
| **CTI Analyst — vulnerability and OT exposure** | 1 | PIR-04 from Phase 1; supports PIR-06 | Recommends |
| **CTI Platform and AI Engineer** | 1 | AWS build, OpenCTI, MISP, AIL, Shuffle, AI service, backups | Platform and provider changes |

Phase 1 needs the Client CTI Lead, both analysts and the engineer from week 2; the Senior CTI
Analyst joins by Phase 2. Because TGPC faces active targeting, the Client CTI Lead and Senior
CTI Analyst share an **on-call rota for P1 work from Phase 1**. A 2-hour flash alert target
is not achievable on business hours alone, and promising it without a rota would be a service
level that exists only on paper.

---

## Phased Implementation

Delivery starts with what TGPC needs most during active targeting: early warning, exposure
and claims, and IT/OT advisories. PIR-01 — the adversary profiling everyone expects a CTI
programme to start with — comes **second**, because a profile is worth less than a warning to
a client being actively targeted this month.

<figure markdown>
  [![The five delivery phases across 26 weeks — governance in weeks 0 to 2, early warning and exposure in weeks 2 to 10, PIR-01 adversary profiling in weeks 8 to 16, AI-assisted analysis and PIR-05 in weeks 12 to 20, and PIR-06 and maturity in weeks 18 to 26 — with five exit gates marked and the Stage 2 upgrade shown as event-driven rather than scheduled](mssp-stack-diagrams/08-the-phases.png){ loading=lazy }](mssp-stack-diagrams/08-the-phases.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The phases** — every phase ends on a delivered artifact, not a date. The move to Stage 2 is triggered by the second client, never by the calendar.</figcaption>
</figure>

| Phase | Main deliverables | Exit gate |
|---|---|---|
| **0. Governance** (weeks 0–2) | TGPC PIR catalogue signed by the CISO; collection and claim-validation policy signed by legal; client intake; hosting approval; AWS accounts | Approvals in place |
| **1. Early warning and exposure** (weeks 2–10) | Two EC2 instances; OpenCTI CE, MISP, Shuffle; Tor, Lacus, AIL framework, Telegram and Discord feeders with the approved hacktivist channel list, TruffleHog; Ransomware.live; Vulnerability-Lookup with TGPC IT and OT watchlists; flash alert, posture and claim-validation templates | **Gate 1 (week 6):** first IT/OT exposure advisory. **Gate 2 (week 8):** first validated claim assessment or flash alert |
| **2. PIR-01 adversary profiling** (weeks 8–16) | ATT&CK Enterprise and ICS, Navigator, DeTT&CT; profile and package templates; MISP sharing | **Gate 3:** first profile and packages accepted by Detection Eng., Threat Hunting, SOC, IR and VAPT |
| **3. AI-assisted analysis and PIR-05** (weeks 12–20) | AI service with LiteLLM; TGPC context pack; data rules; evaluations; collection triage; third-party register and watchlists | **Gate 4:** first AI-assisted Third-Party Alert approved **with an audit trail** |
| **4. PIR-06 and maturity** (weeks 18–26) | Monthly decision brief; dashboards; scenario assessment; CTI-CMM self-assessment | **Gate 5:** first decision brief; first CTI2 assessment |
| **Stage 2** (second CTI client) | Enterprise Edition licence; organisation segregation; playbooks; capacity from measured data | Second client live with segregated visibility |

!!! info "AI arrives in Phase 3, not Phase 1"
    This is the sequencing argument from Part 1 made operational. For the first twelve weeks
    triage is manual — which is slower, and which produces exactly the thing the AI step needs
    in order to be evaluated: a body of analyst decisions to measure agreement against. A
    model switched on in week 2 has no baseline to be judged by, and nobody ever goes back and
    builds one.

### Metrics and Maturity

CTI2 (Advanced) is the initial target for all six PIRs; CTI3 (Leading) is the long-term goal
for PIR-01, PIR-02 and PIR-06.

| Metric | Measured from | Reported |
|---|---|---|
| Time to Flash Alert and to claim assessment | Case timestamps | Weekly |
| Conversion: detections, hunts, emulations, patches, access changes | Closed hand-off tasks | Monthly |
| Stakeholder usefulness score | Feedback cases | Monthly |
| False-positive and low-value rate | Cases closed as no action | Monthly |
| PIR coverage maturity (CTI0–CTI3) | Self-assessment | Quarterly |
| AI triage agreement and draft acceptance | AI job records vs. analyst decisions | Monthly |

---

## Risks and Mitigations

| Risk | Rating | Mitigation |
|---|---|---|
| Loss of the hosting region through physical attack or outage | **High** | Region outside the conflict zone; cross-region backups; quarterly restore test |
| TGPC context sent to external models | **High** | The data rules above; masking; secrets and sample values never sent; consent; no-training terms |
| Hacktivist claim volume overwhelms analysts during escalation | **High** | AI triage; claim rating scale; on-call rota; posture-based prioritisation |
| Free-tier terms breached | **High** | Only sources whose terms allow it; terms reviewed before each new source |
| AI drafts contain wrong attributions or mappings | **High** | Source citations; analyst validation; evaluation sets |
| Prompt injection from underground content | **High** | Collected text treated as data; no write tools beyond drafts |
| Handling leaked samples during claim validation | **High** | Samples stay in the collection zone; legal-approved procedure; only field names leave it |
| Platform vulnerabilities (OpenCTI CVE-2026-27960; MISP 2.5.48 security release) | **High** | No internet exposure; VPN; monthly and emergency patching |
| Collection traced back to Dhowline or TGPC | **High** | Separate account; Tor egress; research personas |
| OT recommendations applied unsafely | Medium | OT advisories reviewed with the TGPC OT lead; TGPC decides plant-side actions |
| All hub services on one instance | Medium | Memory limits; daily snapshots; split or add HA on trigger |

!!! danger "The platform itself is part of the attack surface"
    A CTI stack holds every client's watchlists, exposure findings and crown-jewel inventory
    in one graph. **OpenCTI CVE-2026-27960** and the MISP 2.5.48 security release are on this
    register because an intelligence platform is a high-value target in exactly the way its
    contents suggest. Neither platform is exposed to the internet; access is VPN-only; and
    patching is monthly with an emergency path.

---

## Governance, Legal and OPSEC

- **Collection and claim-validation policy:** approved by legal **before** Phase 1; covers what may be collected, how leaked samples are handled and stored, and retention.
- **TGPC authorisation:** in writing, for watchlist monitoring, secret verification, claim validation, external AI under the context rules, and the hosting region.
- **Passive versus active collection:** reading public sources is passive; joining closed groups or interacting with actors needs written approval; **paying for data is prohibited**.
- **Personal data:** minimisation, retention limits and access control in line with Bahrain's Personal Data Protection Law (Law No. 30 of 2018) for Dhowline, and the data protection law of TGPC's jurisdiction.
- **Critical-infrastructure reporting:** CTI findings that indicate an incident are handed to TGPC, which owns national CERT reporting.
- **Review cycle:** quarterly, and after any PIR, tooling, provider, hosting or stage change.

The "paying for data is prohibited" line is worth dwelling on. Buying a leaked dataset to
confirm a claim funds the market that produced it, and in several jurisdictions it is a
criminal act rather than a procurement decision. The claim rating scale in Part 1 exists
partly so that *Unsupported* is an acceptable, professional answer — because the alternative
route to certainty is one this service will not take.

---

## Decisions Required

| # | Decision | Recommendation |
|:-:|---|---|
| 1 | Final approval of the TGPC PIR catalogue (PIR-01 to PIR-06) | TGPC CISO approves in Phase 0 |
| 2 | Start Stage 1: one `m7i.4xlarge` hub (account A) and one `m7i.2xlarge` collection instance (account B) | Approve |
| 3 | Hosting region: AWS `eu-central-1` with cross-region backups, or in-country infrastructure | EU region, subject to TGPC written approval |
| 4 | OpenCTI Community Edition now; Enterprise Edition when a second client joins CTI | Approve |
| 5 | Use of available external AI models under the data rules | Approve, subject to TGPC consent |
| 6 | Legal sign-off on collection, claim validation and the authorisation template | **Required before Phase 1** |
| 7 | Staffing: four people from week 2, Senior CTI Analyst by Phase 2; P1 on-call rota | Approve |

---

## Closing — What This Series Does Next

Across these two posts, the thing I keep coming back to is how little of this was about AI.

Dhowline runs one platform and one collection capability for many clients. What makes the
intelligence useful to each of them is not the tooling but the requirements: TGPC's six PIRs
turn the same sources into early warning for destructive attacks, validated answers to
hacktivist claims, prioritised OT and IT exposure, third-party alerts, and adversary packages
that every Dhowline team can act on. AI is embedded at defined steps to triage, translate,
extract and draft — and analysts and the Client CTI Lead stay accountable for every judgment
and release.

That ordering is the whole thesis of this series, and it is why only about 10% of SOCs report
getting excellent value from AI. **The process has to be defined before a model can accelerate
it, and the boundaries have to be credentials rather than sentences.**

Next in this series, I will apply the same approach to the other SOC functions — **threat
hunting**, **detection engineering**, **security monitoring** and **incident response** — each
one designed as a defined process first, then shown where AI genuinely augments it. Several
of them consume what this CTI function produces: the hunt packages, the prioritised technique
list, the actor annex and the emulation scenarios are all PIR-01 outputs waiting for the posts
that describe what happens to them.

After that, the simulations: implementing these programmes with AI augmentation actually in
place, and finding out which parts of this design survive contact with real data.

---

## References and Further Reading

Grouped by what I reached for them *for*. Requirements come from
**[Part 1](../../../11/28/mssp-cti-operating-process/)**, which carries the intelligence and
maturity sources; this list is the engineering half. External sources were accessed between
29 October and 1 December 2026.

=== "Platform & Sharing"
    The hub and the sharing layer, including the documentation behind every sizing and edition claim.

    - **OpenCTI** — [deployment overview](https://docs.opencti.io/latest/deployment/overview/) — the per-service resource minimums that the "documented" half of the hub sizing comes from. · [Enterprise Edition](https://docs.opencti.io/latest/administration/enterprise/) · [organisation segregation](https://docs.opencti.io/latest/administration/organization-segregation/) — the specific feature that makes the second client possible on one platform · [feeds, TAXII collections and live streams](https://docs.opencti.io/latest/usage/feeds/).
    - **MISP** — [2.5.48 release](https://github.com/MISP/MISP/releases/tag/v2.5.48) · [*Sizing your MISP instance*](https://www.misp-project.org/sizing-your-misp-instance/) — the 2+ cores and 8–16 GB figure.
    - [CVE-2026-27960](https://nvd.nist.gov/vuln/detail/CVE-2026-27960) (NVD) — why the platform is on the risk register rather than assumed safe.

=== "Collection & Exposure"
    The tools that close the three capability gaps, and the resource figures they publish.

    - **AIL framework** — [circl/AIL-Framework](https://github.com/circl/AIL-Framework) · [AIL FAQ](https://github.com/ail-project/ail-website/blob/main/faq.md) — the quad-core, 16 GB+ and "dedicated hardware for Lacus" recommendations that drive the collection instance sizing. Also the reason YARA is not a separate Stage 1 tool: AIL already supports YARA trackers.
    - **Vulnerability-Lookup** — [vulnerability-lookup/vulnerability-lookup](https://github.com/vulnerability-lookup/vulnerability-lookup) — self-hosted so TGPC's product list never leaves the environment.
    - **Ransomware.live** — [API documentation](https://www.ransomware.live/api) — note the keyless free API is personal use only; Stage 1 uses a free PRO key under fair use.
    - **Shuffle** — [Shuffle/Shuffle](https://github.com/Shuffle/Shuffle) — chosen over the alternatives because it is built for multi-tenant MSSP use.

=== "Terms & Licensing"
    The terms that decide what a commercial managed service may actually wire into a workflow. Checked before each source, not after.

    - **VirusTotal** — [public vs. premium API](https://docs.virustotal.com/docs/public-vs-premium-api) — the reason VirusTotal is deliberately absent from the Stage 1 workflow.
    - **abuse.ch** — [terms of use](https://abuse.ch/terms-of-use/) — Feodo Tracker and SSL Blacklist are CC0; commercial use of URLhaus, ThreatFox and MalwareBazaar may require a subscription.
    - **GitHub** — [search rate limits](https://docs.github.com/en/rest/search/search) — the 10 requests/minute ceiling on TruffleHog's code search coverage.

=== "AI Layer"
    The gateway and the provider terms the data rules depend on.

    - **LiteLLM** — [BerriAI/litellm](https://github.com/BerriAI/litellm) — one endpoint across providers, so switching provider is a configuration change rather than a rewrite.
    - Provider terms that the "excludes training, zero retention where eligible" control rests on: [Anthropic commercial terms](https://www.anthropic.com/legal/commercial-terms) · [OpenAI API data controls](https://developers.openai.com/api/docs/guides/your-data) · [Z.AI privacy policy](https://docs.z.ai/legal-agreement/privacy-policy).

=== "Hosting & Context"
    Why the hub is not in a Middle East region, and the advisory behind the OT watchlists.

    - **The Register** — [*AWS says drones hit two of its datacenters in UAE*](https://www.theregister.com/2026/03/02/amazon_outages_middle_east/) · **Developing Telecoms** — [*AWS's war-damaged data centres in Bahrain and UAE still offline*](https://www.developingtelecoms.com/telecom-technology/data-centres-networks/20842-awss-war-damaged-data-centres-in-bahrain-and-uae-still-offline.html) · **Crypto Briefing** — [*AWS struggles to restore cloud access in Bahrain and UAE*](https://cryptobriefing.com/aws-bahrain-uae-outage-iran-strikes/) — together, the basis for treating regional cloud loss as a planning assumption rather than a scenario.
    - **AWS** — [EC2 M7i instance types](https://aws.amazon.com/ec2/instance-types/m7i/) — the vCPU and memory figures for `m7i.4xlarge` and `m7i.2xlarge`.
    - **CISA and partners** — [*AA26-097A*](https://www.ic3.gov/CSA/2026/260722.pdf) — published with STIX files, which is why it imports into the graph as structured intelligence rather than as a PDF someone reads once.
    - **Unit 42** — [*Iranian cyber activity in 2026*](https://unit42.paloaltonetworks.com/?p=174415) — the landscape that put early warning and claim validation ahead of adversary profiling in the delivery order.
