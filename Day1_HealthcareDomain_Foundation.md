# 📚 Day 1: Healthcare Domain Foundation
## Theme: Understand the Ecosystem | Bridge Insurance → Healthcare
### Preparation Time: 4–5 hours

---

## 🏥 Part 1: The Healthcare Ecosystem — Actors & Relationships

### Who Does What

```
┌─────────────────────────────────────────────────────────────────────┐
│                    HEALTHCARE VALUE CHAIN                           │
│                                                                     │
│  LIFE SCIENCES          MANUFACTURER         DISTRIBUTOR            │
│  (Drug R&D, Devices) ──► (Pharma/Medical) ──► (McKesson, AmerisourceBergen) │
│                                                  │                  │
│                                                  ▼                  │
│  PROVIDER ◄────────────────────────────── PHARMACY / PBM           │
│  (Hospital, Physician,                   (CVS, Express Scripts)     │
│  Clinic, Lab, Imaging)                           │                  │
│       │                                          │                  │
│       │ (Claims, Auth Requests)                  │ (Rx Claims)      │
│       ▼                                          ▼                  │
│  PAYER ◄─────────────────────────────────────────                  │
│  (Health Plan, Insurance                                            │
│  Company: BCBS, Aetna, UHC)                                        │
│       │                                                             │
│       ▼                                                             │
│  MEMBER / PATIENT                                                   │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Actor Definitions

| Actor | Who They Are | What They Do | Your Insurance Analogy |
|---|---|---|---|
| **Provider** | Hospital, Physician Practice, Lab, Imaging Center, Pharmacy | Deliver care services, submit claims | = Agent/Broker submitting policy transactions |
| **Payer** | Health Insurance Company (BCBS, Aetna, UHC, Cigna) | Administer plans, process claims, authorize care | = Insurance Carrier (MetLife, PacificLife) |
| **PBM** (Pharmacy Benefit Manager) | Express Scripts, CVS Caremark, OptumRx | Manage drug benefit for payers, negotiate drug pricing | = Claims TPA (Third-Party Administrator) |
| **Pharmacy** | Retail pharmacy, mail-order, specialty pharmacy | Dispense drugs, submit Rx claims | = Distribution channel |
| **Distributor** | McKesson, AmerisourceBergen, Cardinal Health | Wholesale drug distribution | = Reinsurance / wholesale |
| **Manufacturer** | Pfizer, J&J, Medtronic (devices) | Produce drugs, devices, supplies | = Product manufacturer |
| **Life Sciences** | Biotech, research firms | R&D, clinical trials | = Product innovation |
| **Member/Patient** | The insured individual | Receives care, has insurance coverage | = Policyholder |
| **CMS** | Centers for Medicare & Medicaid Services | Federal regulator for Medicare/Medicaid | = State Insurance Department |

---

## 🔄 Part 2: Core Healthcare Business Processes

### Process 1: Claims Processing (Provider to Payer)

```
Step 1: Member receives care from Provider
Step 2: Provider submits claim (EDI 837 transaction or FHIR ClaimResource)
          ↓
Step 3: Payer ingests claim → Intake & Validation
          - Is the member eligible?
          - Is the provider in-network?
          - Is the service covered?
          ↓
Step 4: Adjudication Engine
          - Apply benefit rules (deductible, co-pay, co-insurance)
          - Apply medical policy rules (is this service medically necessary?)
          - Apply coordination of benefits if dual coverage
          - Detect fraud/abuse patterns
          ↓
Step 5: Payment Decision
          - Approved → Calculate payment, generate ERA (835 transaction)
          - Denied → Generate denial with reason code (CARC/RARC codes)
          - Suspended → Route to manual review queue
          ↓
Step 6: Remittance → Provider receives ERA (835), Member receives EOB
```

**🔗 Your Insurance Bridge:** 
> "This is identical to Life Insurance claims — submission → eligibility check → benefit rule adjudication → payment → EOB. The technology, the data model, and the exception routing patterns are the same. The vocabulary shifts from 'Life Policy' to 'Health Plan' and from 'Death Benefit' to 'Medical Benefit'."

---

### Process 2: Prior Authorization (PA)

```
Step 1: Provider identifies a service requiring PA (surgery, specialty drug, MRI)
Step 2: Provider submits PA request (clinical notes, diagnosis, procedure codes)
          ↓
