# 🏗️ Day 3: Case Study Architecture Design
## Theme: Real-World Healthcare Architectures | Whiteboard Practice
### Preparation Time: 5–6 hours

> **How to use this file:** Read each case study, understand the business problem, the architecture decisions, and the technology choices. Then close the file and try to draw the architecture from memory on paper or a whiteboard. This is what a solution architect does in real interviews.

---

## 📋 Case Study 1: Healthcare Payer Digital Transformation
### Subtitle: Migrating a Legacy Claims Processing Monolith to Cloud-Native Microservices

---

### 🎯 Business Problem
A large commercial health insurer with 5 million members is running a 15-year-old monolithic claims processing system. Key pain points:
- Claims take 4–6 days to adjudicate (industry benchmark: 24–48 hours)
- System cannot scale during January enrollment surges — crashes quarterly
- No real-time provider eligibility API — providers call by phone
- Data locked in Oracle database — analytics teams can't get insights
- Manual PA process taking 3–5 days, causing provider abrasion
- Zero AI/ML capability — all adjudication is rules-based and manual for exceptions
- HIPAA audit findings every year due to weak access control and audit logging

**Business Ask:** Modernize to cloud-native, reduce claims adjudication to < 48 hours, enable real-time APIs, and establish a modern data + analytics platform.

---

### 🗺️ Target State Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                     TARGET STATE: CLOUD-NATIVE PAYER PLATFORM                           │
│                              Platform: Microsoft Azure                                   │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│  CHANNEL LAYER                                                                          │
│  ┌────────────────┐  ┌─────────────────┐  ┌─────────────────┐  ┌───────────────────┐  │
│  │ Provider Portal│  │ Member Portal   │  │ Broker/Agent    │  │ Internal Admin    │  │
│  │ (React SPA)    │  │ (React Native)  │  │ Portal          │  │ Workbench         │  │
│  └────────┬───────┘  └────────┬────────┘  └────────┬────────┘  └─────────┬─────────┘  │
├───────────▼──────────────────▼─────────────────────▼────────────────────▼─────────────┤
│  API GATEWAY LAYER: Azure API Management (APIM)                                         │
│  → Authentication (Azure AD + B2C) | Rate Limiting | Audit Logging | SSL Termination    │
│  → FHIR API (SMART on FHIR) | EDI API | Legacy Adapter API                             │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│  APPLICATION LAYER: Azure Kubernetes Service (AKS) — Microservices                     │
│  ┌────────────────┐  ┌───────────────┐  ┌───────────────────┐  ┌──────────────────┐   │
│  │ Claims Ingestion│  │ Eligibility   │  │ Prior Auth        │  │ Adjudication     │   │
│  │ Service         │  │ Service       │  │ Service           │  │ Engine Service   │   │
│  │ (EDI 837 parser)│  │ (Real-time)   │  │ (Rules + AI)      │  │ (Rules + ML)     │   │
│  └────────┬───────┘  └───────┬───────┘  └─────────┬─────────┘  └────────┬─────────┘   │
│  ┌────────────────┐  ┌───────────────┐  ┌───────────────────┐  ┌──────────────────┐   │
│  │ Provider       │  │ Member        │  │ Payment Service   │  │ Notification     │   │
│  │ Directory Svc  │  │ Enrollment Svc│  │ (835 ERA Gen)     │  │ Service          │   │
│  └────────┬───────┘  └───────┬───────┘  └─────────┬─────────┘  └────────┬─────────┘   │
├───────────┴──────────────────┴─────────────────────┴────────────────────┴─────────────┤
│  INTEGRATION / EVENTS LAYER                                                             │
│  ┌──────────────────────────────┐  ┌─────────────────────────────────────────────────┐ │
│  │ Azure Service Bus (Commands) │  │ Azure Event Hub (Event Streaming)               │ │
│  │ → Claim submission queue     │  │ → ClaimReceived, EligibilityChecked,            │ │
│  │ → PA request queue           │  │   AuthorizationResult, AdjudicationComplete,    │ │
│  │ → Dead letter queues         │  │   PaymentProcessed events                       │ │
│  └──────────────────────────────┘  └─────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│  DATA LAYER                                                                             │
│  ┌────────────────────┐  ┌───────────────────┐  ┌────────────────────────────────────┐ │
│  │ Operational DBs    │  │ FHIR Data Store   │  │ Data Lakehouse (Analytics)         │ │
│  │ Azure SQL (Claims) │  │ Azure Health Data │  │ ADLS Gen2 → Synapse Analytics      │ │
│  │ Cosmos DB (Catalog)│  │ Services (FHIR R4) │  │ → Power BI Dashboards              │ │
│  └────────────────────┘  └───────────────────┘  └────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│  AI LAYER                                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐   │
│  │ Azure OpenAI + Azure AI Services                                                │   │
│  │ → PA Document Extraction (Form Recognizer)                                      │   │
│  │ → Clinical Text NLP (Text Analytics for Health)                                 │   │
│  │ → Fraud Detection Model (ML Studio / Synapse ML)                                │   │
│  └─────────────────────────────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│  SECURITY + GOVERNANCE LAYER                                                            │
│  Azure Key Vault | Azure AD | Microsoft Defender for Cloud | Azure Policy              │
│  Immutable Audit Logs (Event Hub → Log Analytics, 7-year retention)                    │
│  HIPAA BAA with Microsoft | PHI Encryption at Rest (AES-256) | TLS 1.3 in Transit      │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

