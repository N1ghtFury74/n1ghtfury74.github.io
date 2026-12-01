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
  - Supply Chain
  - Open Source
description: >
  Part 2 of the MSSP Functions series: the stack that makes the AI-augmented CTI process
  executable — OpenCTI, MISP, the AIL framework and Vulnerability-Lookup on two instances,
  AI working after ingestion under enforced data rules, staged on triggers.
---
# The MSSP Functions — Building the AI-Augmented CTI Stack (Part 2)

*A process with no stack is a document. A stack with no process is a feed subscription. This is the engineering half — what has to exist for the process in Part 1 to run with AI in it.*

<!-- more -->

!!! warning "Start With Part 1"
    This post assumes the six PIRs, the lifecycle and the approval chain from
    **[Part 1](../../../11/28/mssp-cti-operating-process/)**. Everything here exists to make
    those executable. Read that first, or the tool choices will look arbitrary — because
    without the requirements, they would be.

<div class="grid cards" markdown>

-   :material-numeric-1-circle: **Part 1 — The Process**

    ---

    The managed CTI service model, the AI-augmented lifecycle, TDS's profile, and the six
    PIRs that fall out of it.

    **Answers:** *what questions are we answering?* · *who decides?*

    [:octicons-arrow-left-24: Read Part 1](../../../11/28/mssp-cti-operating-process/)

-   :material-numeric-2-circle: **Part 2 — The Stack**

    ---

    The tooling, the architecture, where AI sits relative to the knowledge graph, and the
    phased delivery that gets there.

    **Answers:** *what do we build, and in what order?*

    **You are here.**

</div>

!!! abstract "At a Glance"
    - **This is Part 2 of two.** It covers *the build* — tools, architecture, AI placement, infrastructure and staging
    - **Part 1** covers *the process* — the service model, the lifecycle, the client profile and the six PIRs
    - **The arc here:** what is missing today → stage it on triggers → tools per PIR → where AI sits → **why OpenCTI collects and the model does not** → retrieval, MCP and how far an agent may go → the architecture → compute → phases → decisions
    - **The philosophy, stated once:** the knowledge graph is the collector and the system of record; the model is an assistant that validates and enriches what the graph already holds. Everything about retrieval, tools and agents follows from that
    - **Everything in Stage 1 is open source and free.** OpenCTI Community Edition, MISP, the AIL framework, Vulnerability-Lookup, Shuffle, TruffleHog. Only model usage is pay-per-use
    - **Bottom line:** two EC2 instances, 32 vCPU, 128 GiB, ~2 TB, **no GPU**, in a region outside the conflict zone. First exposure advisory in week 6, first validated claim in week 8, all six PIRs at CTI2 by week 26
    - **Read time:** ~45 minutes
    - **Audience:** CTI engineers and leads, security architects, anyone costing or building an intelligence platform
    - **Prerequisites:** Part 1. Familiarity with STIX/TAXII and containerised deployments helps

!!! quote ""
    **This stack has one job: to run the process in Part 1 with AI inside it, safely.** Every
    component below answers a requirement from that post. Where no requirement asks for
    something, it is not here — which is why there is no SIEM, no GPU and no second case
    manager.

??? abstract "Table of Contents — Part 2"
    1. **How to read this part** — and how every section maps back to Part 1
    2. **What has to exist** — the three capabilities the PIRs depend on and that do not exist today
    3. **Start small, grow on a trigger** — three stages, Community Edition first, free sources first
    4. **The PIRs and the tools that serve them**
    5. **Lifecycle implementation** — where Part 1's control points and quality gates live in the tooling
    6. **AI-assisted analysis** — after ingestion, on available models, under enforced data rules
        - *OpenCTI collects, the model does not* — the eight guarantees, and the limits behind the decision
        - *Retrieval* — scope, traversal, hybrid search, reranking, budget, grounding
        - *Tools, MCP and agents* — the tool list as the permission boundary, and the bounded loop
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

I have kept the mapping explicit throughout — every tool traces to a PIR, every control point
traces to a Part 1 gate, and every resource number is marked as either **documented** (a
figure a vendor publishes) or **estimated** (a judgement I made and am accountable for).

!!! info "How this post answers Part 1"
    | Part 1 requirement | What is built here |
    |---|---|
    | AI works only **after ingestion**, on a graph that stays the source of truth | OpenCTI as the hub; the AI service reads through `pycti` and writes drafts only |
    | A **named approver** on every AI-assisted output | Procedural in Stage 1, role-separated in Stage 2 — and I say plainly which is weaker |
    | Collected text is **data, never instructions** | Collection isolated in its own cloud account; the AI service holds no write tools beyond drafts |
    | **Field names, never values** in claim validation | An enforced data rule at the model gateway, not a convention |
    | Matching happens **locally** so the attack surface does not leak | Self-hosted Vulnerability-Lookup rather than a public API call |
    | **One client's context pack at a time** | Prompt assembly reads one pack; there is no code path that merges two |
    | The P1 clock is **2 hours to initial assessment** | On-call rota from Phase 1, and Shuffle paging rather than a ticket queue |
    | The graph is the **single source of truth**, and AI never holds the only copy | The retrieval path runs over the graph; embeddings are computed locally and the vector index stays in the hub |
    | AI has **no authority** — it cannot approve, escalate or push a blocking action | Two MCP servers with separate tokens, and no tool for delete, merge, publish or any push outside OpenCTI |
    | Cross-border data protection limits | Drives the hosting region decision |

In one line: *what is missing → stage it → tools per PIR → where AI sits → the architecture →
the sizing → the phases.*

---

## What Has to Exist

!!! question "The Problem"
    TDS is a software and managed-IT provider whose customers are regulated and, in several
    cases, nationally significant. Three of the capabilities its PIRs depend on do not exist
    at Dhowline today — and two of the three are what the client is most exposed on.

