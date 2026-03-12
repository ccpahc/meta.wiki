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
| | Contact Cosma/Dirac RSE (Gochman) | Samantha |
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