### 📊 Architecture Decisions & Rationale

| Decision | Choice | Rationale |
|---|---|---|
| **Cloud Platform** | Microsoft Azure | Client uses M365, Azure AD, existing Azure HIPAA BAA |
| **Compute** | AKS (Kubernetes) | Container-based microservices, auto-scaling, GitOps deployment |
| **API Gateway** | Azure APIM | Centralized auth, rate limiting, FHIR API exposure, audit logging |
| **Event Streaming** | Azure Event Hub | High-throughput, Kafka-compatible, HIPAA-compliant |
| **FHIR Store** | Azure Health Data Services | CMS-compliant FHIR R4, managed service, native PHI encryption |
| **Analytics** | Azure Synapse + ADLS Gen2 | Unified SQL+Spark analytics, near-real-time claim dashboards |
| **AI** | Azure OpenAI + AI Services | PA document extraction, clinical NLP, integrated with APIM |
| **Secrets** | Azure Key Vault | Centralized secrets management (you've done this at PacificLife!) |

---

### 📅 Phased Delivery Roadmap

```
Phase 1 (Months 1-6): Foundation + Quick Wins
  → Cloud landing zone, CI/CD pipelines, security baseline
  → Eligibility API (real-time) — highest provider pain point
  → Claims ingestion pipeline (EDI 837 parsing to event stream)
  → Basic claims status inquiry API
  
Phase 2 (Months 7-12): Core Modernization
  → Adjudication engine microservices (replace monolith adjudication)
  → Prior Authorization service (rules engine)
  → Provider portal with real-time eligibility and claim status
  → FHIR R4 API layer for interoperability
  
Phase 3 (Months 13-18): Data + AI Enablement
  → Data lakehouse (migrate analytics from Oracle to Synapse)
  → HEDIS measure calculation in BigQuery/Synapse
  → AI-powered PA assistance (clinical document extraction)
  → Fraud detection ML model
  → Real-time claims analytics dashboards
```

---

### 💰 ROM Estimation Framework (How to Present This)

> "For a program of this scale — cloud-native modernization of a payer's core claims platform — I would estimate 18–24 months for a full transformation, with a phased delivery approach. Phase 1 foundation and quick wins would need roughly 8–12 architects, engineers, and QA across cloud, integration, data, and security tracks. ROM for the full program would be in the range of $5–8M depending on the degree of legacy decommissioning required, the number of external payer integrations, and the complexity of the adjudication rules. I'd validate this ROM through a 4–6 week Discovery phase with detailed scope documentation, assumptions log, and risk register before committing."

---

---

## 📋 Case Study 2: AI-Enabled Prior Authorization Workflow Automation
### Subtitle: Reducing PA Turn-Around-Time from 5 Days to < 4 Hours Using GenAI + Human-in-the-Loop

---

### 🎯 Business Problem
A large regional health plan processes 50,000 prior authorization requests per month. Key pain points:
- Average PA turn-around-time (TAT) is 4–5 business days — CMS mandates 72 hours
- Clinical reviewers spend 60% of time reading and summarizing clinical documents
- 35% of PA requests are auto-denied but providers appeal and win 60% of appeals — wrong denial rates
- No system integration with provider EHR systems — providers fax documents
- Zero visibility for providers into PA status — causing 200+ daily status calls to call center

**Business Ask:** Reduce PA TAT to < 4 hours for standard cases, reduce manual review time by 60%, improve auto-determination accuracy, and give providers real-time PA status visibility.

---

### 🗺️ Target State Architecture

```
┌────────────────────────────────────────────────────────────────────────────────────┐
│              AI-ENABLED PRIOR AUTHORIZATION PLATFORM                               │
├────────────────────────────────────────────────────────────────────────────────────┤
│  SUBMISSION CHANNELS                                                               │
│  ┌──────────────┐  ┌──────────────────┐  ┌──────────────────────────────────────┐ │
│  │ Provider EHR │  │ PA Web Portal    │  │ Fax → Digital Conversion             │ │
│  │ (FHIR API)   │  │ (FHIR 278 PA Req)│  │ (OCR → Structured Document)         │ │
│  └──────┬───────┘  └────────┬─────────┘  └─────────────────┬────────────────────┘ │
├─────────▼──────────────────▼───────────────────────────────▼────────────────────-─┤
│  DOCUMENT INTELLIGENCE LAYER (AI Step 1)                                           │
│  ┌────────────────────────────────────────────────────────────────────────────┐   │
│  │ Azure AI Document Intelligence / Form Recognizer                           │   │
│  │ + Azure Text Analytics for Health                                          │   │
│  │ → Extract: Diagnosis codes, Procedure codes, Clinical notes, Dates         │   │
│  │ → Identify: Member ID, Provider NPI, Requested service, Urgency flag       │   │
│  │ → Structure: Unstructured clinical text → JSON structured object           │   │
│  └─────────────────────────────────────┬──────────────────────────────────────┘   │
├───────────────────────────────────────▼──────────────────────────────────────────┤
│  CLINICAL GUIDELINE MATCHING LAYER (AI Step 2 — RAG)                              │
│  ┌────────────────────────────────────────────────────────────────────────────┐   │
│  │ RAG-Based Clinical Guideline Retrieval                                     │   │
│  │ → Vector Store: Clinical criteria (InterQual/Milliman) embedded as vectors │   │
│  │ → Retriever: Azure AI Search with semantic ranking                         │   │
│  │ → LLM (GPT-4): "Given these clinical notes and this guideline, does the   │   │
│  │   patient meet criteria for [procedure]? Provide reasoning."               │   │
│  │ → Output: Recommendation (Approve/Deny/More Info) + Confidence Score       │   │
│  │   + Clinical Reasoning Summary + Guideline References                      │   │
│  └─────────────────────────────────────┬──────────────────────────────────────┘   │
├───────────────────────────────────────▼──────────────────────────────────────────┤
│  DECISIONING LAYER (AI Step 3 — Rules + AI Combined)                              │
│  ┌────────────────────────────────────────────────────────────────────────────┐   │
│  │ Decision Engine:                                                           │   │
│  │                                                                            │   │
│  │ IF (AI_Confidence > 95% AND Recommendation = Approve):                    │   │
│  │   → Auto-Approve → Generate Auth Number → Notify Provider (< 15 min)     │   │
│  │                                                                            │   │
│  │ IF (AI_Confidence > 95% AND Recommendation = Deny):                       │   │
│  │   → Soft Deny Queue → Nurse Review (lighter touch, < 2 hours)             │   │
│  │                                                                            │   │
│  │ IF (AI_Confidence 70–95%):                                                 │   │
│  │   → Clinical Review Queue → MD/RN Workbench (< 4 hours)                  │   │
│  │                                                                            │   │
│  │ IF (AI_Confidence < 70% OR Missing Info):                                 │   │
│  │   → Additional Information Request → Provider notified                    │   │
│  └─────────────────────────────────────┬──────────────────────────────────────┘   │
├───────────────────────────────────────▼──────────────────────────────────────────┤
│  HUMAN REVIEW WORKBENCH (Human-in-the-Loop)                                       │
│  ┌────────────────────────────────────────────────────────────────────────────┐   │
│  │ Clinical Reviewer Dashboard (React + Azure APIM)                          │   │
│  │ → AI Summary of clinical evidence (pre-generated by LLM)                  │   │
│  │ → Relevant guideline sections highlighted                                  │   │
│  │ → Side-by-side: Patient evidence vs. Approval criteria                    │   │
│  │ → One-click: Approve / Deny / Request More Info                           │   │
│  │ → Override reason capture (mandatory for denials)                         │   │
│  │ → Every decision logged with AI recommendation + Human override            │   │
│  └─────────────────────────────────────┬──────────────────────────────────────┘   │
├───────────────────────────────────────▼──────────────────────────────────────────┤
│  AUDIT TRAIL + OBSERVABILITY                                                       │
│  ┌────────────────────────────────────────────────────────────────────────────┐   │
│  │ Immutable Audit Event Store (Azure Event Hub → Log Analytics)              │   │
│  │ Every event logged:                                                        │   │
│  │   - Document received timestamp                                            │   │
│  │   - AI extraction output + confidence                                      │   │
│  │   - AI recommendation + reasoning                                         │   │
│  │   - Human decision + override rationale (if any)                          │   │
│  │   - Final determination + timestamp                                        │   │
│  │   - Provider notification timestamp                                        │   │
│  │ → Used for HIPAA audit, appeal defense, AI model quality monitoring       │   │
│  └────────────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────────────────┘
```

---

### 📊 Key Architecture Decisions

| Decision | Choice | Rationale |
|---|---|---|
| **AI Approach** | RAG (not fine-tuning) | Clinical guidelines change frequently — RAG lets us update the knowledge base without retraining. Fine-tuning for static domain vocabulary only |
| **LLM Selection** | GPT-4 (Azure OpenAI) | Best reasoning for complex clinical document analysis; Azure OpenAI has HIPAA BAA |
| **Auto-Approval Threshold** | 95% confidence | Erring on the side of caution — in healthcare, a wrong denial is worse than a wrong approval |
| **Human Oversight** | Mandatory for all denials | URAC and state mandates require human physician review for all PA denials |
| **Audit Trail** | Immutable, complete | Every AI decision recorded — essential for appeal defense and regulatory compliance |
| **Explainability** | GPT-4 generates reasoning summary | Reviewers and regulators can see WHY the AI recommended what it did |

---

### 🏆 Business Outcomes
- PA TAT reduced from 5 days to < 4 hours for 80% of cases
- Clinical reviewer time per PA reduced from 45 minutes to 12 minutes (AI pre-summarization)
- Auto-approval rate increased from 20% to 65% while improving accuracy
- Provider status call volume reduced 75% via real-time PA tracking API
- Annual cost savings: ~$8M from reduced clinical reviewer FTEs and call center volume

---

---

## 📋 Case Study 3: Pharmaceutical Supply Chain Traceability Platform
### Subtitle: Drug Supply Chain Security Act (DSCSA) Compliance + Real-Time Track-and-Trace

---

### 🎯 Business Problem
A large pharmaceutical distributor serves 25,000 pharmacies and 10,000 providers across the US. Pain points:
- No end-to-end track-and-trace visibility for drug serialization (DSCSA mandate)
- Drug diversion (theft/counterfeit) causing $5M+ in annual losses
- Manual recall management — takes 72 hours to identify affected units in distribution
- No real-time temperature monitoring for cold chain drugs (biologics)
- Partner onboarding (new pharma manufacturer connections) takes 6 months
- Fragmented EDI integrations with manufacturers — no standardized data format

**Business Ask:** DSCSA-compliant track-and-trace platform, real-time cold chain monitoring, 4-hour recall execution capability, and a self-service partner onboarding hub.

---

### 🗺️ Target State Architecture

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│              PHARMACEUTICAL SUPPLY CHAIN TRACEABILITY PLATFORM                       │
│                        Platform: GCP (preferred for BigQuery analytics)              │
├──────────────────────────────────────────────────────────────────────────────────────┤
│  DATA INGESTION SOURCES                                                              │
│  ┌──────────────┐  ┌──────────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │ Manufacturer │  │ IoT Sensors      │  │ WMS (Warehouse│  │ Pharmacy Partner    │ │
│  │ EDI (EPCIS   │  │ (Temperature,    │  │ Management   │  │ APIs (FHIR          │ │
│  │ 2.0 Events)  │  │  GPS, Humidity)  │  │  System)     │  │  MedicationDispense)│ │
│  └──────┬───────┘  └────────┬─────────┘  └──────┬───────┘  └──────────┬───────────┘ │
├─────────▼──────────────────▼────────────────────▼───────────────────-─▼─────────────┤
│  REAL-TIME INGESTION LAYER                                                           │
│  ┌────────────────────────────────────────────────────────────────────────────────┐  │
│  │ GCP Pub/Sub (Event Streaming) + GCP Dataflow (Stream Processing)               │  │
│  │ → Serial Number Events: Ship, Receive, Dispense, Return                        │  │
│  │ → IoT Telemetry: Temperature excursion detection in real-time                  │  │
│  │ → EDI translation: EPCIS 2.0 → Canonical Supply Chain Event Object            │  │
│  └─────────────────────────────────────┬──────────────────────────────────────────┘  │
├─────────────────────────────────────────▼────────────────────────────────────────────┤
│  CORE PLATFORM LAYER: GKE (Microservices)                                            │
│  ┌─────────────────────────────────────────────────────────────────────────────────┐ │
│  │ Serialization Service: Manages SGTIN (Serialized GTIN) for each drug unit      │ │
│  │ Track & Trace Service: Chain of Custody — who had what, when, where             │ │
│  │ Cold Chain Service: Temperature history, excursion alerts, disposition rules    │ │
│  │ Recall Management Service: Identify affected serial #s, notify partners         │ │
│  │ Partner Onboarding Hub: Self-service API registration, EDI setup, testing       │ │
│  │ DSCSA Compliance Service: VRS (Verification Router Service) integration         │ │
│  └─────────────────────────────────────┬──────────────────────────────────────────-─┘ │
├─────────────────────────────────────────▼────────────────────────────────────────────┤
│  DATA LAYER                                                                          │
│  ┌──────────────────────┐  ┌────────────────────────────────────────────────────┐   │
│  │ Cloud Bigtable        │  │ BigQuery (Analytics Data Warehouse)                │   │
│  │ → Serial# chain of   │  │ → Supply chain analytics, DSCSA reporting          │   │
│  │   custody events     │  │ → Recall impact analysis                           │   │
│  │ → IoT time-series    │  │ → Partner performance dashboards                   │   │
│  │   (temperature, GPS) │  │ → Demand forecasting (ML features)                 │   │
│  └──────────────────────┘  └────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────────────────────────┤
│  AI / ML LAYER (Vertex AI)                                                           │
│  → Demand Forecasting Model: Predict drug shortages 30 days ahead                   │
│  → Anomaly Detection: Unusual serial number patterns (diversion, counterfeiting)    │
│  → Cold Chain ML: Predict temperature excursion risk based on shipping route + season│
│  → NLP: Automated extraction of NDC, lot numbers, expiry from shipping documents    │
├──────────────────────────────────────────────────────────────────────────────────────┤
│  API / PARTNER LAYER: Apigee (Enterprise API Gateway)                               │
│  → Manufacturer Integration APIs (EPCIS 2.0 over HTTPS)                            │
│  → Pharmacy Partner APIs (serialization verification, inventory sync)               │
│  → FDA VRS API (Verification Router Service for DSCSA compliance)                   │
│  → Partner Self-Service Developer Portal (Apigee developer portal)                  │
├──────────────────────────────────────────────────────────────────────────────────────┤
│  RECALL MANAGEMENT WORKFLOW                                                          │
│  Recall Alert Received → Query BigQuery (which serial#s affected?)                  │
│  → Publish RecallAlert event to Pub/Sub                                             │
│  → Notify all partners holding affected units via automated API calls + email       │
│  → Track partner acknowledgment and quarantine status in real-time dashboard        │
│  → DSCSA report generated automatically for FDA submission                          │
│  Target: Complete recall notification to all partners within 4 hours                │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

---

### 📊 Key Architecture Decisions

| Decision | Choice | Rationale |
|---|---|---|
| **Cloud Platform** | GCP | BigQuery for large-scale supply chain analytics; GCP Healthcare API for FHIR; Apigee as industry-leading API gateway |
| **Event Streaming** | GCP Pub/Sub | High-throughput IoT + EDI event ingestion, serverless scaling |
| **Serial# Storage** | Cloud Bigtable | Billions of serial number events need time-series, high-throughput NoSQL |
| **Analytics** | BigQuery | Petabyte-scale recall impact analysis — "How many units in the field?" query in seconds |
| **API Management** | Apigee | Large number of heterogeneous manufacturer/pharmacy partners, developer portal for self-service onboarding |
| **Cold Chain** | IoT + Stream Processing | Real-time temperature monitoring with < 5-minute alert latency |

---

### 🏆 Business Outcomes
- DSCSA compliance achieved — full serialization tracking across 25,000 pharmacies
- Recall execution time reduced from 72 hours to 4 hours
- Drug diversion detected 90% faster via ML anomaly detection on serial# patterns
- Partner onboarding reduced from 6 months to 3 weeks via self-service portal
- Cold chain excursion rate reduced 40% via predictive routing recommendations
- $5M annual loss from diversion reduced by 80% in Year 1

---

## 🎯 Architecture Presentation Framework

> **Use this structure every time you present an architecture in an interview:**

```
1. BUSINESS CONTEXT (30 seconds)
   "The client is a [type of healthcare org] facing [key pain points]..."

2. ARCHITECTURE GOALS (30 seconds)
   "The target state architecture needs to achieve [3-4 key goals aligned to NFRs]..."

3. ARCHITECTURE OVERVIEW — TOP DOWN (2–3 minutes)
   "Starting at the channel layer... API layer... Application layer... Integration layer... 
   Data layer... AI layer... Security and observability layer..."

4. KEY ARCHITECTURE DECISIONS (1–2 minutes)
   "The three most important architectural decisions were [A], [B], and [C], and here's why..."

5. PHASED DELIVERY (1 minute)
   "I'd recommend a 3-phase approach: Phase 1 foundation and quick wins, Phase 2 core 
   modernization, Phase 3 AI and advanced analytics enablement..."

6. RISKS AND MITIGATIONS (1 minute)
   "The top architectural risks are [data migration complexity, legacy integration, 
   clinical adoption of AI] and here is how I'd mitigate them..."
```
