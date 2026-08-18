#  28 July 2026  

**Attendees:** Eamonn Bell (Teams), Emily Wilkinson (Teams) 

## Executive Summary

The meeting focused on three main areas:

1. **Preparation for the September CCP-AHC Town Hall (16-17 September)**, including agreement on a "bite-sized" technical training format rather than a single long FAIR software session. Multiple short presentations from CCP-AHC team members and external experts were favoured.

2. **Progress on MLCommons speech recognition benchmarking on Bead**, primarily undertaken by Emily. CPU execution has been demonstrated, but GPU execution remains blocked by library and environment issues. The discussion expanded into data management, benchmark architecture, performance comparisons, and possible future dissemination of results. 

3. **Strategic technical exploration work**, including Galaxy and LLM integration on EOSC EU Node, Terraform-based deployment automation, and future engagement with EasyBuild/EasyConfigs as a software packaging and distribution mechanism for HPC environments. These discussions generated several candidate work packages, although many remain exploratory rather than formally approved tasks. 

## Detailed Discussion Breakdown

## 1. September Town Hall Planning

### Proposed training format

Discussion on the planned Town Hall and the commitment to provide an optional training session on FAIR research software practices. 

Two possible approaches were discussed:

- A single extended training session on FAIR software. 
- A collection of shorter "bite-sized" training sessions covering multiple topics. 


Ideas proposed included:

- CodeMeta and software metadata. 
- Docker-to-Apptainer conversion. 
- Python package distribution. 
- Distribution of Python software as standalone executables. 
- GitHub Actions workflows. 
- CI/CD practices. 
- Automated testing. 

### Outcome

Consensus emerged around:

- A portfolio approach with approximately five presenters. 
- Sessions of roughly 20 minutes each. 
- Inclusion of external contributors, including STFC staff and potentially European project representatives. 
- Informal dinner/networking opportunity before the Town Hall

---

## 2. MLCommons Speech Recognition Benchmark Work

### Current status

Emily reported that most recent CCP-AHC effort has focused on deploying the MLCommons speech recognition benchmark on Bede. 

Progress:

- CPU execution has been achieved.
- GPU execution remains unresolved.
- Current blockers appear to involve libraries and environment configuration. 

To discusg with Bede infrastructure staff whether common benchmark datasets could be provided centrally as maintained reference datasets, rather than being duplicated by users. 

Other considerations

- Whether benchmark runs should use container-built binaries. 
- Whether benchmark runs could instead use HPC-optimised module-provided binaries. 
- Potential performance comparisons between those approaches. 

### MLCommons leaderboard discussion

Emily identified what appeared to be a results submission process within MLCommons. 

Discussion explored:

- Whether partial benchmark submissions are allowed. 
- Whether Bede could contribute results. 
- How many UK sites currently participate. 

### Outcome

No decision was made to submit benchmark results.

Instead:

- Publication/documentation of deployment experiences was viewed as a valuable output. 
- Submission to MLCommons remains exploratory and unresolved. 

---

## 3. Galaxy and EOSC Work

### Existing situation

Discussion acknowledged that the team has limited practical Galaxy administration experience despite having accounts and familiarity with the platform. 

### Proposed technical direction

Propose investigating:

- Galaxy deployment on EOSC EU Node. 
- Integration of Galaxy with LLM services. 
- Use of Ollama as an OpenAI-compatible endpoint. 
- Composition of existing EOSC services into a coherent demonstrator. 

### Intended outcome

The proposed proof of concept would demonstrate:

- Deployment of Galaxy. 
- Provision of an EOSC-hosted LLM endpoint. 
- Communication between Galaxy and the LLM service. 
- AI-enabled workflows within EOSC infrastructure. 

Emily suggested a potentially simpler topology:

- Using existing Galaxy infrastructure. 
- Connecting it to a separately hosted EOSC-based LLM endpoint. 
- Avoiding maintenance of a dedicated Galaxy deployment. 

Question: how current proof-of-concept activities are being translated into visible impact and community benefit. 

- Current activity is largely capacity building. 
- Longer-term goals include costing, operationalising and potentially funding successful demonstrators as services. 

---