Step 3: Payer receives PA request
          - Retrieve clinical guidelines (McKesson InterQual, Milliman)
          - Match requested service against PA criteria
          ↓
Step 4: Auto-Determination (Rules Engine)
          - If criteria clearly met → Auto-approve
          - If criteria clearly not met → Auto-deny
          - If ambiguous → Route to clinical reviewer (nurse, MD)
          ↓
Step 5: Clinical Review (Human-in-the-Loop)
          - Nurse/MD reviews clinical documentation
          - May request additional info from provider
          - Issues determination: approve/deny/partial approve
          ↓
Step 6: Notification to Provider and Member
          - Approval: Authorization number issued, valid window
          - Denial: Denial letter with reason and appeal rights
```

**🔗 Your Insurance Bridge:**
> "This maps to underwriting in life insurance — is the risk acceptable? Is coverage appropriate? Apply business rules → escalate complex cases to human underwriter. I architected exactly this workflow at PacificLife with InRule BRMS and workflow routing."

---

### Process 3: Eligibility and Benefits Verification

```
Provider's front desk or electronic system queries Payer:
  → "Is this patient (Member ID: XYZ) eligible for Plan ABC as of today?"
  → "What is their deductible remaining? Co-pay for office visit?"

Payer responds (EDI 271/270 transaction or FHIR Coverage resource):
  → Eligibility status, plan details, cost-sharing information
  → In-network vs out-of-network details