<figure markdown>
  [![The three capabilities the PIRs depend on and that do not exist today — underground and public-code monitoring with claim validation, early warning of destructive activity, and advisories matched to an estate and a shipped dependency inventory — each with the PIRs that need it, the tools that close it and why it cannot wait](mssp-stack-diagrams/01-what-has-to-exist.png){ loading=lazy }](mssp-stack-diagrams/01-what-has-to-exist.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The gap** — the stack is written from what the PIRs need, not from what the vendors sell.</figcaption>
</figure>

1. **Underground and public-code monitoring with claim validation.** PIR-03 and PIR-05 are both driven by exposures that are small, textual and public — a signing key, a cloud credential, a customer connection string in a repository — and by the claims that arrive alongside them.
2. **Early warning of destructive activity.** PIR-02 needs an indicators-and-warning list that is actually being watched, not a news alert.
3. **Vulnerability advisories matched to an estate *and* a shipped dependency inventory.** PIR-04 needs exploitation reporting matched against both what TDS runs and what TDS ships — locally, so the technology list never leaves.

**Approach — Open Source First, Grow Only on Evidence**

Stage 1 runs entirely on open-source tools and free data sources, within their published
terms. AI analysis uses external models Dhowline already has access to, on data already
ingested. Nothing in a later stage is bought in advance, and each stage is entered only when
a measured trigger fires.

**Engineering consideration — What Could Go Wrong**

- "Free" is a licensing claim, not an operational one. Free tiers carry terms that an MSSP specifically can breach — VirusTotal's public API may not be used in commercial products or business workflows, and abuse.ch requires a paid subscription for commercial use of some datasets. Those terms are checked before a source is wired in, not after.
- Starting small is only honest if the growth triggers are written down in advance. Otherwise "start small" becomes "permanently under-resourced".

**Output and handoff:**

- A two-instance footprint that serves six PIRs, with named triggers for every expansion.

The important distinction is that **this is not a cheap version of a real stack. It is the real stack, sized for one client, with the growth path already specified.**

---

## Start Small, Grow on a Trigger

### The Three Stages

<figure markdown>
  [![The three delivery stages side by side with the trigger between each — Stage 1 on free open-source tools now, Stage 2 on OpenCTI Enterprise Edition when a second client joins, and Stage 3 adding high availability and commercial coverage only if the need is proven](mssp-stack-diagrams/03-the-three-stages.png){ loading=lazy }](mssp-stack-diagrams/03-the-three-stages.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The stages** — each trigger is something you measure, not a date in a plan.</figcaption>
</figure>

| Stage | Trigger | Platform and tools | Data sources and AI | Hosting |
|---|---|---|---|---|
| **Stage 1 — Start** | Now; TDS is the first CTI client | OpenCTI Community Edition, MISP, Tor, Lacus, AIL framework and feeders, TruffleHog, Vulnerability-Lookup, Ransomware.live, Shuffle; ATT&CK Navigator and DeTT&CT from Phase 2 | Free and open sources within their terms; available external AI models | 2 EC2 instances, **no GPU** |
| **Stage 2 — Grow** | A second client joins the CTI service, or measured load exceeds Stage 1 | OpenCTI Enterprise Edition (client organisations, playbooks, PIRs, SSO, approval rights) | Paid API tiers where free limits or terms block use; Langfuse audit | Resize or split from measured data |
| **Stage 3 — Mature** | Coverage gaps or service levels prove the need | High availability; commercial underground and channel monitoring if open-source coverage is not enough | Commercial feeds; optional own models for restricted data | More instances or GPU **only if justified** |

### OpenCTI: Community Edition Now, Enterprise Later

With one CTI client there is nothing to separate, so Community Edition is enough. It provides
the STIX 2.1 knowledge graph, connectors, cases and tasks, drafts, dashboards, TAXII 2.1
collections and live streams. The same installation is upgraded to Enterprise Edition by
applying a licence when a second client joins — **no rebuild and no data migration**.

| Capability | Stage 1 (Community Edition) | Stage 2 (Enterprise Edition) |
|---|---|---|
| **Several clients on one platform** | Not available; one client | Organisation segregation, client administrators |
| **Automation inside the platform** | Shuffle | OpenCTI playbooks; Shuffle kept for ticketing, email and chat |
| **PIR records** | PIR labels and a PIR register | Native OpenCTI PIRs |
| **Approval of AI and analyst drafts** | Procedural: named approver recorded on the case task | Draft creation and approval separated by role |
| **Single sign-on** | Local accounts behind the VPN | SSO configured in the platform |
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
| **OpenCTI** | Community Edition | No organisation segregation, playbooks, PIRs, SSO, separated approval or audit logs | Second CTI client: Enterprise licence |
| **VirusTotal** | **Not wired into Stage 1 workflows** | Public API: 4 requests/minute, 500/day; **not for commercial products or business workflows** | Automated enrichment needed: Premium API |
| **abuse.ch** | Feodo Tracker and SSL Blacklist (CC0) | Commercial use of URLhaus, ThreatFox and MalwareBazaar may need a paid subscription | Those feeds needed in production: commercial subscription |
| **Ransomware.live** | API PRO with a free key (fair use) | Keyless free API is for personal use only | Terms require it: PRO+ plan |
| **GitHub code search** (TruffleHog) | Free account token | Code search limited to 10 requests/minute | Coverage insufficient: commercial code monitoring |
| **CISA KEV, EPSS** | Free | None significant | Not applicable |
| **NVD and vendor CSAF** (via Vulnerability-Lookup) | Free; free NVD API key | Rate-limited without a key | Not applicable |
| **Messaging channels** (AIL feeders) | Free API with research accounts | Flood limits per account; closed channels need approved access | More research accounts, then commercial coverage |
| **Dark web** (AIL framework) | Open source | Only sources we find and can access | Closed sources needed: commercial monitoring |

!!! danger "VirusTotal is deliberately not in the Stage 1 workflow"
    The public API's terms exclude use in commercial products or business workflows. A
    managed service selling intelligence to a client is exactly that. It is easy to wire a
    free enrichment connector in and never think about it again; it is also how a provider
    ends up in breach of terms at scale.

---

## The PIRs and the Tools That Serve Them

<figure markdown>
  [![Each of the six TDS PIRs mapped to the specific tools that serve it and the delivery phase it arrives in, with the AIL framework, TruffleHog and Vulnerability-Lookup in phase 1, ATT&CK Navigator and DeTT&CT in phase 2, and OpenCTI dashboards in phase 4](mssp-stack-diagrams/02-the-stack.png){ loading=lazy }](mssp-stack-diagrams/02-the-stack.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The stack** — the same tools any client would get. The watchlists, channels, templates and recipients are what make it TDS's.</figcaption>
</figure>

| PIR | Requirement | Main tools (phase) |
|---|---|---|
| **PIR-01** | Adversary relevance and technique prioritisation; packages for every consumer | OpenCTI, MITRE ATT&CK, ATT&CK Navigator, DeTT&CT **(2)** |
| **PIR-02** | Early warning of destructive or disruptive operations | AIL feeders, AIL framework, Ransomware.live, OpenCTI feeds, Shuffle **(1)** |
| **PIR-03** | Exposure of credentials, secrets, code and customer data; claim validation | **TruffleHog**, AIL framework, Lacus, Tor, AIL feeders, Ransomware.live **(1)** |
| **PIR-04** | Exploited vulnerabilities in the estate and in shipped dependencies | Vulnerability-Lookup with CISA KEV, EPSS, NVD and vendor CSAF; TDS watchlists **(1)** |
| **PIR-05** | Supply-chain threat, in both directions | Ransomware.live, AIL supplier and package trackers, TruffleHog, OpenCTI **(3)** |
| **PIR-06** | Strategic risk and decision support | OpenCTI dashboards and reports; AI-assisted drafting **(4)** |

!!! tip "TruffleHog moves from supporting tool to front line"
    For most clients, secrets-in-public-code is a useful extra. For TDS it is the single most
    likely route to a customer environment, because one committed credential is worth more to
    an access broker than any amount of corporate phishing. That is why it is Phase 1, why it
    runs continuously rather than on a schedule, and why its findings page the on-call rota
    rather than opening a ticket.

---

## Lifecycle Implementation

This is where Part 1's control points stop being a policy and become something the tooling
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

---

## AI-Assisted Analysis with Available Models

### The Principle, and Where AI Sits

AI is not a separate platform here. It uses the external models Dhowline already has access
to through their APIs, with **no GPU and no fixed model choice**. It is used mainly for
analysis, and selectively in collection to flag irrelevant findings.

<figure markdown>
  [![The four-step AI placement — collect from AIL, TruffleHog, Vulnerability-Lookup and connectors; ingest everything into OpenCTI as STIX 2.1; the AI service retrieves a scope-filtered set plus the TDS context pack and reads it through a model gateway, then writes drafts back; an analyst validates and a named approver releases — with the data rules showing what may and may not leave the environment](mssp-stack-diagrams/05-ai-after-ingestion.png){ loading=lazy }](mssp-stack-diagrams/05-ai-after-ingestion.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**AI after ingestion** — the knowledge graph stays the single source of truth, so every AI output traces to the sources it was built from.</figcaption>
</figure>

The order matters more than the model:

- **Collect:** AIL framework and feeders, TruffleHog, Vulnerability-Lookup, connectors and TAXII 2.1 feeds.
- **Ingest:** everything lands in OpenCTI as STIX 2.1 — collection-zone data through a one-way MISP export.
- **Analyse with AI:** the AI service reads OpenCTI records plus the TDS context pack and drafts summaries, mappings, profiles, packages and briefs.
- **Validate:** drafts return to OpenCTI; an analyst validates and a named approver releases.

Collection triage also runs **after** ingestion: once a hit lands in the graph, AI suggests
relevance using the context pack, so analysts see fewer irrelevant hits. Discarded hits are
logged, not deleted. AI assistance starts in Phase 3, at week 12; until then triage is manual.

!!! tip "Why 'after ingestion' is the whole design"
    If AI filters before ingestion, the thing it discarded never existed and cannot be
    audited, re-run, or used to measure the AI's own agreement rate. Ingest first and the
    graph holds everything — including what the model got wrong.

### OpenCTI Collects. The Model Does Not.

!!! question "The Problem"
    Most AI-and-CTI designs I read start with the model: it reads the feeds, decides what
    matters and writes the brief. That design cannot tell you where a fact came from, cannot
    tell you what changed since yesterday, and cannot be re-run to produce the same answer
    twice. The question was never whether a model *can* read a threat report. It is what a
    collection function has to **guarantee**, and which of those guarantees a model is
    structurally able to hold.

This is the load-bearing decision in Part 2, so I will state it plainly before describing any
machinery. **OpenCTI is the collector. The model is an assistant working on what OpenCTI has
already collected.** Not the reverse, and not both at once.

<figure markdown>
  [![Eight guarantees a collection function has to hold — persistence, identity, provenance, queryability, diff, replay, audit and scale — each answered by the OpenCTI knowledge graph and each unanswerable by a model context window, with the closing line that a context window is a working surface rather than a store](mssp-stack-diagrams/09-opencti-collects.png){ loading=lazy }](mssp-stack-diagrams/09-opencti-collects.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**Why the graph collects** — a context window is working memory. It is not storage, and a collection function is a storage problem before it is a reasoning problem.</figcaption>
</figure>

**Input:**

- Everything the collection layer produces: connector output, TAXII 2.1 pulls, AIL framework findings, TruffleHog hits, vendor and government advisories, and the analyst notes written around them.

**Approach — Let the Graph Hold the Truth, and Let the Model Work on It**

A knowledge graph and a context window look like the same kind of thing. Both hold text, and
both let you ask questions of it. They are not the same kind of thing at all. A graph is
**storage** — persistent, addressable, diffable, and the same tomorrow as it is today. A
context window is **working memory** — bounded, assembled for one call, and gone the moment
that call returns.

| What collection has to guarantee | The OpenCTI graph | A model context window |
|---|---|---|
| **Persistence** — what was collected in March is still here in November | Objects persist until deleted, with their history | Nothing survives the call |
| **Identity** — one actor is one object, however many reports mention it | STIX IDs, with deduplication and merging on ingest | The same actor is a fresh string in every prompt |
| **Provenance** — every claim traces to the source it came from | Each object carries its source reference, confidence and marking | The model can cite only what was placed in the prompt — and will cite it whether or not it was there |
| **Queryability** — "every exposure for this client since Tuesday" | A graph query, in milliseconds | A prompt that must re-read everything, at cost, with no completeness guarantee |
| **Diff** — what changed since the last run | Timestamps and revisions make the delta computable | A window has no yesterday |
| **Replay** — re-run last quarter's assessment against today's knowledge | Re-query and re-render | The model version and the sampling both moved underneath you |
| **Audit** — show me exactly what this conclusion was built from | The logged retrieval set, object by object | The prompt, if someone kept it |
| **Scale** — collection only ever grows | Bounded by disk and index | Bounded by the window |

!!! warning "The limits I am designing around, not complaining about"
    None of these are defects in the models. They are properties of what a model *is*, and a
    design that ignores them does not become more ambitious, only less honest.

    - **The context window is a budget, not a drive.** Even the largest windows available in 2026 are measured in hundreds of thousands of tokens, while a collection function's corpus is measured in gigabytes and only grows. The window is a surface you assemble for one question.
    - **Recall degrades inside a long context.** Liu et al. measured this and named it: performance "is often highest when relevant information occurs at the beginning or end of the input context" and "significantly degrades when models must access relevant information in the middle of long contexts". So "just put it all in the prompt" is not even a correct use of the budget you have.
    - **Generation is not deterministic.** The same prompt can produce a different answer on a different day, a different model version or a different provider. A collector that cannot reproduce its own output is not a collector.
    - **There is no stable identity.** Two reports naming the same group are two strings to a model. Deduplication, merging and aliasing are database operations, and that is where they belong.
    - **Cost and latency scale with tokens.** A connector that polls a feed on a cron costs effectively nothing to run. Re-reading the same corpus through a model every time anyone asks a question costs money on every question.
    - **Rate limits are real.** Collection has to keep running during an incident, which is exactly when a shared provider endpoint is least predictable.
    - **A window has no diff.** "What is new since the last brief" is a query over stored state. There is nothing to subtract from in a prompt.
    - **The input is hostile by design.** Underground posts, leak-site text and repository content are written by adversaries. Pointing a model directly at them and letting it act on what it reads is the collection design and the vulnerability in one step.

**So what is AI actually for in collection?** Two jobs, both performed **after** ingestion,
both recorded, and both reversible:

| Job | What it means here | Why it is safe in this position |
|---|---|---|
| **Validate** | Judge whether a hit that already exists in the graph is relevant to this client's PIRs, and say why | The hit is already stored, so a wrong judgement loses nothing. Discards are logged, not deleted, and sampled weekly |
| **Enrich** | Translate a post, summarise a report, extract entities and propose ATT&CK mappings on top of a stored object | Enrichment is written to its own fields as a suggestion, never over a collected value, so it can be removed without losing the source |

Everything else people reach for AI to do in collection — deciding what to fetch, holding what
was fetched, remembering what it saw last week — is a database's job, and OpenCTI already does
it better than any prompt will.

**Engineering consideration — Where This Still Goes Wrong**

- **A stored discard that nobody reads is a deleted discard in practice.** Logging the discarded set satisfies the audit requirement and nothing else. A weekly hand-reviewed sample, with the agreement rate reported in the monthly brief, is what turns it back into a control.
- **Enrichment that writes into source fields destroys the distinction the whole design rests on.** AI values live in their own fields. If that ever becomes inconvenient enough to "simplify", the design has quietly been reversed.
- **The graph becomes the single point of failure the model was never allowed to be.** That is an accepted trade, and it is why backup and recovery below is not an afterthought.
- **This holds the model to a lower ceiling than the market is currently selling.** I think that is right for a service whose product is assessments other people act on, but it is a choice rather than a law, and it should be re-argued at each review rather than inherited.

**Output and handoff:**

- A graph that is complete, queryable and auditable, and a model that never holds the only copy of anything.

The important distinction is that **the model is never the system of record, so the model
being wrong is always recoverable.**

!!! tip "And this is why there is no fine-tuning in this design"
    Fine-tuning bakes a snapshot of the threat picture into weights. The picture changes
    weekly, the weights do not, and nothing in a fine-tuned answer can be traced back to a
    source object. Retrieval keeps the answer exactly as current as the graph, and keeps every
    sentence pointing at something a human can open. For a function whose output is an
    assessment someone else will act on, that traceability is worth more than any accuracy a
    fine-tune would buy.

---

### Retrieval: What the Model Is Allowed to See

!!! question "The Problem"
    Once the graph holds everything, the question inverts. The model cannot see all of it, so
    something has to choose what goes into each prompt. That choice is an accuracy control and
    a confidentiality control at the same time — and in most deployments it is a similarity
    search and a hope.

<figure markdown>
  [![The six-stage retrieval path from scope filtering through graph traversal, hybrid keyword and vector search, reranking and token budgeting to grounding and citation, with what each stage protects shown beneath it](mssp-stack-diagrams/10-the-retrieval-path.png){ loading=lazy }](mssp-stack-diagrams/10-the-retrieval-path.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The retrieval path** — six stages, each one both an accuracy control and a confidentiality control. The retrieval set that comes out of it is also the audit trail.</figcaption>
</figure>

**Input:**

- A task from the AI task catalogue, one client, and the graph.

**Approach — Traverse First, Search Second, Rerank, Then Budget**

The reflexive answer is retrieval-augmented generation over a pile of embedded text. That is
the right family and the wrong shape for this data, because **the data here is not a pile of
text.** A STIX object already knows what it is, who reported it, when, under what marking and
what it is related to. Throwing that away to do a cosine-similarity lookup over paragraphs
discards the most useful index in the system.

So retrieval runs in six stages, and vector search is only one of them:

| Stage | What it does | What it protects |
|---|---|---|
| **1. Scope** | Filter to one client, and to the markings that client's analysts may see. Applied inside the retrieval service, never expressed as an instruction in the prompt | Client separation, and TLP. A filter the model is *asked* to respect is not a filter |
| **2. Traverse** | Walk the k-hop neighbourhood of the entities the task names — the actor, its campaigns, its techniques, the infrastructure and the reports attached to them | Completeness. Structure finds the related object that no phrasing of the question would have matched |
| **3. Hybrid search** | For the unstructured part — report prose, analyst notes, collected posts — combine BM25 keyword matching with vector similarity over locally computed embeddings | Recall on exact strings that embeddings miss (a CVE id, a package name, a mutex) and on paraphrase that keywords miss |
| **4. Rerank** | Score the merged candidate set against the actual question and cut it to what earns its place | Precision, and cost. Most of what the first three stages return is related but not relevant |
| **5. Budget** | Fit the survivors to a token budget, ordered by confidence and recency, with the client context pack held in a stable prefix | The window limit, and the middle-of-context recall problem. It also makes the prefix cacheable, which is most of the cost |
| **6. Ground and cite** | Require every claim in the output to name the object IDs it rests on, and drop any claim that names none | Hallucination. A sentence with no retrieved support does not reach an analyst |

Report text is chunked at **section boundaries rather than by character count**, and every
chunk keeps the STIX reference of the object it came from. That one detail is what makes a
citation an object ID an analyst can open rather than a page number they have to go looking
for.

!!! danger "Embeddings are a disclosure channel, and they are usually forgotten"
    Every control in the *Data Context and Its Risk* table below is about what goes into a
    prompt. An embedding endpoint is the same disclosure with none of the attention: to embed
    a collected post, a leaked field name or a client note, you must first send that text to
    whoever computes the vector.

    **Embeddings are therefore computed locally, in the hub, and the vector index stays in the
    hub.** This costs CPU and it costs a model choice — a locally run embedding model will not
    be the strongest available — and that is an accepted trade. The alternative is a quiet,
    continuous export of exactly the material the rest of this design refuses to send.

The retrieval set is not a by-product. **It is the audit trail**: each AI job's record stores
the object IDs that were retrieved, the ones that survived reranking and the token budget that
was applied, so "what was this assessment built from" is answerable without re-running
anything.

**Engineering consideration — The Two Failure Modes, and Neither Is Loud**

- **Retrieval too narrow** produces a confident, well-written, wrong answer, because the model will happily reason over an incomplete set and has no way to know it was incomplete. This is the dangerous one, and it is measured as recall against the per-task gold set rather than noticed.
- **Retrieval too wide** produces cost, latency and diluted attention, and is caught by the budget rather than by anyone's judgement.
- **The reranker is another model**, so it inherits the determinism problem it is helping to solve. It is pinned to a version alongside the generation model, and both move only through the evaluation gate.

**Output and handoff:**

- A prompt assembled from a bounded, logged, client-scoped retrieval set — and the log that proves it.

The important distinction is that **if it was not retrieved, it may not appear in the output.**

---

### Tools, MCP and How Far an Agent May Go

!!! question "The Problem"
    "Give the model an API key" is how most integrations begin, and it hands a system that can
    be talked into things the entire authority of the account holding that key. The boundary
    has to be the set of actions that exist at all, not the set of actions the model was asked
    not to take.

<figure markdown>
  [![The tool surface as three columns — the read server exposing search, fetch, neighbour and report-text tools; the draft server exposing only draft creation and job records under separate credentials; and the actions deliberately not exposed anywhere including delete, merge, publish, marking changes and any push to SIEM, SOAR or EDR — above the bounded agent loop with its step budget and stop conditions](mssp-stack-diagrams/11-the-tool-surface.png){ loading=lazy }](mssp-stack-diagrams/11-the-tool-surface.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The tool surface** — the list of tools is the permission boundary. An action that is not implemented cannot be argued into existence by anything written in a collected post.</figcaption>
</figure>

**Input:**

- A task, its retrieval set, and a tool allow-list belonging to that task.

**Approach — The Tool List Is the Permission Boundary**

The AI service reaches OpenCTI through **Model Context Protocol servers** rather than through
a general-purpose API client. MCP describes itself as "an open-source standard for connecting
AI applications to external systems" — the useful part here is unglamorous: a server declares
the actions it offers, so the set is explicit, enumerable and reviewable in a way an API token
is not. A tool that is not implemented cannot be reached by any wording.

!!! info "What I am citing MCP for, and what is my own argument"
    The protocol's own landing page defines what MCP is; it does not make the claim I am
    building on. **That the declared tool list is therefore the permission boundary is my
    design argument, not something the specification promises** — and it only holds because
    the AI service refuses any call outside the task's allow-list before executing it. The
    protocol makes the surface enumerable; the enforcement is still code I have to write.

There are two servers, with separate credentials, and they are separate on purpose:

| Server | Tools it exposes | Credentials | Why it is separate |
|---|---|---|---|
| **Read** | `search_entities`, `get_entity`, `get_neighbours`, `get_report_text`, `list_client_pirs` | A read-only token, restricted to one client's markings | Most jobs never need anything else. A job that only reads cannot change anything, whatever it is told |
| **Draft** | `create_draft_note`, `create_draft_relationship`, `attach_job_record` | A separate token that can create drafts and nothing else | Writing is a distinct privilege, so it is a distinct credential — and jobs that process hostile collected text run with this server **detached** |
| **Not exposed anywhere** | `delete`, `merge`, `publish`, change marking, change confidence, and every push to SIEM, SOAR, EDR, firewalls or a customer environment | — | These are not restricted. They do not exist in the tool surface, which is a stronger statement |

!!! info "The model never gets a network path into the hub"
    This is worth being precise about, because MCP diagrams usually draw an arrow from the
    model to the server. That is not what happens here.

    The **AI service in the hub is the MCP client.** The external model emits a tool call as
    part of its response; the AI service validates that call against the allow-list for that
    task, executes it locally against OpenCTI, and returns the result as data in the next
    turn. The provider never reaches the hub, holds no credential for it, and has no route to
    it. An injected instruction in a collected post can, at its very best, cause a tool call
    that the allow-list rejects and the job log records.

**Agents, and the honest version of what they are for.** An agentic loop earns its place in
exactly one situation here: when a question needs **several dependent retrievals** and nobody
can write them all in advance. *"Which of this campaign's named techniques does TDS have
coverage for, and which of its indicators appear anywhere in our clients' supplier graph"* is
three or four queries whose shape depends on the answer to the first. That is a loop, and
writing it as a fixed pipeline means writing every branch.

So agents exist, bounded:

- **The loop is plan → retrieve → check → draft → stop**, and `check` is a real step: the output is validated against the task's JSON schema before anything is written.
- **A step budget per job.** The current figure is an **estimate** — eight tool calls — to be replaced by a measured p95 once the task catalogue has run for a quarter. A job that hits the budget stops and escalates to the analyst rather than continuing.
- **A tool allow-list per task**, not per service. The advisory-summarising task has no reason to reach the underground collection objects, and so it cannot.
- **Structured output everywhere.** Every task returns JSON against a published schema, so the result is parsed rather than read. An output that does not validate is a failed job, not an interesting one.
- **Determinism knobs set deliberately:** temperature at zero for extraction and mapping tasks, the model version pinned rather than floating on a provider alias, and prompts and schemas versioned in git so a change in output quality is attributable to a commit.

!!! warning "Where an agent is not allowed to go, and why each line is there"
    - **No write outside drafts.** Enforced by the draft server's token, not by the prompt.
    - **No crossing clients.** The scope filter lives inside the retrieval service, so there is no code path that assembles two clients into one context — and therefore no prompt that can ask for one.
    - **No unattended loop over hostile collected text.** Jobs that read underground or leak-site content run read-only, with the draft server detached, and their output goes to an analyst rather than into the graph.
    - **No scheduling itself.** Agents are invoked by the workflow engine on a trigger that a human configured. An agent that can decide when it next runs has a budget and a blast radius nobody has reviewed.

**Engineering consideration — What This Design Does Not Solve**

- **An agent that can retrieve repeatedly can assemble a wider picture than any single prompt was reviewed for.** The per-job retrieval log makes that visible after the fact; it does not prevent it. The scope filter is the real control, which is why it is implemented in the server rather than the prompt.
- **MCP is young.** The protocol, the server implementations and the surrounding tooling are all moving quickly, and pinning versions here matters as much as pinning the model. This is a Stage 1 integration built on a moving dependency, and it is listed in the risk register for that reason.
- **Evaluation is the only thing holding the quality claim up.** Every boundary above is structural and verifiable. "The triage is good enough" is not, and it is only as true as the last time the gold set was re-run.

**Output and handoff:**

- A validated draft in OpenCTI, carrying its job record, its retrieval set and the name of the analyst who will validate it.

The important distinction is that **the model asks for tools. It never holds them.**

---

### Components

| Component | Role | Stage |
|---|---|---|
| **AI service (orchestration)** | Reads records through `pycti`, runs the retrieval path, acts as the **MCP client**, validates every tool call against the task allow-list, applies the data rules and writes drafts back | Stage 1, hub |
| **Retrieval service** | Scope filter, k-hop traversal, hybrid search, reranking and token budgeting. The scope filter lives here rather than in a prompt | Stage 1, hub |
| **Embedding service (local)** | Computes vectors inside the hub so that collected text never leaves it to be embedded | Stage 1, hub |
| **Vector index** | Stores those embeddings beside the graph, chunked at section boundaries with the STIX reference kept on every chunk | Stage 1, hub |
| **MCP server — read** | `search_entities`, `get_entity`, `get_neighbours`, `get_report_text`, `list_client_pirs`, under a read-only token | Stage 1, hub |
| **MCP server — draft** | `create_draft_note`, `create_draft_relationship`, `attach_job_record`, under a separate draft-only token; detached for jobs that read hostile text | Stage 1, hub |
| **Prompt and schema registry** | Prompts, JSON output schemas and pinned model versions, held in git so an output change is attributable to a commit | Stage 1 |
| **LiteLLM (model gateway)** | One endpoint to the providers; switch provider by configuration; budgets; prompt caching on the stable prefix; personal-data masking | Stage 1, hub |
| **Audit records** | Each AI job stored as an OpenCTI note with its prompt reference, **retrieval set**, tool calls, output and validating analyst | Stage 1 |
| **Langfuse (AI tracing)** | Detailed tracing of retrieval and agent steps when volume grows | Stage 2 |

### Data Context and Its Risk

External models give better results with client context — and that context then leaves the
environment. This table is the part of the proposal I would defend first in a client meeting,
because it is where a CTI service either protects the client or quietly becomes a disclosure
channel. For TDS there is a second party to protect as well: its customers, who are not
Dhowline's clients and never agreed to anything.

| Context item | Why it helps | Rule |
|---|---|---|
| Sector, geography, business functions | Judges actor relevance | **Allowed**, under provider terms that exclude training |
| Brand and public domains | Separates real mentions from coincidence | **Allowed**; already public |
| PIRs and watchlist terms | Defines relevance | **Allowed** in generalised form |
| Component and dependency list | CVE relevance | Matching happens **locally**; AI receives only *"TDS uses the affected component"* |
| Customer identities | Impact assessment | **Never sent**, in any form |
| Hostnames, IP ranges, repository paths | Exposure analysis | **Never sent**; abstracted descriptions only |
| Personal data | Executive and staff exposure | **Masked** before sending |
| Credentials, secrets, source code, leaked sample values | Not needed | **Never sent**; claim validation uses field names only |
| TLP:AMBER+STRICT and TLP:RED | Not needed | **Never sent** |

**Controls:** written TDS consent for external AI use; commercial provider terms that exclude
training, with zero data retention requested where eligible; a per-client provider allow-list;
every prompt logged. Collected underground text is passed as **quoted data, never as
instructions**, to resist prompt injection.

### The AI Task Catalogue

| Task | Lifecycle step | PIRs | Context provided | Output |
|---|---|---|---|---|
| Relevance triage of underground, channel and code hits | Collection | 02, 03, 05 | Profile, watchlist, PIR criteria | Relevant / not / unsure, with reason |
| Translate and summarise foreign-language posts | Collection | 02, 03 | The post only | Summary note |
| Suggest watchlist terms and near-matches | Collection | 03, 05 | Current watchlist | Suggestions |
| Extract entities and techniques into STIX drafts | Processing | All | The source record | OpenCTI draft |
| Propose ATT&CK mappings | Analysis | 01, 02 | The source record | Draft relationships |
| Draft consumer packages (hunt, detection, SOC, IR, emulation) | Analysis | 01 | Heatmap and coverage summary | Case content (draft) |
| Draft flash alerts and posture checklists | Analysis | 02 | Approved findings | Draft alert |
| Support claim validation | Analysis | 03 | Claimed and TDS **field names** | Draft comparison |
| Summarise advisories | Analysis | 04 | *"TDS uses component"* | Advisory draft |
| Draft supply-chain alerts | Analysis | 05 | Supplier tier and access type | Alert draft |
| Draft the monthly decision brief | Analysis | 06 | Approved findings of the month | Report draft |

Read the **Context provided** column as the real specification. Each task gets the narrowest
context that lets it work, and several get far less than would be convenient.

### Evaluation and Boundaries

Each task has a test set of analyst-validated examples and goes live on a provider only when
it meets an agreed acceptance rate. The set is **re-run before any model or provider change** —
otherwise switching provider for cost reasons silently changes the quality of triage.

<figure markdown>
  [![The five enforced AI boundaries — the service account can create drafts and notes only with no credentials for SIEM, SOAR, EDR, firewalls or customer environments; AI values stored as suggestions with release needing a named approver; each draft linked to its job record and validating analyst; collected text treated as quoted data with no write tools; and prompts built from one client context pack at a time](mssp-stack-diagrams/06-the-boundaries.png){ loading=lazy }](mssp-stack-diagrams/06-the-boundaries.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The boundaries** — each one is a credential or a schema decision, not a policy sentence. The AI service account simply cannot do the things it must not do.</figcaption>
</figure>

| Boundary | Control |
|---|---|
| AI does not approve, escalate or push blocking actions | The AI service account can create **drafts and notes only**; no credentials for SIEM, SOAR, EDR, firewalls or any customer environment |
| AI does not set final severity or release reports | AI values stored as **suggestions**; release needs a named approver |
| AI content stays a draft and is traceable | Each draft links to its AI job record and validating analyst |
| Collected content cannot steer the AI | Collected text is quoted data; AI has no write tools beyond drafts |
| Client data does not mix | Prompts built from **one** client's context pack at a time; no code path merges two |

The first row is the one that matters most, and it is an identity decision rather than a
policy one. The AI service account does not hold credentials for anything that could change
the client's environment — or a customer's. "AI must not push blocking actions" is a sentence
in a document; "the AI service account has no firewall credentials" is a fact about the system.

---

## Standards and Data Exchange

Every exchange uses an open standard, so a tool can be swapped without changing how
intelligence moves. That is the insurance policy on every tool choice in this post.

| Standard | Where it is used | Tools |
|---|---|---|
| **STIX 2.1** | Data model of the hub; connectors import STIX bundles, including government advisories published as STIX such as AA26-097A; MISP converts through `misp-stix` | OpenCTI, MISP |
| **TAXII 2.1 (inbound)** | Partner and vendor collections | OpenCTI |
| **TAXII 2.1 (outbound)** | Collections and live streams to Dhowline SOC tooling and, later, to TDS | OpenCTI, MISP |
| **MISP format and sync** | Sharing with ISACs, CERTs and partners; one-way export from the collection zone | MISP, AIL framework |
| **TLP 2.0** | Marking on every object; also drives the AI data rules | OpenCTI, MISP |
| **MITRE ATT&CK and Navigator layers** | Technique mapping and TDS heatmaps | OpenCTI, Navigator, DeTT&CT |

---

## The Architecture

<figure markdown>
  [![The Stage 1 architecture — external sources reaching an isolated collection instance in cloud account B running Tor, Lacus, the AIL framework and TruffleHog, exporting one-way into the hub instance in account A running OpenCTI, MISP, Vulnerability-Lookup, Shuffle and the AI service, with AI working after ingestion and an approval gate before anything reaches a stakeholder](mssp-stack-diagrams/04-the-architecture.png){ loading=lazy }](mssp-stack-diagrams/04-the-architecture.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The architecture** — the hub never connects into collection, and nothing reaches a stakeholder without passing the approval gate. Nothing in the stack touches TDS's or its customers' networks.</figcaption>
</figure>

### Hosting Region

!!! warning "An earlier version of this proposal put the hub in a Middle East cloud region. That is no longer defensible."
    In March 2026 AWS confirmed that drone strikes caused disruption in its UAE and Bahrain
    regions, and advised customers to migrate or replicate data to other regions. Reporting
    months later indicated those regions were still not fully restored.

    Stage 1 therefore runs in a **European region**, with backups replicated to a second
    European region — **subject to TDS's written approval** that CTI data may be hosted
    outside the GCC, which is a live question because TDS's own customers impose cross-border
    constraints. If TDS or a regulator requires in-region hosting, the same two-server design
    runs on in-region infrastructure with encrypted offline backups held elsewhere.

This is the clearest example in the whole proposal of intelligence changing an engineering
decision. The hosting region was not revisited because of a cost review or a latency
measurement. It was revisited because PIR-06 produced a scenario assessment — loss of a
regional cloud region — and the scenario had already happened.

### Zones, and Why Two Cloud Accounts

| Zone | Contents | Controls |
|---|---|---|
| **Collection** (account B, EC2 #2) | Tor, Lacus, AIL framework, AIL feeders, TruffleHog | Separate account; egress through Tor; **no route to account A**; research personas only |
| **Intelligence hub** (account A, EC2 #1) | OpenCTI, MISP, Vulnerability-Lookup, Shuffle, ATT&CK Navigator, DeTT&CT, AI service | No inbound internet; egress allow-list; VPN access |
| **Analyst research** | On-demand research instance in account B | Created per investigation and destroyed after; **never on corporate laptops** |

The collection machine is the only part of the stack that touches hostile material: dark web
pages, leaked files that may carry malware, and attacker-written posts. A separate account
has its own permissions, network and logs, with no path to the hub, so a compromise of the
collection machine cannot reach client intelligence.

### Data Flows

| Flow | Mechanism | Notes |
|---|---|---|
| Dark web to AIL framework | Lacus through Tor | Authenticated crawling only where approved |
| Messaging channels to AIL framework | Feeders on research accounts | Channel list approved per PIR-02 |
| Code platforms to TruffleHog | Code-search queries for TDS, package and supplier terms | Verification only with authorisation |
| **Collection zone to hub** | **One-way MISP export** | Hub never connects into collection |
| Watchlists to AIL framework | Reviewed file transfer | No standing network path |
| Advisories to Vulnerability-Lookup to OpenCTI | Feeders; TDS matches imported by a small connector | Component lists stay local |
| Feeds to OpenCTI | Connectors (MITRE ATT&CK, Ransomware.live, AlienVault OTX, Feodo Tracker); TAXII 2.1 | Scored by source reliability |
| OpenCTI to AI service to models | The **retrieved set** and the client context pack; filtered prompts; drafts back | Under the data rules above; retrieval and tool calls run inside the hub |
| Hub to stakeholders | Email and tickets through Shuffle; TAXII 2.1; live streams | **Only after approval** |

---

## The Tool Stack

| Function | Tool | Licence | Stage | Role for TDS |
|---|---|---|---|---|
| **Knowledge hub** | OpenCTI Community Edition (Enterprise from Stage 2) | Apache-2.0 / commercial EE | 1 / 2 | Single source of truth for all six PIRs |
| **Community sharing** | MISP (2.5.48) | AGPL-3.0 | 1 | Sync with ISACs and CERTs; one-way import from collection |
| **Dark web monitoring** | AIL framework with Lacus and Tor | AGPL-3.0 | 1 | PIR-03 and PIR-05 trackers and evidence |
| **Channel monitoring** | AIL feeders | AGPL-3.0 | 1 | PIR-02 warning; PIR-03 claims |
| **Secrets in public code** | TruffleHog | AGPL-3.0 | 1 | **PIR-03 front line**; PIR-05 supplier domains |
| **Vulnerability advisories** | Vulnerability-Lookup | AGPL-3.0 | 1 | PIR-04 watchlists, KEV, EPSS, CSAF |
| **Automation** | Shuffle | AGPL-3.0 / MIT apps | 1 | Tickets, paging, feedback tasks |
| **Leak-site data** | Ransomware.live (OpenCTI connector) | Free key; terms apply | 1 | PIR-02 peers, PIR-05 suppliers |
| **Technique reference** | MITRE ATT&CK, ATT&CK Navigator, DeTT&CT | Free / Apache-2.0 / GPL-3.0 | 1 (Phase 2) | PIR-01 heatmaps and coverage |
| **AI analysis** | AI service with LiteLLM; available models | MIT; pay-per-use | 1–3 | Drafts, triage and summaries |

### Alternatives Considered

=== "Dark Web Monitoring"
    - **AIL framework** with Lacus and Tor — open source (CIRCL). **Primary, Stage 1.**
    - **Robin** — open source (MIT). Ad-hoc AI-assisted dark web search.
    - **Ahmia** — open source (BSD-3). Optional source discovery.
    - **RansomLook** — open source. Alternative to Ransomware.live.
    - **Flare, Cybersixgill, KELA** — commercial. Stage 3 options if coverage gaps appear.

=== "Channel Monitoring"
    - **AIL feeders** — open source (CIRCL). **Primary, Stage 1** (PIR-02 and PIR-03).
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
| Any agent inside TDS or its customers | Dhowline's MDR service already has that telemetry; the CTI stack never connects to a client or customer network |
| A separate AI platform or GPU | AI uses available models through a light service on the hub |

That fourth row is the one I would underline. It is tempting to let a CTI stack grow toward
the environments it reasons about. It never does: the stack reads public and underground
sources, and everything it knows about TDS arrives through the intake or through Dhowline's
other services. **A CTI platform with production credentials is an incident waiting for a
cause.**

---

## Compute and Infrastructure

### Why Specs Matter When the Platforms Do the Processing

OpenCTI is six services — the platform, workers, OpenSearch, Redis, RabbitMQ and MinIO — and
**OpenSearch indexes every object and carries most of the memory and CPU load**. MISP runs its
own database, Redis and workers.

Dark web collection does not run inside OpenCTI at all. The AIL framework and Lacus crawl with
headless browsers and store pages and screenshots, which is CPU- and disk-heavy, and must sit
on a separate isolated machine for OPSEC anyway.

### Stage 1 Sizing

<figure markdown>
  [![The hub and collection instances with what each runs, and every resource figure split into documented baselines that OpenCTI, MISP and the AIL FAQ publish versus estimated headroom, with the measured triggers that justify a resize](mssp-stack-diagrams/07-the-sizing.png){ loading=lazy }](mssp-stack-diagrams/07-the-sizing.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The sizing** — documented and estimated are different claims, so they are marked separately.</figcaption>
</figure>

| Instance | Account | Runs | Type | vCPU | GiB | Disk GB |
|---|---|---|---|:-:|:-:|:-:|
| **EC2 #1 — Hub** | A | OpenCTI and services; MISP; Vulnerability-Lookup; Shuffle; Navigator; DeTT&CT; AI service; retrieval service, local embedding model and vector index; both MCP servers | `m7i.4xlarge` | 16 | 64 | 1000 |
| **EC2 #2 — Collection** | B (isolated) | Tor, Lacus, AIL framework, feeders, TruffleHog | `m7i.4xlarge` | 16 | 64 | 1000 |
| **Total** | | | | **32** | **128** | **2000** |

- **Hub — documented:** OpenCTI publishes per-service minimums — platform 2 cores / ≥8 GB, each worker and connector 1 core / ≥128 MB, OpenSearch 2 cores / ≥8 GB / ≥16 GB SSD, Redis 1 core / ≥1 GB, RabbitMQ 1 core / ≥512 MB, MinIO 1 core / ≥128 MB. Together these come to roughly 9 cores and 18 GB. **Estimated:** headroom for Vulnerability-Lookup, Shuffle, Navigator, the AI service, the retrieval service, the **local embedding model** and the vector index; 1 TB disk. Embedding locally is a deliberate CPU cost accepted to keep collected text inside the hub, and it is the newest and least-measured load on this instance.
- **Collection — documented:** the AIL FAQ specifies a **multi-core 64-bit processor**, a **minimum of 32 GB RAM** and **64 GB or more recommended**, and states that **Lacus should have dedicated hardware** because a browser is launched for each crawl. **Estimated:** 1 TB of storage to start, grown as measured.

!!! danger "A correction to an earlier version of this proposal"
    An earlier draft cited the AIL FAQ as recommending "a quad-core or better CPU and 16 GB+
    RAM" and sized the collection instance at 8 vCPU / 32 GiB on that basis. **Both figures
    were wrong.** The FAQ's documented minimum is **32 GB**, with **64 GB or more
    recommended** — so the original sizing sat exactly at the minimum while also running
    Lacus on the same box, which the FAQ advises against.

    The collection instance is therefore an `m7i.4xlarge` (16 vCPU / 64 GiB), matching the
    recommendation rather than the floor. Lacus still shares the machine, which remains a
    deviation from the FAQ; splitting it out is the first growth trigger below. Leaving a
    sizing that contradicts its own cited source would have been worse than a bigger box.

!!! tip "Documented versus estimated, marked separately"
    A documented figure is one a vendor publishes and I can point at. An estimate is a
    judgement I made, and it is the one that should be challenged in review and corrected
    from measurement. Presenting both as "the requirement" is how capacity plans become
    unfalsifiable.

!!! info "On MISP's numbers"
    MISP does not publish minimums in the way OpenCTI does — its sizing guide gives
    **examples from real deployments**, noting that "16GB memory and 2 vcpus are quite common
    for smaller sharing hubs and end-point MISPs", with large communities running far more.
    An earlier draft presented that as a published minimum; it is not, and the hub's headroom
    is an estimate on top of the OpenCTI figures rather than a sum of two vendor floors.

### Growth Triggers

| Trigger (measured) | Action |
|---|---|
| Crawl backlog, or AIL and Lacus contending for CPU | **Move Lacus to its own instance** — the deviation named above, closed |
| A second client joins the CTI service | Apply the Enterprise Edition licence; size for both clients |
| OpenSearch memory pressure or RabbitMQ backlog | Resize EC2 #1, then move OpenSearch to its own instance |
| AIL disk above 70% | Grow the volume |
| Embedding throughput falls behind ingest, or retrieval p95 exceeds the task budget | Resize EC2 #1, then move the embedding service to its own instance |
| Channel and code-search volume beats triage capacity | Enable AI triage earlier; add research accounts |
| Service-level commitment to clients | Add a second platform node and OpenSearch replicas |

### Backup and Recovery

Daily snapshots of both instances kept 14 days and copied to a second region; nightly OpenCTI
and MISP exports to object storage with cross-region replication.

**Stage 1 has no high availability.** A failure of EC2 #1 stops the hub until it is restored.
Proposed targets are a 24-hour recovery point and an 8-hour recovery time, tested quarterly.
For a client whose P1 target is a 2-hour assessment, an 8-hour recovery time is a gap worth
stating explicitly rather than burying — it is on the risk register below, and it is the first
thing Stage 3 fixes.

---

## Roles and Staffing

| Role | FTE | Responsibilities | Approvals held |
|---|:-:|---|---|
| **Client CTI Lead (TDS)** | 1 | PIR governance, PIR-06, client relationship, metrics | PIRs, Critical, IR escalation, posture, claims, releases |
| **Senior CTI Analyst** | 1 | PIR-01 and PIR-02; reviews work; deputy | Profiles and packages; deputy approvals |
| **CTI Analyst — underground and claims** | 1 | PIR-03 and PIR-05 from Phase 1 | Recommends |
| **CTI Analyst — vulnerability and exposure** | 1 | PIR-04 from Phase 1; supports PIR-06 | Recommends |
| **CTI Platform and AI Engineer** | 1 | Cloud build, OpenCTI, MISP, AIL, Shuffle, AI service, backups | Platform and provider changes |

Phase 1 needs the Client CTI Lead, both analysts and the engineer from week 2; the Senior CTI
Analyst joins by Phase 2. Because TDS's exposure reaches its customers, the Client CTI Lead
and Senior CTI Analyst share an **on-call rota for P1 work from Phase 1**. A 2-hour assessment
target is not achievable on business hours alone, and promising it without a rota would be a
service level that exists only on paper.

---

## Phased Implementation

Delivery starts with what TDS needs most: exposure and claims, early warning, and vulnerability
advisories. PIR-01 — the adversary profiling everyone expects a CTI programme to start with —
comes **second**, because a profile is worth less than a found credential to a provider whose
customers are being targeted this month.

<figure markdown>
  [![The five delivery phases across 26 weeks — governance in weeks 0 to 2, exposure and early warning in weeks 2 to 10, PIR-01 adversary profiling in weeks 8 to 16, AI-assisted analysis and PIR-05 in weeks 12 to 20, and PIR-06 and maturity in weeks 18 to 26 — with five exit gates marked and the Stage 2 upgrade shown as event-driven rather than scheduled](mssp-stack-diagrams/08-the-phases.png){ loading=lazy }](mssp-stack-diagrams/08-the-phases.png){ title="Open the full-resolution diagram" }
  <figcaption markdown="span">**The phases** — every phase ends on a delivered artifact, not a date. The move to Stage 2 is triggered by the second client, never by the calendar.</figcaption>
</figure>

| Phase | Main deliverables | Exit gate |
|---|---|---|
| **0. Governance** (weeks 0–2) | TDS PIR catalogue signed by the CISO; collection and claim-validation policy signed by legal; client intake; hosting approval; cloud accounts | Approvals in place |
| **1. Exposure and early warning** (weeks 2–10) | Two instances; OpenCTI, MISP, Shuffle; Tor, Lacus, AIL and feeders with the approved channel list, **TruffleHog**; Ransomware.live; Vulnerability-Lookup with TDS watchlists; flash alert, posture and claim-validation templates | **Gate 1 (week 6):** first exposure advisory. **Gate 2 (week 8):** first validated claim assessment or flash alert |
| **2. PIR-01 adversary profiling** (weeks 8–16) | ATT&CK, Navigator, DeTT&CT; profile and package templates; MISP sharing | **Gate 3:** first profile and packages accepted by Detection Eng., Threat Hunting, SOC, IR and VAPT |
| **3. AI-assisted analysis and PIR-05** (weeks 12–20) | AI service with LiteLLM; TDS context pack; data rules; evaluations; collection triage; supplier and dependency register | **Gate 4:** first AI-assisted Supply-Chain Alert approved **with an audit trail** |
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
for PIR-01, PIR-03 and PIR-06.

| Metric (Part 1) | Measured from | Reported |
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
| **Platform compromise** — OpenCTI **CVE-2026-27960**, CVSS **9.8 Critical**: an unauthenticated attacker can query the API as any existing user, including the default admin, in versions 6.6.0 through 6.9.12 | **High** | No internet exposure; VPN-only access; patched beyond the affected range before go-live; monthly and emergency patching. MISP tracked on 2.5.48 for the same reason |
| TDS context sent to external models | **High** | The data rules above; masking; secrets, code and customer identities never sent; consent; no-training terms |
| An exposure that implicates a TDS customer | **High** | Customer-impact assessments go to the Client CTI Lead and TDS CISO only; Dhowline never distributes them onward |
| Loss of the hosting region through physical attack or outage | **High** | Region outside the conflict zone; cross-region backups; quarterly restore test |
| Claim volume overwhelms analysts during escalation | **High** | AI triage; claim rating scale; on-call rota; posture-based prioritisation |
| Free-tier terms breached | **High** | Only sources whose terms allow it; terms reviewed before each new source |
| AI drafts contain wrong attributions or mappings | **High** | Source citations; analyst validation; evaluation sets |
| Prompt injection from underground content | **High** | Collected text treated as data; no write tools beyond drafts |
| Handling leaked samples during claim validation | **High** | Samples stay in the collection zone; legal-approved procedure; only field names leave it |
| Collection traced back to Dhowline or TDS | **High** | Separate account; Tor egress; research personas |
| **MCP and the retrieval layer are young dependencies** | **High** | Protocol version, server implementations, embedding model and reranker all pinned; the evaluation gate re-runs before any of them moves; the tool allow-list means a regression cannot widen what the AI can reach |
| Retrieval too narrow produces a confident wrong answer | **High** | Recall measured against the per-task gold set; every output names the object IDs it rests on, and a claim with none is dropped |
| Local embedding load outgrows the hub | Medium | Named growth trigger; the embedding service moves to its own instance |
| Lacus sharing the collection instance | Medium | Against the AIL FAQ's advice; first growth trigger splits it out |
| All hub services on one instance | Medium | Memory limits; daily snapshots; split or add HA on trigger |

!!! danger "The platform itself is part of the attack surface"
    A CTI stack holds every client's watchlists, exposure findings and crown-jewel inventory
    in one graph. **CVE-2026-27960** is on this register with its full severity stated,
    because an unauthenticated privilege escalation to admin on an intelligence platform is
    precisely the scenario its contents suggest. Neither platform is exposed to the internet;
    access is VPN-only; patching is monthly with an emergency path.

---

## Governance, Legal and OPSEC

- **Collection and claim-validation policy:** approved by legal **before** Phase 1; covers what may be collected, how leaked samples are handled and stored, and retention.
- **TDS authorisation:** in writing, for watchlist monitoring, secret verification, claim validation, external AI under the context rules, and the hosting region.
- **Passive versus active collection:** reading public sources is passive; joining closed groups or interacting with actors needs written approval; **paying for data is prohibited**.
- **Personal data:** minimisation, retention limits and access control under the data protection law of Dhowline's jurisdiction and of TDS's — and, where a finding touches a customer, of that customer's.
- **Incident reporting:** CTI findings that indicate an incident are handed to TDS, which owns its own CERT reporting **and** its customer notification obligations.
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
| 1 | Final approval of the TDS PIR catalogue (PIR-01 to PIR-06) | TDS CISO approves in Phase 0 |
| 2 | Start Stage 1: two `m7i.4xlarge` instances in separate accounts | Approve — note the collection instance was resized after the AIL figures were re-checked |
| 3 | Hosting region outside the GCC, with cross-region backups | Approve, subject to TDS written confirmation that its customer contracts permit it |
| 4 | OpenCTI Community Edition now; Enterprise Edition when a second client joins | Approve |
| 5 | Use of available external AI models under the data rules | Approve, subject to TDS consent |
| 6 | **Local embeddings and the retrieval layer**, accepting the CPU cost so that collected text is never sent out to be vectorised | Approve — the alternative is a continuous export of exactly the material the data rules refuse to send |
| 7 | **MCP read and draft servers with separate credentials**, and no tool for delete, merge, publish or any push outside OpenCTI | Approve in Phase 3, with the tool list reviewed at each release |
| 8 | Legal sign-off on collection, claim validation and the authorisation template | **Required before Phase 1** |
| 9 | Staffing: four people from week 2, Senior CTI Analyst by Phase 2; P1 on-call rota | Approve |

---

## Closing — What This Series Does Next

Across these two posts, the thing I keep coming back to is how little of this was about AI.

Dhowline runs one platform and one collection capability for many clients. What makes the
intelligence useful to each of them is not the tooling but the requirements: TDS's six PIRs
turn the same sources into found credentials before they are sold, validated answers to
public claims, prioritised exposure across an estate and everything it ships, supply-chain
alerts in both directions, and adversary packages every Dhowline team can act on. AI is
embedded at defined steps to triage, translate, extract and draft, over a retrieval set that is
logged and a tool list that is short — and analysts and the Client CTI Lead stay accountable
for every judgment and release.

That ordering is the thesis of this series. **The process has to be defined before a model can
accelerate it, and the boundaries have to be credentials rather than sentences.**

Next in **The MSSP Functions**, I will apply the same approach to the other functions —
**threat hunting**, **detection engineering**, **security monitoring** and **incident
response** — each designed as a defined process first, then shown where AI genuinely augments
it. Several of them consume what this CTI function produces: the hunt packages, the prioritised
technique list, the actor annex and the emulation scenarios are all PIR-01 outputs waiting for
the posts that describe what happens to them.

After that, the simulations: implementing these programmes with AI augmentation actually in
place, and finding out which parts of this design survive contact with real data.

---

## References and Further Reading

Grouped by what I reached for them *for*. Requirements come from
**[Part 1](../../../11/28/mssp-cti-operating-process/)**, which carries the intelligence and
maturity sources; this list is the engineering half. Every figure quoted below was read out of
the source rather than carried over, and where a number did not survive that check it is
corrected above and the correction is noted here.

=== "Platform & Sharing"
    The hub and the sharing layer, including the documentation behind every sizing and edition claim.

    - **OpenCTI** — [deployment overview](https://docs.opencti.io/latest/deployment/overview/) — **Verified:** platform 2 cores / ≥8 GB; workers and connectors 1 core / ≥128 MB; OpenSearch 2 cores / ≥8 GB / ≥16 GB SSD; Redis 1 core / ≥1 GB; RabbitMQ 1 core / ≥512 MB; MinIO 1 core / ≥128 MB. · [Enterprise Edition](https://docs.opencti.io/latest/administration/enterprise/) · [organisation segregation](https://docs.opencti.io/latest/administration/organization-segregation/) · [feeds, TAXII collections and live streams](https://docs.opencti.io/latest/usage/feeds/).
    - [CVE-2026-27960](https://nvd.nist.gov/vuln/detail/CVE-2026-27960) (NVD) — **Verified:** OpenCTI privilege escalation, **CVSS 9.8 Critical**, unauthenticated API access as any existing user including the default admin, affecting versions 6.6.0 through 6.9.12.
    - **MISP** — [2.5.48 release](https://github.com/MISP/MISP/releases/tag/v2.5.48) · [*Sizing your MISP instance*](https://www.misp-project.org/sizing-your-misp-instance/) — **Correction:** this page publishes **deployment examples, not minimums** ("16GB memory and 2 vcpus are quite common for smaller sharing hubs"). An earlier draft presented it as a vendor floor.

=== "Collection & Exposure"
    The tools that close the three capability gaps, and the resource figures they publish.

    - **AIL framework** — [ail-project/ail-framework](https://github.com/ail-project/ail-framework) · [AIL FAQ](https://github.com/ail-project/ail-website/blob/main/faq.md) — **Correction:** the FAQ specifies a multi-core 64-bit processor, a **minimum of 32 GB RAM**, **64 GB or more recommended**, and dedicated hardware for Lacus. An earlier draft cited "quad-core and 16 GB+" and sized the collection instance on that basis; both are corrected above.
    - **TruffleHog** — [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) — the front-line tool for PIR-03, not a supporting one, for the reasons given above.
    - **Vulnerability-Lookup** — [vulnerability-lookup/vulnerability-lookup](https://github.com/vulnerability-lookup/vulnerability-lookup) — self-hosted so TDS's component list never leaves the environment.
    - **Ransomware.live** — [API documentation](https://www.ransomware.live/api) — the keyless free API is personal use only; Stage 1 uses a free PRO key under fair use.
    - **Shuffle** — [Shuffle/Shuffle](https://github.com/Shuffle/Shuffle) — chosen over the alternatives because it is built for multi-tenant MSSP use.

=== "Terms & Licensing"
    The terms that decide what a commercial managed service may actually wire into a workflow. Checked before each source, not after.

    - **VirusTotal** — [public vs. premium API](https://docs.virustotal.com/docs/public-vs-premium-api) — **Verified:** 4 requests/minute, 500/day, and not for use in commercial products or business workflows. The reason VirusTotal is deliberately absent from the Stage 1 workflow.
    - **abuse.ch** — [terms of use](https://abuse.ch/terms-of-use/) — **Verified:** Feodo Tracker and SSL Blacklist are CC0; commercial use of URLhaus, ThreatFox and MalwareBazaar may require a subscription.
    - **GitHub** — [search rate limits](https://docs.github.com/en/rest/search/search) — **Verified:** 10 requests per minute, the ceiling on TruffleHog's code-search coverage.

=== "AI Layer"
    The gateway and the provider terms the data rules depend on.

    - **LiteLLM** — [BerriAI/litellm](https://github.com/BerriAI/litellm) — **Verified MIT.** One endpoint across providers, so switching provider is a configuration change rather than a rewrite.
    - **Model Context Protocol** — [modelcontextprotocol.io](https://modelcontextprotocol.io/) — **Verified:** the site describes MCP as "an open-source standard for connecting AI applications to external systems" and likens it to "a USB-C port for AI applications". **Not verified there:** the landing page does not state that a server exposes an enumerable tool list a client can enumerate and call, and it names no maintainer, spec version or licence. The "tool list is the permission boundary" argument above is mine, and the enforcement sits in the AI service rather than in the protocol.
    - **Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni and Liang** — [*Lost in the Middle: How Language Models Use Long Contexts*](https://arxiv.org/abs/2307.03172) (arXiv preprint; the record notes acceptance in TACL, 2023) — **Verified:** performance "is often highest when relevant information occurs at the beginning or end of the input context" and "significantly degrades when models must access relevant information in the middle of long contexts". The reason stage 5 of the retrieval path budgets and orders rather than concatenating.
    - Provider terms that the "excludes training, zero retention where eligible" control rests on: [Anthropic commercial terms](https://www.anthropic.com/legal/commercial-terms) · [OpenAI API data controls](https://developers.openai.com/api/docs/guides/your-data) · [Z.AI privacy policy](https://docs.z.ai/legal-agreement/privacy-policy).

=== "Hosting & Context"
    Why the hub is not in a Middle East region.

    - **The Register** — [*AWS says drones hit two of its datacenters in UAE*](https://www.theregister.com/2026/03/02/amazon_outages_middle_east/) · **Developing Telecoms** — [*AWS's war-damaged data centres in Bahrain and UAE still offline*](https://www.developingtelecoms.com/telecom-technology/data-centres-networks/20842-awss-war-damaged-data-centres-in-bahrain-and-uae-still-offline.html) — together, the basis for treating regional cloud loss as a planning assumption rather than a scenario.
    - **AWS** — [EC2 M7i instance types](https://aws.amazon.com/ec2/instance-types/m7i/) — **Verified:** `m7i.4xlarge` is 16 vCPU / 64 GiB.
    - **CISA and partners** — [*AA26-097A*](https://www.ic3.gov/CSA/2026/260722.pdf) — published with STIX files, which is why it imports into the graph as structured intelligence rather than as a PDF someone reads once. Cited in Part 1 as customer context.