## 4. Terraform Exploration


Following experience deploying Jupyter environments on EOSC, EOSC support staff reportedly recommended Terraform. 

- Repeatable deployment. 
- Faster provisioning. 
- Reduced manual configuration. 
- Better utilisation of EOSC credits. 
- Potential for fully automated infrastructure deployment workflows. 

### Outcome

Strong interest was expressed, but no formal task ownership was established. 

---

## 5. Software Packaging and EESSI


EESSI as a software packaging and distribution mechanism for HPC environments.  

- Widely adopted by EuroHPC infrastructure. 
- Potential route to broad dissemination of CCP-AHC-related software. 
- Could simplify deployment across diverse HPC architectures. 

Packaging Whisper as an EasyBuild package after current container-related work matures. 

No immediate implementation task was agreed. 

---

# Project Management Actions

| Category | Task | Owner |
|----------|------|--------|
| Town Hall Planning | Produce shortlist of bite-sized training topics and draft programme for September Town Hall | Eamonn |
| Town Hall Planning | Define final session structure (approximately 20-minute talks) and identify presenters | Eamonn |
| Town Hall Planning | Explore inviting STFC contributors and external European technical experts | Eamonn |
| Town Hall Planning | Prepare presentation material on containerisation, GitHub Actions, Python packaging or related FAIR software topics (topic not yet finalised) | Emily Wilkinson *(tentative)* |
| Community Engagement | Investigate informal dinner/networking arrangements around Town Hall | Eamonn |
| Benchmarking | Continue MLCommons speech-recognition benchmark deployment on Bead, focusing on GPU execution | Emily |
| Benchmarking | Investigate GPU library/configuration issues blocking execution | Emily |
| Infrastructure | Discuss reference dataset provision model with Bead infrastructure team | Eamonn |
| Dissemination | Document and publish experiences deploying MLCommons benchmarks on Bead | To be assigned |
| EOSC/Galaxy | Explore Galaxy + LLM proof-of-concept architecture on EOSC EU Node | **Unassigned**  |
| EOSC/Galaxy | Evaluate Galaxy integration with externally hosted LLM endpoint | **Unassigned** |
| EOSC/AI | Deploy and evaluate Ollama endpoint on EOSC EU Node | **Unassigned** |
| Infrastructure Automation | Investigate Terraform-based EOSC deployment workflows | Emily/Samantha |
| Software Packaging | Engage potential EESSI expert from University of Ghent for future talk or collaboration | Eamonn Bell |

---

# Recommended GitHub Issues

## High Priority

1. MLCommons speech-recognition benchmark: resolve GPU execution on Bead.
2. September Town Hall: finalise technical training programme and presenters.
3. Prepare FAIR software bite-sized training content.

## Medium Priority

4. Investigate Bead reference dataset/service model for large benchmark datasets.
5. Document MLCommons deployment workflow, including Docker-to-Apptainer conversion.
6. Terraform evaluation for EOSC deployment automation.

## Low Priority / Discovery

7. Galaxy + Ollama proof-of-concept on EOSC EU Node.
8. EOSC-hosted OpenAI-compatible endpoint experimentation.
9. EasyBuild assessment for CCP-AHC software dissemination.
10. MLCommons leaderboard submission feasibility assessment.


#  30 June 2026  

**Attendees:** Eamonn Bell (Teams), Samantha Finnigan (Teams), Emily Wilkinson (Teams), Clare Collyer (Teams) 

## Executive Summary

The meeting focused primarily on backlog grooming, GitHub issue management, and improving project tracking structures rather than reviewing substantial new technical deliverables. The team reviewed existing GitHub issues, closed completed work, created new epic structures, clarified issue ownership and priorities, and introduced a new mechanism for identifying under-specified work items. 

Key outcomes included:

