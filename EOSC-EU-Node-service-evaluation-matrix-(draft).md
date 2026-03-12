# Instructions
  
Use these questions to guide the evaluation of your comparable institutional provision and fill in the matrices below.  
This is a first draft, assisted by Microsoft 365 Copilot (March 2026, Durham University).

Contact: Eamonn Bell <eamonn.bell@durham.ac.uk> 

# Question Bank

## Cost
1. What is the pricing model (subscription, allocation, usage-based)?  
2. How predictable are costs as usage scales?  
3. Are there additional or hidden charges (egress, backup, runtime limits)?

## Access 
1. What authentication mechanism is used?
2. What user groups (if any) have access?
3. How do external collaborators access the service?  

## Resource
1. What are the capacity limits (storage, compute tiers, file sizes)?  
2. How does performance scale?  
3. Are resources elastic or fixed?

## Configurability
1. How configurable is the environment?  
2. Are network/security settings customisable?  
3. Can users self‑manage settings?

## Data Management
1. How is data stored, versioned, and backed up?  
2. What metadata/audit capabilities exist?  
3. How does the service support research data lifecycle needs?

## Compliance
1. What standards apply (GDPR, ISO, audits)?  
2. Where is data computed and stored (region/residency)?  
3. What retention/classification controls exist?

## Usability
1. How steep is the learning curve?  
2. What support and training channels exist?  
3. Are common workflows straightforward and/or supported by examples?

## Governance
1. Who owns, manages, and is accountable for the service?  
2. How are changes requested or escalated?  
3. What support/maintenance model (SLA, uptime, response times) applies?

---

# 1. File Sync & Share

| Aspect | EOSC EU Node | [Your Service 1] | [Your Service 2] |
|---|---|---|---|
| Cost | EOSC uses a credit-based access model for all services, automatically assigned on login. |  |  |
| Access | Login uses federated institutional authentication (eduGAIN/SSO) |  |  |
| Resource |  |  |  |
| Configurability | The service is based on ownCloud. Users can configure shares, permissions and spaces as described in its user guide. |  |  |
| Data Management |  |  |  |
| Compliance | EOSC EU Node operates within a GDPR‑compliant EU environment, run by EC DG CONNECT and partners. |  |  |
| Usability | Documentation describes the web interface (navigation sidebar, search, sharing controls), indicating a standard browser‑based UX. |  |  |
| Governance | Operated by the European Commission (DG CONNECT) with support via the EOSC Helpdesk. |  |  |

**CCP-AHC Use Cases:**  
- Collaborative corpus development  
- Versioned manuscript/image sharing  
- IIIF asset staging for publications or exhibits  

---

# 2. Interactive Notebooks

| Aspect | EOSC EU Node | [Your Service 1] | [Your Service 2] |
|---|---|---|---|
| Cost | EOSC uses a credit-based access model for all services, automatically assigned on login. |  |  |
| Access | Login uses federated institutional authentication (eduGAIN/SSO) |  |  |
| Resource |  |  |  |
| Configurability | The service uses Jupyter technnologies. |  |  |
| Data Management |  |  |  |
| Compliance | GDPR‑compliant environment. |  |  |
| Usability | Browser‑based JupyterLab/Jupyter Notebooks UI, with user guides provided. |  |  |
| Governance | Operated by the European Commission (DG CONNECT) with support via the EOSC Helpdesk. |  |  |

**CCP-AHC Use Cases:**  
- Text mining and computational linguistics  
- Training workshops and labs for students  
- Exploratory modelling and prototyping  

---

# 3. Large File Transfer (Ad-hoc)

| Aspect | EOSC EU Node | [Your Service 1] | [Your Service 2] |
|---|---|---|---|
| Cost | EOSC uses a credit-based access model for all services, automatically assigned on login. |  |  |
| Access | Login uses federated institutional authentication (eduGAIN/SSO) |  |  |
| Resource |  |  |  |
| Configurability |  |  |  |
| Data Management |  |  |  |
| Compliance | GDPR‑aligned EOSC environment. |  |  |
| Usability | User guide available (FileSender). |  |  |
| Governance | Operated by the European Commission (DG CONNECT) with support via the EOSC Helpdesk. |  |  |

**CCP-AHC Use Cases:**  
- Sharing large TIFF/RAW image batches  
- Exchanging audiovisual corpora with partners  
- Moving data to/from digitisation labs  

---

# 4. Virtual Machines

| Aspect | EOSC EU Node | [Your Service 1] | [Your Service 2] |
|---|---|---|---|
| Cost | EOSC uses a credit-based access model for all services, automatically assigned on login. |  |  |
| Access | Login uses federated institutional authentication (eduGAIN/SSO) |  |  |
| Resource |  |  |  |
| Configurability | Uses OpenStack, supporting standard image and network configuration.  |  |  |
| Data Management |  |  |  |
| Compliance | GDPR‑compliant compute environment. |  |  |
| Usability | Standard VM dashboards referenced in documentation (OpenStack guides). |  |  |
| Governance | Provided through EC DG CONNECT with technical operations. Escalation via Helpdesk.  |  |  |

**CCP-AHC Use Cases:**  
- Custom OCR pipelines (Tesseract, ABBYY)  
- IIIF image service hosting  
- Omeka/S or bespoke DH application servers  

---

# 5. Cloud Container Platform

| Aspect | EOSC EU Node | [Your Service 1] | [Your Service 2] |
|---|---|---|---|
| Cost | EOSC uses a credit-based access model for all services, automatically assigned on login. |  |  |
| Access | Login uses federated institutional authentication (eduGAIN/SSO) |  |  |
| Resource |  |  |  |
| Configurability | Uses OKD/Kubernetes. (CHECK) |  |  |
| Data Management |  |  |  |
| Compliance | GDPR‑aligned compute/storage environment. |  |  |
| Usability | Kubernetes documentation and user guide provided. |  |  |
| Governance | Managed within EOSC Infrastructure Services; escalation via helpdesk. |  |  |

**CCP-AHC Use Cases:**  
- Microservices for large-scale text processing  
- High-demand IIIF tiling pipelines  
- API-driven research data services  

---

# 6. Bulk Data Transfer (Mass Ingest)

| Aspect | EOSC EU Node | [Your Service 1] | [Your Service 2] |
|---|---|---|---|
| Cost | EOSC uses a credit-based access model for all services, automatically assigned on login. |  |  |
| Access | Login uses federated institutional authentication (eduGAIN/SSO) |  |  |
| Resource |  |  |  |
| Configurability | Tools include FTS3 and GridFTP (check) |  |  |
| Data Management |  |  |  |
| Compliance | EOSC environment is GDPR‑compliant. |  |  |
| Usability | User guides available for Bulk Data Transfer tools. |  |  |
| Governance | Managed by EOSC; support via Helpdesk.  |  |  |

**CCP-AHC Use Cases:**  
- Digitisation backlogs (TB–PB scale)  
- Audiovisual archive transfer  
- Migrating legacy collections into research storage  

