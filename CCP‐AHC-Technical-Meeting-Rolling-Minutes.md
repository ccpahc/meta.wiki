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

# 2026-02-24

Meeting took place online (Microsoft Teams)  
Present: Eamonn, Samantha, Emily, Karina

## Executive Summary

The meeting focused on three major strands of work for CCPAHC technical delivery:

- **Whisper ASR case study and next‑step technical development** — led by *Samantha Finnigan*, with strategic input from *Eamonn Bell* and *Karina Rodriguez Echavarria*. Discussion covered Whisper on Bede, parameter optimisation, detection of transcription errors, and documentation/deployment opportunities.
- **Galaxy workflows** — highlighted as a stepping‑stone platform for DH workflows. Tasks include onboarding RSEs, wrapping tools, and shaping a future DH subdomain.
- **Review and prioritisation of open technical tasks** — including CodeMeta work for submitted codes (high priority), fixing the Galaxy OpenRefine tool, and testing VGG's **Wise** deployment on the EOSC EU node.

Emphasis was placed on coordination across DH infrastructure, researcher onboarding, and ensuring case‑study work aligns with CCP-AHC priorities.

---

## 1. Whisper / ASR Work on BEDE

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

### Whisper / ASR Work (BEDE)

| Task | Owner |
|------|-------|
| Create framework for parameter optimisation (temperature, beam size, loop‑detection tooling) | TBD |
| Develop documentation + example scripts for Whisper on BEDE/other platforms | Samantha |
| Investigate speaker diarisation workflow extension | TBD |
| Produce public‑facing write‑up/blog aligned with CCPAHC roadmap | Samantha; oversight: Eamonn |
| Develop portability scripts (BEDE → Dawn → Hamilton → KCL, etc.) | TBD |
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