```

---

### Process 4: Revenue Cycle Management (RCM)

```
Patient Registration → Insurance Verification → Charge Capture → 
Claim Submission → Payer Adjudication → Payment Posting → 
Denial Management → Patient Billing → Collections → Reporting
```

> **This is the full end-to-end financial process for a healthcare provider.** When a hospital says they need "RCM modernization," they mean automating and optimizing this entire chain.

---

## 📋 Part 3: Healthcare Data Standards — What You Must Know

### Standard 1: HL7 FHIR (Fast Healthcare Interoperability Resources)
- The **current gold standard** for healthcare data exchange
- RESTful API-based — resources are JSON or XML objects
- Key resources you must know:
  - `Patient` — member/patient demographics
  - `Practitioner` — provider information
  - `Organization` — hospital, clinic, insurance company
  - `Coverage` — insurance coverage / eligibility
  - `Claim` — claim submission
  - `ClaimResponse` — adjudication result
  - `ExplanationOfBenefit` (EOB) — full claim detail
  - `Medication`, `MedicationRequest` — drug prescriptions
  - `Condition`, `Procedure`, `Observation` — clinical data
  - `DocumentReference` — clinical documents
  - `CarePlan` — care management plan

**Key FHIR Statement for Interviews:**
> "FHIR R4 is the CMS and ONC mandated standard for payer-to-payer data exchange and provider access APIs. Any modern healthcare data architecture must support FHIR as the interoperability layer, whether that's a FHIR server like Azure Health Data Services, AWS HealthLake, or Google Cloud Healthcare API."

---

### Standard 2: HL7 v2 (Legacy — Still Dominant in Provider Systems)
- EDI-like message format: `MSH|ADT|PID|PV1|DG1|OBR|OBX`
- Still used by most hospitals for real-time messaging
- Message types: ADT (Admission/Discharge/Transfer), ORU (Lab Results), ORM (Orders), SIU (Scheduling)
- **You will encounter this in modernization projects** — migrating HL7 v2 interfaces to FHIR

---

### Standard 3: EDI X12 (Claims Transactions)
- `EDI 837P` — Professional claim (physician billing)
- `EDI 837I` — Institutional claim (hospital billing)
- `EDI 835` — Electronic Remittance Advice (payment explanation)
- `EDI 270/271` — Eligibility inquiry/response
- `EDI 278` — Prior Authorization request/response

> **Your bridge statement:** "In my work at MetLife and PacificLife, I worked extensively with structured transaction formats for claims and financial reporting. The EDI X12 transactions in healthcare are structurally analogous — 837 is the claim submission format, 835 is the remittance advice equivalent of our payment advice transactions."

---

### Standard 4: Clinical Code Sets
| Code Set | What It Codes | Example |
|---|---|---|
| **ICD-10-CM** | Diagnoses | J18.9 = Pneumonia |
| **ICD-10-PCS** | Inpatient procedures | 0BH17EZ = Endotracheal intubation |
| **CPT** | Outpatient physician procedures | 99213 = Office visit |
| **HCPCS Level II** | Supplies, equipment, drugs | J0696 = Ceftriaxone injection |
| **NDC** | National Drug Code — identifies drugs | Used in pharmacy claims |
| **NPI** | National Provider Identifier | Unique ID for every provider |
| **ICD-10** Tip | Payers use these codes to auto-adjudicate claims | Rules engine: "If ICD-10 = X and CPT = Y, then deny/approve" |

---

### Standard 5: HIPAA (Health Insurance Portability and Accountability Act)
| Rule | What It Covers |
|---|---|
| **Privacy Rule** | PHI (Protected Health Information) use and disclosure |
| **Security Rule** | Technical, physical, administrative safeguards for ePHI |
| **Breach Notification Rule** | Required notification when PHI is breached |
| **Transaction Rule** | Mandates standard EDI transactions (the 837, 835, etc.) |

**PHI Examples:**
> Name, date of birth, SSN, address, phone number, email, Member ID, diagnosis, treatment dates, any data that can identify a patient and relates to health condition.

**Architecture Impact of HIPAA:**
> - All PHI must be encrypted at rest AND in transit (AES-256, TLS 1.3)
> - Access control: Role-based access, audit logging of all PHI access
> - Data masking in non-production environments
> - De-identification before analytics (Safe Harbor or Expert Determination)
> - Business Associate Agreements (BAA) with cloud providers (Azure, AWS, GCP all have HIPAA BAAs)

---

## 🌉 Part 4: Insurance → Healthcare Concept Bridge (Your Cheat Sheet)

| Life Insurance Concept | Healthcare Equivalent | Notes |
|---|---|---|
| Policyholder | Member / Enrollee | Person covered by the plan |
| Policy | Health Plan / Benefit Plan | The coverage agreement |
| Premium | Premium | Same word! |
| Death Benefit / Cash Value | Medical Benefit | What the plan pays for |
| Life Insurance Claim | Medical Claim (837) | Same workflow: submit → adjudicate → pay |
| Claim Adjudication | Claim Adjudication | Identical pattern |
| Underwriting (risk evaluation) | Prior Authorization | Is this service appropriate/covered? |
| Agent / Broker | Provider (in a distribution sense) | Brings customers to the insurer |
| Policy Administration System | Membership/Enrollment System | Manages who is covered |
| Reinsurance | Stop-loss Insurance | Transfer of excess risk |
| EOB (Explanation of Benefits) | EOB (Explanation of Benefits) | Same name! Explanation of payment |
| GAAP Compliance | HIPAA Compliance | Regulatory compliance framework |
| State Insurance Regulation | CMS / State Medicaid Regulation | Government oversight |
| Illustration System | Benefits Calculator | What will you get covered? |
| Agent Compensation | Provider Fee Schedule | How much does the provider get paid? |
| Valuation System | IBNR (Incurred But Not Reported) | Financial liability estimation |

---

## 📖 Part 5: Healthcare Market Segments to Know

| Segment | Description | Key Players | Relevance to JD |
|---|---|---|---|
| **Commercial Health Insurance** | Employer-sponsored or individual plans | BCBS, Aetna, Cigna, UHC | Core payer modernization |
| **Medicare** | Federal program for 65+ | CMS, Medicare Advantage plans | Payer transformation |
| **Medicaid** | Federal/State program for low-income | State agencies, MCOs | Payer modernization |
| **Medicare Advantage (MA)** | Private Medicare plans | UHC, Humana, Aetna | Fast-growing, complex data exchange |
| **Pharmacy Benefits** | Drug coverage management | Express Scripts, OptumRx, CVS Caremark | PBM architecture |
| **Provider Systems** | Hospital, physician practice IT | Epic, Cerner (Oracle Health), Meditech | EHR integration |
| **Health Systems** | Multi-hospital integrated networks | HCA, Ascension, CommonSpirit | Enterprise transformation |
| **Life Sciences** | Pharma and biotech | Pfizer, J&J, Roche | Drug data, R&D, supply chain |
| **Medical Supply Chain** | Devices, equipment, supplies | Medtronic, Baxter, McKesson | Supply chain traceability |

---

## ❓ Day 1 Interview Questions — Practice These Out Loud

### Q1: "Walk me through the healthcare claims lifecycle."
**Answer framework:**
> Start with the member receiving care → Provider submits EDI 837 → Payer intake and validation (eligibility, authorization) → Adjudication engine (benefit rules, medical policy, COB) → Payment determination → ERA (835) to provider, EOB to member → Denial management and appeals if needed.

### Q2: "How does prior authorization work, and what are the architecture challenges?"
**Answer framework:**
> PA is a pre-approval process for certain services (surgeries, specialty drugs, advanced imaging). Architecture challenges: (1) High volume of requests requiring both auto-determination and human clinical review, (2) Clinical document ingestion and understanding (unstructured text), (3) Real-time integration with EHR systems, (4) Strict SLA requirements (3-day turnaround mandate), (5) Audit trail for every decision. AI opportunity: automate the rules-matching and surface relevant clinical guidelines to reduce reviewer time.

### Q3: "What is FHIR and why is it important for healthcare data architecture?"
**Answer framework:**
> FHIR (Fast Healthcare Interoperability Resources) is the HL7 standard for healthcare data exchange using RESTful APIs. It's important because: (1) CMS and ONC mandate FHIR APIs for payer-to-payer data exchange (required by 2021 interoperability rules), (2) It replaces legacy HL7 v2 point-to-point interfaces with a standardized, modern API model, (3) It enables patient access to their own data through standardized Patient Access APIs, (4) It's the data exchange layer for FHIR-based analytics and AI pipelines in healthcare.

### Q4: "What is PHI and how does it influence architecture decisions?"
**Answer framework:**
> PHI (Protected Health Information) is any data that can identify a patient and relates to their health condition, treatment, or payment. Architecture implications: (1) Encryption at rest and in transit everywhere PHI flows, (2) Role-based access control with audit logging for every PHI access, (3) Data masking in non-production environments, (4) De-identification required before analytics or AI training, (5) Cloud provider HIPAA BAA required, (6) Breach detection and notification capabilities mandatory.

### Q5: "How does your Life Insurance experience prepare you for Healthcare?"
**Answer framework:**
> Use your bridge table. Claims = claims. Adjudication rules engine = same concept. Compliance architecture = different regulator, same mindset. PHI protection = analogous to PII in insurance. Policy lifecycle = health plan lifecycle. The biggest differences are the clinical domain knowledge (diagnosis codes, clinical guidelines, care pathways) and the FHIR/HL7 interoperability standards — both of which I'm actively deepening.

### Q6: "What is the Revenue Cycle Management challenge for hospitals?"
**Answer framework:**
> RCM is the financial process from patient registration through final payment collection. Key challenges: (1) High claim denial rates (average 10–15% of claims initially denied), (2) Complex payer rules varying by contract, (3) Manual charge capture creating billing errors, (4) Slow payment posting, (5) Patient billing complexity. Architecture opportunity: AI-driven denial prediction, automated prior authorization, real-time eligibility verification, automated charge capture from clinical documentation.

### Q7: "What are the key healthcare-specific NFRs?"
**Answer framework:**
> HIPAA compliance (encryption, access control, audit trail), High availability (clinical systems often 99.99% SLA — lives depend on them), Low latency for real-time eligibility verification (< 2 seconds), Scalability for enrollment spikes (January 1st open enrollment surges), Data accuracy and reconciliation (financial and clinical accuracy), Audit trail immutability, Interoperability (FHIR API compliance).
