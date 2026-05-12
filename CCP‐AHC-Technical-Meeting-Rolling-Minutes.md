# 5 May 2026  

Meeting took place hybrid (Microsoft Teams)  
Present: Eamonn (online), Emily (MJC), Samantha (MJC)

## Executive Summary

The meeting focused on progressing multiple technical workstreams, particularly:

- Discussing **WISE deployment on EOSC infrastructure**, including GPU-based indexing strategy and documentation readiness.
- Coordinating **Galaxy-related activities**, including training (Galaxy Training Academy) and identifying internal expertise.
- Initiating and prioritising **vision-language model (VLM) deployment on Hamilton and Bede systems**.
- Continuing **CodeMeta adoption and repository listing work**, with a near-term goal of publishing a minimal public index.
- Planning for upcoming **training events, summer school contributions, and the September Town Hall**.

Several tasks remain exploratory or underspecified (e.g. ASR benchmarking revisit, Manchester training support), and some require clarification or confirmation before formal issue creation.

---

## Detailed Discussion Breakdown

### 1. WISE Deployment (EOSC EU)

- **Emily** demonstrated progress deploying WISE on EOSC infrastructure.
- Key technical constraint identified:
  - GPU-intensive indexing phase → proposal to use ephemeral GPU containers, then revert to CPU.
- Short-term goal:
  - Produce installation instructions for WISE on EOSC EU Node and share with WISE team.
  - Engage WISE maintainers about contributing documentation.
- Existing GitHub issue already covers WISE work; **no new issue required**.
- Multiple related improvements (containerisation, scripts) should be consolidated under this issue.

---

### 2. Galaxy Workstream

#### 2.1 Galaxy Training Academy (week of 18 May)
- Introduced by **Eamonn**:
  - Global self-paced training with CCP/DISKAH running a **UK cohort Slack channel**.
- Objectives:
  - Build community visibility.
  - Gather feedback on training content.
  - Support peer-learning rather than formal technical support.
- Expected involvement:
  - ~3–4 hours participation recommended.
  - Focus on **Digital Humanities (DH) tutorials**.

**Assignments (informal)**:
- **Emily / team members**: optional participation.
- **Karina + Eamonn**: coordinating cohort.

#### 2.2 Galaxy Capability Development
- Two levels identified:
  - End-user workflows (training focus)
  - Administration/tool wrapping (strategic capability gap)
- Upcoming opportunity:
  - Galaxy Conference (France, late June) + hackathon (25–26 June)
- Plan:
  - Eamonn attending in person
  - Potential remote participation by team
  - Build internal capability for tool wrapping and Galaxy deployment.
    - No defined owner for admin-level Galaxy capability development.

---

#### 2.3 Identifying Galaxy Expertise (STFC)

- Lack of identified Galaxy support expertise in STFC; to escalate

---

### 3. Vision-Language Models (VLM) and GPU Work

#### 3.1 Hamilton (Durham HPC)

- GPUs now available and usable in testing
- Proposed task
  - Test deployment of **KCL Batch Visual Question Answering (VQA)** tool.
  - Produce:
    - Performance benchmarks (throughput, VRAM)
    - Deployment documentation
- Initial testing
  - Demonstrate capability at **DH Town Hall**
  - Enable “clinic-style” onboarding for researchers.

---

#### 3.2 UvA / vLLM-based Workflow (Lower Priority)

- Alternative VLM pipeline (University of Virginia):
- More maintainable, flexible, modern architecture.
- Dependencies:
  - Bede documentation for vLLM (currently incomplete)

---

#### 3.3 Strategic Direction

- Potential to develop Bede as DH platform
- Future idea:
  - Workshops / clinics for DH users, testing first at Durham

---

### 4. CodeMeta / Repository Listing

- Progress update from Emily:
  - Pull requests being submitted to repositories.
  - Low response rate so far 
  - Continue submissions regardless of response.
- Short-term goal (Eamonn):
  - By early June:
    - Publish **minimal public list of repositories + maintainers** (not full HTML CodeMeta interface).
- Implementation:
  - Manual Markdown-based addition to the site acceptable.
  - CodeMeta remains source of truth.