- Agreement to close the EOSC-related issue associated with the completed blog post and create a broader EOSC/EOSC EU Node epic structure. 
- Creation of epic-based organisation for both EOSC and Galaxy-related workstreams. 
- Review of progress on the Galaxy–IIIF integration work, identifying metadata handling limitations and a likely need for a dedicated Galaxy import tool. 
- Progress review of the CodeMeta work, with recognition that most original objectives have been completed. 
- Discussion of a future public-facing software directory and its possible treatment as a separate epic. 
- Introduction of a new GitHub label/process for identifying issues that require further specification before active development. 
- Reprioritisation of several backlog items and clarification of assignment and contribution workflows. 
- Discussion of future speech recognition and AI-for-science activities, including potential use cases from forthcoming PhD projects using Imperial War Museum oral history collections. 
- Agreement that the backlog is now in a substantially better-organised state than before the meeting. 


## 1. Meeting Administration

- The team noted that notes from a previous meeting were missing from the rolling minutes. 
- Clare Collyer to catch up and update the missing records. 
 

---

## 2. EOSC Workstream Restructuring


Emily reviewed an EOSC-related GitHub issue (#4), noting that it was poorly scoped and difficult to determine whether it represented a completed task or an ongoing area of interest. 

- Agreement reached to:
  - Close the existing issue.
  - Create an EOSC competency/tools epic.
  - Link related tasks under the new structure. 

---

## 3. GitHub Governance and Issue Taxonomy

A substantial portion of the meeting focused on improving GitHub workflow practices. 

### Improvements Agreed

- Use epics as containers for larger workstreams.
- Link child issues to parent epics.
- Create clearer work hierarchies.
- A new Galaxy infrastructure/competency epic was proposed and populated with existing Galaxy-related work. 
- Many issues currently represent ideas rather than actionable tasks.
- There is no simple way to distinguish mature work from undeveloped concepts.
- Introduce a label such as `Requires Detail` and `Under-specified`

This was accepted in principle and began being applied during the meeting. 

---

## 4. Galaxy + IIIF Integration

Work completed by Emily

- Created a test Galaxy workflow. 
- Imported data from a IIIF repository (Edis photographic negatives collection). 
- Tested extraction of identifiers and metadata. 

Metadata quality issues were identified:

- Metadata fields were inconsistent. 
- Dataset labels frequently defaulted to meaningless values (often simply "1"). 
- Many imported identifiers were not useful. 
- Useful labels existed in manifests but were not exposed via the current import approach. 

Eamonn proposed:

- Moving beyond repository-based imports. 
- Developing a dedicated Galaxy data-import tool. 
- Allowing richer metadata selection and mapping during import. 
- Potential collaboration with developers in Germany and Switzerland who share similar requirements. 


---

## 5. CodeMeta Activities


The team reviewed the CodeMeta issue.

Consensus:

- Most of the original deliverables have been completed. 
- Repository structure and standards are largely established. 
- Existing issue checklist is effectively complete. 

Discussion led by Eamonn:

- The larger objective is not merely CodeMeta generation. 
- The end goal is a public-facing software directory of community codes. 

Potential New Epic: Community Code Directory


## 6. Wave 2 Community Onboarding

Update from Eamonn Bell:

- Approximately 15–16 prospective participants remain to be contacted. 
- Invitations have not yet been sent. 
- A mail merge has been drafted but contact details still need to be gathered. 
- Invite candidates to submit via the standard software submission form. 
- Do not bypass the established workflow. 

---

## 7. Contribution Workflow Improvements

All reviewed GitHub collaboration practices. Agreement to:

- Prefer branches in shared repositories rather than personal forks where possible. 
- Document branch naming conventions. 
- Update `CONTRIBUTING.md` guidance accordingly. 
- Feature branch names should begin with issue numbers. 
- Example convention documented during the meeting. 

---

## 8. HPC Training Resources

Discussion led by Eamonn.

### Findings

Issue:
- Adapt introductory HPC training resources for multi-site deployment. 

Status:
- No longer time-critical. 
- Original opportunity has passed. 
- External stakeholders chose AWS infrastructure rather than requesting project support. 

Therefore: 

- Reduce priority. 
- Keep the issue open as a future opportunity. 
- Maintain connection with EOSC training-cluster work. 

---

## 9. Speech Recognition and AI Activities


Eamonn Bell reported two new PhD students are expected to start in October. Their work will use a UK GLAM oral history project. They are likely users of speech-recognition infrastructure developed at Durham/N8 CIR.

Potential future need for:

- Data movement discussions. 
- Technical conversations with Imperial War Museum staff. 
- Expansion of project speech-recognition capabilities. 

Eamonn introduced the idea of evaluating MLCommons automatic speech recognition benchmark. Emily expressed interest in undertaking the work if further detail is provided. 


---

# Project Management Actions

| Category | Task | Owner |
|----------|------|--------|
| Governance | Recover missing notes/minutes from previous meeting recording and update rolling minutes | Clare Collyer |
| GitHub | Publish/merge completed EOSC blog post | Eamonn Bell / relevant reviewers |
| GitHub | Review backlog and tag additional under-specified issues | Team |
| Galaxy | Investigate whether metadata can be extracted effectively from IIIF imports | Emily Wilkinson |
| Galaxy | Explore dedicated Galaxy IIIF import tool approach | Eamonn Bell and stakeholders |
| Community Engagement | Gather contact details for Wave 2 software authors | Eamonn Bell |
| Community Engagement | Complete mail merge and outreach to Wave 2 candidates | Eamonn Bell |
| Planning | Determine whether a Software Directory epic should be created | Eamonn Bell and team |
| Website | Review wording of PR #76 and decide whether to merge | Eamonn Bell |
| Speech Recognition | Hold preliminary discussions with GLAM technical staff before October | Eamonn Bell |
| AI / ASR | Further define MLCommons ASR benchmark issue | Eamonn Bell |


---

# 1 June 2026  

Present: Eamonn Bell (Teams), Emily Wilkinson (Teams), Samantha Finnigan (Teams).

## Executive Summary

The meeting focused on three main areas:

1. **CodeMeta and software metadata adoption**
   - The team reviewed feedback from repository maintainers regarding CodeMeta adoption, particularly concerns about duplication of metadata across files.
   - Consensus emerged that partial CodeMeta adoption is preferable to no adoption, with the primary objective being improved discoverability and awareness of metadata standards.
   - A strategic question was raised regarding possible automatic generation of CodeMeta records from existing repository metadata.
2. **Generative AI policy development**
   - The team discussed the need for a CCP-AHC position on generative AI use and disclosure.
   - Agreement was reached that a draft policy should be prepared for discussion at the September CCP-AHC Town hall.
   - The intended focus is on disclosure and responsible use within software development and project outputs rather than broader debates about AI use in research generally. 

3. **Infrastructure, training and workforce development**
   - Updates were provided on Galaxy, DARIAH collaborations, web archive research opportunities, future training activities and UKRI computational infrastructure discussions.
   - The group explored future staffing models that could support digital humanities computing and software sustainability work.
   - Several strategic opportunities were identified but remain exploratory. 

## 1. CodeMeta and Repository Metadata Work

### Outstanding Community Queries

Emily Wilkinson reported a small number of difficult questions from repository maintainers regarding CodeMeta adoption, including one complex query already referred to Eamonn Bell for response. 

Eamonn agreed to respond directly and provide technical justification where required. 

Discussion focused on feedback received through a merge request.

Maintainers expressed concerns that:

- Information should not be duplicated across multiple metadata files.
- Duplicated metadata can become difficult to maintain.
- Existing metadata may already exist in files such as `pyproject.toml`.
- Additional CodeMeta files could become out of sync over time. 

### CCP-AHC Position on CodeMeta

- An incomplete CodeMeta file is preferable to no CodeMeta file.
- One project objective is increasing awareness and adoption of the CodeMeta standard.
- CodeMeta serves as a consistent entry point for software registries and catalogues.
- Discoverability and software preservation are more important project drivers than citation support. 

### Strategic Question: Metadata Harvesting

An unresolved discussion explored whether CCP-AHC should automatically generate CodeMeta records from existing repository metadata.

It is unclear whether this should become a formal development task or GitHub issue. 

---

## 2. EOSC EU Node Blog Post Review

The team discussed the EOSC-related blog post. 

Suggested improvements included: clearer funding acknowledgements. Better explanation of why scientific software examples are relevant to the CCP-AHC community. Consideration of AI-use disclosure within the article. 

---

## 3. Generative AI Policy Discussion

The discussion arose from observations made by Emily regarding disclosure of AI-assisted work and the absence of a project-wide position on generative AI. 

Plan is to develop a draft CCP-AHC AI policy, present that draft at the September town hall.

This should be building on existing responsible AI guidance rather than developing a policy entirely from scratch. 

### Expected Scope

Suggested areas of focus:

- Declaration of AI use.
- AI-assisted software development.
- Responsible use of AI within project outputs.
- AI-related software and infrastructure supported by the project. 

Suggested areas outside the immediate scope:

- General researcher use of generative AI.
- Broader scholarly publishing guidance.
- Institution-wide AI policy questions. 

## 4. Galaxy, DARIAH and Web Archive Activities

### DARIAH and Galaxy Update

Eamonn reported meetings in Rome with Galaxy for Arts-and-Humanities collaborators.

Planned activities include:

- A future hackathon in France.
- Additional training materials.
- Evaluation of tutorial-authoring tools.
- Future blog posts covering Galaxy workflows and training. 

Web archives are being discussed as a potentially important large-scale humanities computing use case.

Topics discussed included:

- Common Crawl datasets.
- slor-wayback.
- Large-scale web archive analysis.
- Potential Galaxy-based workflows.
- Emerging opportunities for humanities researchers to work with infrastructure-scale datasets. 

---

## 5. Galaxy Training Opportunity (Vienna)

Eamonn reported a possible workshop opportunity involving Galaxy training. Funding may be available. The workshop may provide opportunities for workflow demonstrations and training contributions, including from RSEs.

---

## 6. UKRI Infrastructure and HPC Discussion

### National Computing Infrastructure

Eamonn discussed an upcoming UKRI meeting concerning future national computing infrastructure provision.

He suggested CCP-AHC should position itself as:

- A central point of expertise for Arts and Humanities HPC usage.
- A source of practical experience in software deployment and workflow development.
- A community with emerging expertise around Galaxy and computational access. 

### Workforce and Capacity Discussion

Samantha highlighted:

- A need for increased management capacity as technical teams grow.
- The importance of progression pathways for senior technical staff.
- Potential future Principal RSE roles.
- A continuing desire for a dedicated Digital Humanities RSE position.
- Potential collaboration with library and research data management services around data stewardship. 
- Additional technical staff would provide immediate benefit.
- Apprenticeship or junior-level roles could support workforce development.
- Entry-level positions should include progression opportunities into RSE careers. 

---

## 7. Oxford Opportunity Discussion

The team discussed an external opportunity that an RSE intends to pursue.

Concern that aspects of the opportunity appeared structured in a way that could disadvantage existing employers. Potentially created concerns around talent acquisition and IP ownership. Were not communicated particularly clearly.

Eamonn broadly agreed that feedback should be provided to the organisers. However, welcomed growing involvement in relevant communities and professional development opportunities. 

---

## Project Management Actions

| Category | Task | Owner |
|-----------|--------|--------|
| Community Support | Respond to outstanding CodeMeta query that Emily escalated | Eamonn Bell |
| Repository Metadata | Decide whether CCP-AHC should support automatically generated CodeMeta records from existing metadata sources | Eamonn Bell / Technical Team |
| Blog Post | Add GitHub PR comments covering funding acknowledgements and Arts & Humanities relevance | Eamonn Bell |
| Blog Post | Revise EOSC blog post in response to review comments | Samantha Finnigan |
| Governance | Draft CCP-AHC generative AI policy proposal for discussion at Town Hall 2026 | Eamonn Bell |
| Governance | Gather ARC views regarding AI use, disclosure and alignment with local practice | Emily Wilkinson / ARC Team |
| Galaxy | Continue development of Galaxy training materials and tutorials | Eamonn Bell and collaborators |
| Workforce Planning | Capture staffing recommendations for future capability development discussions | Eamonn Bell |
| Stakeholder Engagement | Provide feedback regarding concerns raised about the Oxford opportunity | Eamonn Bell |
| Strategic Exploration | Investigate web archive and Common Crawl use cases for Galaxy and CCP-AHC activities | Eamonn Bell |

---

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