**Owner**:
- **Emily*

---

### 5. Training and External Engagement

#### 5.1 RSE / AHC Summer School (June–July)
- Potential CCP contribution:
  - Port training materials or support infrastructure.
  - Unclear whether Manchester wants CCP support
- Action:
  - Eamonn to clarify with organisers and Manchester Research IT

---

#### 5.2 UK DRI meeting (early June)

- Mentioned by **Eamonn**.
- Strategic importance: positioning CCP-AHC over the next 3-5 years

---

### 6. Town Hall Planning (September 16–17 2026)

- Location: STFC Rutherford Appleton Laboratory (Didcot).
- Format:
  - 16th afternoon: technical/training sessions.
  - 17th: main event (presentations, discussions).
- Objectives:
  - Inform **5-year roadmap and funding case**.
  - Assess project portfolio and collaborators.

- RSEs should prioritise:
  - Understanding stakeholders
  - Identifying strengths, gaps, collaboration opportunities

---

### 7. Open Issues Review

- **High priority**:
  - CodeMeta activities progressing.
- **Mid priority**:
  - Training resource for RSE summer school issue (#7):
    - Underspecified
    - Priority to be increased pending clarification.

---

## Potential Tasks

| Category | Task | Owner |
|----------|------|-------|
| Infrastructure | Develop WISE deployment documentation for EOSC EU node and share | Emily |
| Infrastructure | Explore GPU container approach for WISE indexing | Emily |
| Documentation | Tip WISE maintainers for EOSC deployment docs | Eamonn |
| Training | Participate in Galaxy Training Academy (UK cohort Slack, DH tutorials) | Team |
| Capability Development | Build Galaxy admin/tool-wrapping capability within team | Unassigned (needs owner) |
| Stakeholder Engagement | Identify Galaxy expertise within STFC via escalation | Eamonn |
| HPC / AI | Deploy KCL VQA tooling on Hamilton and benchmark performance | Emily |
| HPC / AI | Prepare VLM deployment documentation for Hamilton users | Emily |
| HPC / AI | Assess UvA/VLLM workflow and Bede portability | Emily / Team |
| Documentation | Follow up on missing Bede VLLM documentation | Emily (via Karen/Nicholas) |
| Outreach | Prepare lightning talk on VLM capabilities | Eamonn |
| Project Delivery | Continue CodeMeta pull requests across repositories | Emily |
| Project Delivery | Create interim public list of repositories (Markdown site) | Emily |
| Training Coordination | Confirm whether Manchester wants CCP training support | Eamonn |
| Strategy | Prepare inputs for national compute discussion | Eamonn |

---

## Flagge Gaps

- **ASR benchmarking revisit**: mentioned but not discussed or assigned.
- **Galaxy admin capability**: recognised need but no owner or plan.
- **GPU container feasibility for WISE**: not technically validated yet.
- **Some tasks may not yet exist as GitHub issues**: explicitly noted by Eamonn—require formalisation.

---

# 21 April 2026  

Meeting took place online (Microsoft Teams)  
Present: Eamonn, Thomas, Emily, Karina

## Executive Summary

The meeting centred on a technical walkthrough of deploying the WISE image search application within the EOSC/EU container infrastructure, led by Emily. The group reviewed the current deployment approach (container-based, using TOSCA), discussed costs and performance trade-offs (CPU vs GPU), and explored future directions. Key themes included: whether and how to support GPU-based, one-off indexing jobs; improving data ingestion directly from IIIF/IA collections rather than static ZIPs; enriching metadata in the UI; and potential engagement with the WISE maintainers to contribute EOSC-focused deployment documentation. Several exploratory and preparatory actions were identified, alongside a broader horizon scan of related CCP-AHC technical strands (Galaxy, ASR benchmarking, training, and staffing).

---

## Detailed Discussion Breakdown

### 1. Current WISE Deployment (Demonstration)
- **Emily** presented:
  - A working deployment of WISE on EOSC using containers defined via a TOSCA YAML file.
  - Use of persistent volumes and an overridden container entry point to:
    - Pull images and vectors from GitHub 
    - Then launch the web app via `serve.py`.
  - No custom Docker image was required; configuration is achieved by overriding the entry command in TOSCA.
- **Eamonn** emphasised the value of seeing the user-facing interface early to contextualise the infrastructure discussion.

### 2. Architecture and Access
- The application is:
  - Deployed in the cloud,
  - Publicly accessible via a generated endpoint (no login required for the UI),
  - Protected at the control-plane level (login required for container management).
- Subdomains/endpoints are partially auto-generated but configurable in TOSCA (per Emily).

### 3. Compute Sizing, Cost, and Performance
- **Emily** outlined costs:
  - Minimum CPU-only deployment: ~22 cores, ~5 credits/day.
  - GPU-enabled nodes: hundreds of credits/day.
- Indexing was done manually on Emily’s laptop (slow, CPU-only).
- **Key discussion points:**
  - GPU is likely needed for scalable indexing and possibly for query embedding at scale.
  - For small numbers of users and images, CPU-only query embedding may be acceptable.
  - Caching results of GPU-intensive indexing was strongly recommended to avoid repeat costs.

### 4. Indexing as a First-Class EOSC Task (Open Question)
- **Eamonn’s proposal:**
  - Treat indexing as a one-off, GPU-intensive job that runs once, writes to shared storage, and then terminates.
- **Open technical uncertainty:**
  - Whether TOSCA can express “run-once” containers distinct from long-running services.
  - Emily had not found a way to do this yet.
- Agreement that TOSCA documentation/specification needs investigation.

### 5. Data Ingestion from IIIF / IA
- Current approach uses pre-downloaded image bundles.
- **Future direction proposed by Eamonn:**
  - Accept a IIIF/IA collection manifest or URL directly.
- **Emily’s experience:**
  - Collections-of-collections caused complications; generic download scripts struggle here.
- Consensus:
  - Full generality may be unrealistic.
  - A pragmatic script-based approach may be sufficient, with limitations documented.

### 6. Metadata Enrichment
- Currently, WISE mostly displays filenames.
- **Eamonn** suggested:
  - Extract and surface richer IA/IIIF metadata (title, date, etc.) from manifests in the UI.
- This was positioned as a potential enhancement rather than a firm commitment.

### 7. Engagement with the WISE Project
- **Eamonn’s suggestion:**
  - Contact WISE maintainers to:
    - Inform them that their container runs successfully on EOSC,
    - Potentially contribute deployment instructions for EOSC/EU nodes.
- **Emily’s position:**
  - Prefer to experiment further and clarify the technical story before making contact.

### 8. Broader Horizon Scan (Other CCP-AHC Work)
- **Galaxy**
  - Emily noted EOSC’s ability to deploy Galaxy portals on clusters.
  - Eamonn discussed Galaxy’s role in EOSC (usegalaxy.eu) and why running a new UK instance is unlikely in the short term.
- **ASR Benchmarking**
  - Mentioned as unassigned; linked to earlier Bede work and library collaborations (Eamonn).
- **Staffing**
  - Ongoing to identify Galaxy expertise within STFC; Eamonn to escalate with a co-investigator.
- **Training and Maturity Models**
  - Training resources ongoing (Eamonn and Samantha).
  - Project maturity taxonomy and evaluation matrix acknowledged as low priority right now.

---

## Project Management Actions

| Category | Task | Owner |
|-------|------|-------|
| WISE / Infrastructure | Investigate whether TOSCA supports one-off / run-once containers for GPU-intensive indexing (documentation/spec review). **Ambiguity:** unclear if technically possible. | Emily Wilkinson |
| WISE / Infrastructure | Explore adapting existing WISE container entry point (or a new one) to perform indexing as a discrete step writing to persistent storage. **Unclear if this becomes a formal task yet.** | Emily Wilkinson |
| Data Ingestion | Prototype or document an approach to ingest images from an IA/IIIF manifest or collection URL instead of a static ZIP. **Ambiguity:** scope and robustness not yet defined. | Emily Wilkinson |
| WISE / Features | Identify opportunities to extract and display richer IA/IIIF metadata (e.g. title, date) in the WISE UI. **Exploratory – not yet a committed task.** | Unassigned |
| Collaboration / Outreach | Identify an appropriate place in WISE documentation to describe EOSC/EU deployment; prepare for potential engagement with WISE maintainers. | Emily Wilkinson (with Eamonn Bell) |
| Governance / Tracking | Create or update GitHub issues to capture the above exploratory tasks, explicitly flagging uncertainties and assumptions. | Eamonn Bell |
| Horizon Scanning | Keep ASR benchmarking task visible; clarify ownership and relevance to CCP-AHC. **Unassigned and low clarity.** | Unassigned |
| Capability Building | Escalate internally to identify STFC staff with Galaxy expertise for CCP-AHC in-kind contribution. | Eamonn Bell |

---

## Notes on Uncertainty
- Several “tasks” discussed are exploratory rather than fully agreed deliverables.
- In particular:
  - One-shot GPU indexing via TOSCA,
  - Generic IA collection ingestion,
  - Metadata enrichment,
  should be tracked as **investigations/spikes** rather than delivery commitments until clarified.

# 10 March 2026

Meeting took place online (Microsoft Teams)  
Present: Eamonn, Samantha, Emily

## Executive Summary
The CCP-AHC Technical Delivery Team meeting focused on three major areas:

- **Project management processes** — meeting recording, minute-taking, and use of GitHub Projects/Kanban for tracking work.
- **CodeMeta and registry development** — Emily reported on CodeMeta generation tools, limitations, and workflow for generating/validating metadata for community-submitted codes.
- **Upcoming activities and dependencies** — code-review training, HPC training material adaptation, EOSC EU Node exploration, and RSE support for an archaeology-focused hackathon.

---

## 1. Opening and Context
Eamonn and Samantha briefly discuss HPC SIG and staffing constraints in platform teams.

---

## 2. Code Review Training Scheduling
- Proposed dates in March/April conflict with Samantha’s DRI retreat and CHI conference.
- Samantha can attend **6–8 May** and will respond to Clare.
- Eamonn suggests finalising dates with **Samantha, Emily, and Thomas** first before notifying code owners.

---

## 3. GitHub Project / Kanban Usage
- Samantha and Emily created an initial Kanban board.
- Visibility currently internal; may need a public-facing version later.
- Issues from external repositories **can** be added to the board.
- Board may serve as a shared view of community-aligned work even if repos remain outside the CCP organisation.

---

## 4. CodeMeta Generation & Registry

### Emily’s findings
- One generator auto-extracts metadata from GitHub but requires manual correction.  
  _“It needs some editing to go from what's generated to something that's good enough.”_
- HTML generator required a bit of hacking to run locally.
- Contributor extraction is inconsistent.

### Workflow discussion
Two options:
1. CCP team generates CodeMeta and sends to owners.
2. Ask owners to run the tool.

Emily recommends **CCP generates initial CodeMeta** due to inactive repos.

### Next steps
- Emily to process 5–6 more codes to refine minimum metadata standard.
- CCP will later submit PRs adding CodeMeta files with explanatory text.

### Ownership & communication
Eamonn will draft a message to code submitters including:
- Workflow explanation  
- Consent request  
- Maintainer information  
- PR expectations  

### Badges & maturity levels
- Discussion on active/inactive badges and their limited interpretability.  
- CCP may develop a maturity taxonomy (early-stage / emerging / mature).
- Custom SVG badges are possible.

---

## 5. CodeMeta-to-HTML Tool
- Tool is a Python static HTML generator; could be containerised.
- Eamonn suggests contributing fixes upstream if CCP depends on it.

---

## 6. HPC Training Materials (KCL → Manchester)
- KCL’s DHHPC materials require adaptation for Manchester infrastructure.
- Eamonn suggests MKDocs with site-specific tabs/parameterisation.
- Samantha notes host differences (Hamilton, Bede, NCC, Cosma).
- Potential collaboration with Dirac/Cosma RSE (Gokmen).

---

## 7. EOSC EU Node Testing
- Eamonn presenting EU Node at the community forum; will record the session.
- Collect user login issues (attribute release, privileges, ID provider inconsistencies).
- Goal: create a troubleshooting resource.

---

## 8. Blog Posts & Community Engagement
- Samantha’s blog post encouraged others to contribute.
- Blog may help define a common “use case template”.

---

## 9. Fellows Programme & Hackathon
- New cohort workshop: **15–16 April, Brighton**.
- Samantha unavailable.
- Hackathon on **17 April** requires RSE support with geospatial/archaeology experience.
- Samantha suggests to find colleague raise it at the RSE meeting.
- Possible outreach to Archaeology as well.

---

## Action Table

| Category | Task | Owner |
|---------|------|--------|
| **Code Review Training** | Confirm availability for May 6–8 | Samantha, Emily, Thomas |
| | Finalise dates and notify code owners | Clare & Eamonn |
| **CodeMeta Workflow** | Process next 5–6 codes | Emily |
| | Add workflow summary to CodeMeta issue | Emily |
| | Draft email to code submitters | Eamonn |
| | Prepare PR template text | Eamonn |
| | Investigate custom maturity taxonomy | Eamonn & Samantha |
| | Explore custom badge generation (SVG) | Samantha |
| **CodeMeta-to-HTML Tool** | Document required fixes/hacks | Emily |
| | Evaluate containerisation / upstream contribution | Emily (with Eamonn) |
| **GitHub Project / Kanban** | Decide on internal vs public visibility | Team |
| | Consider “catch-all” public board | Team |
| **HPC Training Adaptation** | Identify site-specific differences (Durham case) | Samantha |
| | Explore MKDocs parameterisation | Eamonn |
| | Contact Cosma/Dirac RSE | Samantha |
| **EOSC EU Node** | Record walkthrough | Eamonn |
| | Collect login issues | Eamonn |
| | Draft troubleshooting resource | Eamonn |
| **Fellows Programme & Hackathon** | Identify RSE for 17 April | Samantha |
| | Consider outreach to Archaeology | — |

---

## Ambiguities / Flags
- **Maturity taxonomy:** No concrete proposal yet.  
- **Scope of CodeMeta-to-HTML improvements:** unclear if developer time will be committed.  
- **Public Kanban board:** visibility/governance undetermined.  
- **HPC training adaptation:** unclear whether Manchester or Durham is the primary target.  
- **Hackathon RSE support:** Colleague suggested but not confirmed.

---

_Minutes prepared from transcript by Copilot using EB prompt._

---

# 24 February 2026

Meeting took place online (Microsoft Teams)  
Present: Eamonn, Samantha, Emily, Karina

## Executive Summary

The meeting focused on three major strands of work for CCPAHC technical delivery:

- **Whisper ASR case study and next‑step technical development** — led by *Samantha Finnigan*, with strategic input from *Eamonn Bell* and *Karina Rodriguez Echavarria*. Discussion covered Whisper on Bede, parameter optimisation, detection of transcription errors, and documentation/deployment opportunities.
- **Galaxy workflows** — highlighted as a stepping‑stone platform for DH workflows. Tasks include onboarding RSEs, wrapping tools, and shaping a future DH subdomain.
- **Review and prioritisation of open technical tasks** — including CodeMeta work for submitted codes (high priority), fixing the Galaxy OpenRefine tool, and testing VGG's **Wise** deployment on the EOSC EU node.

Emphasis was placed on coordination across DH infrastructure, researcher onboarding, and ensuring case‑study work aligns with CCP-AHC priorities.

---

## 1. Whisper / ASR Work on Bede

### Progress and Observations

*Samantha* presented a **draft case study** based on a corpus of **892 patient‑experience audio files**, now running with Whisper on Bede.

Key challenges:

- Background music, fade‑ins, and variable audio quality causing hallucinated ASR outputs.
- Repeated hallucination loops (e.g., “the doctor came into the room…”) due to high‑confidence incorrect tokens.
- Experiments conducted with **VAD**, **temperature**, **beam size**, and **best_of** parameters.
- No systematic parameter search framework; manual verification still required.

### Technical Gaps and Opportunities

- Systematic parameter optimisation (grid search when ground truth available).
- Tools to detect transcription loops or anomalies at scale.
- Clear documentation/examples for Whisper within CCP-AHC.
- Better debugging pipelines and clearer definitions of “optimal” parameters.

### Dissemination and Alignment

- Bede case study due end‑March.
- CCP-AHC output must add value beyond Bede.
- CCP-AHC identified need for Whisper should be cited in the use case.

---

## 2. Galaxy Workflows (usegalaxy.eu)

### Rationale and Strategic Importance

Galaxy is positioned as:

- A **low‑barrier prototype environment** for DH workflows.
- A mechanism for **democratising access** to AI/automation for researchers without HPC access.
- A potential **UK or EU DH Galaxy subdomain**.

### Skills and Onboarding

- Onboarding RSEs is a near‑term priority (login, upload data, run sample workflows).
- Competent programmers should get familiar within a few days.

### Medium‑Term Vision

- Need for a **Galaxy champion** within Durham/CCP-AHC?
- Skills required: tool wrapping (XML), plugin development, remote compute integration, workflow scaling.
- Galaxy lowers barriers for researchers who can't yet articulate HPC workflows.

---

## 3. Task Review and Prioritisation

### High‑Priority Items

- **CodeMeta integration for  codes**  
  Owner: *Emily* (coordinated by Samantha)  
  Target: progress in next 2–3 weeks.

### Other Tasks

- **Galaxy onboarding**
- **Fix OpenRefine Galaxy tool** (multigroup demand; likely shutdown‑behaviour issue; requires debugging)
- **Deployment of Wise (VGG image‑search) on EOSC EU node**  
  Tasks: provision GPU VM, verify permissions/roles, create TOSCA/YAML deployment descriptor  
  Use cases: CLIP‑based similarity search for collections with infrequent updates
- Investigate GPU availability on EOSC
- Prepare CCPAHC meeting on EOSC onboarding
- Explore cross‑institution use of Galaxy (e.g., Biosciences)

---

## Actions

### Whisper / ASR Work (Bede)

| Task | Owner |
|------|-------|
| Create framework for parameter optimisation (temperature, beam size, loop‑detection tooling) | TBD |
| Develop documentation + example scripts for Whisper on Bede/other platforms | Samantha |
| Investigate speaker diarisation workflow extension | TBD |
| Produce public‑facing write‑up/blog aligned with CCPAHC roadmap | Samantha; oversight: Eamonn |
| Develop portability scripts (Bede → Dawn → Hamilton → KCL, etc.) | TBD |
| Improve batching strategy for short Whisper jobs (reduce Slurm overhead) | Samantha |

### Galaxy Work

| Task | Owner |
|------|--------|
| Onboard RSEs to usegalaxy.eu (login, sample workflow, data I/O) | All |
| Fix OpenRefine Galaxy tool | TBD |
| Scope role of UK DH Galaxy Champion | Eamonn |
| Investigate Biosciences’ Galaxy usage | TBD |

### CodeMeta

| Task | Owner |
|------|--------|
| Implement CodeMeta extraction + integration for submissions | Emily (primary), coordinated by Samantha |

### Wise Deployment / EOSC EU Node

| Task | Owner |
|------|--------|
| Deploy test instance of Wise | Likely Samantha; advising: Eamonn |

### EOSC EU Node Onboarding

| Task | Owner |
|------|--------|
| Prepare community workshop for live login testing | Eamonn |
| Draft guidance for institutions on EOSC attribute release | Eamonn + Karina |

### Cross‑Project / Strategic

| Task | Owner |
|------|--------|
| Coordinate with Bede project owners on overlap with CCP-AHC | Samantha |
| Review need for Galaxy training (e.g., tool‑dev course) | Samantha (assessment), Eamonn (strategy) |
| Identify cross‑institution interest in transcription workflows (KCL, Sheffield, etc.) | Eamonn |

---

## Ambiguities / Flags

- Scope of Galaxy onboarding (depth, workflows) undefined.
- Long‑term maintenance responsibilities for Galaxy tools unassigned.
- Need coordination to ensure Whisper work integrates with Bede case‑study outputs.

---

_Minutes generated from transcript by Copilot using EB prompt._
