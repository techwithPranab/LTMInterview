# 🏗️ Day 2: Architecture Patterns + Cloud Design
## Theme: Patterns, NFRs, Cloud Depth, Integration, TOGAF
### Preparation Time: 4–5 hours

---

## 🧩 Part 1: Microservices Architecture

### Core Decomposition Principles
```
Decompose by Business Capability:
  ├── Claims Service        (claim intake, validation, routing)
  ├── Eligibility Service   (member eligibility, plan benefits)
  ├── Authorization Service (prior auth request, determination)
  ├── Provider Service      (provider directory, credentialing)
  ├── Member Service        (member enrollment, demographics)
  ├── Payment Service       (payment calculation, remittance)
  ├── Notification Service  (member/provider notifications)
  └── Analytics Service     (reporting, dashboards)
```

### Key Microservices Patterns You Must Know

| Pattern | What It Solves | Healthcare Example |
|---|---|---|
| **API Gateway** | Single entry point, routing, auth, rate limiting | All payer APIs go through a central gateway — authentication, rate limiting, audit logging |
| **Service Mesh (Istio)** | Service-to-service communication, mTLS, tracing | Secure internal communication between Claims, Auth, and Payment services |
| **Saga Pattern** | Distributed transactions across services | Claim submission → eligibility check → authorization → payment — each step can fail and needs compensating action |
| **CQRS** (Command Query Responsibility Segregation) | Separate write/read models for performance | Claims write model (transactional) separated from claims read model (reporting dashboards) |
| **Event Sourcing** | Store state as sequence of events | Every claim state change stored as an event — perfect audit trail for HIPAA compliance |
| **Strangler Fig** | Gradually replace monolith | Replace legacy claims system module by module — new microservices "strangle" the old system |
| **BFF** (Backend for Frontend) | Different API shapes for different consumers | One BFF for provider portal, another for member mobile app, another for admin workbench |
| **Circuit Breaker** | Prevent cascade failures | If eligibility service is down, claims service opens circuit and queues requests — doesn't cascade |
| **Bulkhead** | Isolate failures | Claims processing pool and authorization pool are isolated — one spike doesn't affect the other |

### How to Explain Microservices to the Interviewer:
> "When designing a claims processing platform for a payer, I would not build one monolithic claims service. I would decompose along clear business capability boundaries — Ingestion Service, Eligibility Service, Authorization Service, Adjudication Service, Payment Service — each with its own data store, its own deployment pipeline, and its own team ownership. The services communicate through well-defined APIs and events, and the overall transaction integrity is maintained through the Saga pattern with compensating transactions. This gives us independent deployability, team autonomy, and fault isolation."

---

## ⚡ Part 2: Event-Driven Architecture (EDA)

### Why EDA Matters in Healthcare
```
Traditional (Synchronous Request-Response):
  Provider Portal → Claims Service → Wait → Eligibility Service → Wait → 
  Authorization Service → Wait → Response (slow, tightly coupled)

Event-Driven (Asynchronous):
  Provider submits claim → ClaimReceived Event published to Kafka/Event Hub
     ├── Eligibility Service consumes → publishes EligibilityChecked Event
     ├── Authorization Service consumes → publishes AuthorizationChecked Event  
     ├── Fraud Service consumes → publishes FraudScore Event
     └── Adjudication Service aggregates all events → adjudicates claim
  
  Result: Faster, decoupled, each service scales independently
```

### EDA Components You Must Know

| Component | Azure | AWS | GCP | Use Case |
|---|---|---|---|---|
| **Message Broker** | Azure Service Bus | AWS SQS | GCP Pub/Sub | Point-to-point reliable messaging |
| **Event Streaming** | Azure Event Hub | AWS Kinesis / MSK (Kafka) | GCP Pub/Sub / Dataflow | High-volume real-time streams |
| **Event Bus** | Azure Event Grid | AWS EventBridge | GCP Eventarc | Event routing across services |
| **Schema Registry** | Azure Schema Registry | AWS Glue Schema Registry | GCP Apigee | Govern event schema contracts |

### Key EDA Interview Points:
> "In healthcare, event-driven architecture is not just a performance optimization — it's an architectural necessity. Claims arrive in high volumes, particularly during enrollment periods. Each claim triggers multiple parallel processes — eligibility, authorization, fraud detection, benefit calculation. EDA allows each of these to run independently and at scale. Event sourcing gives us an immutable audit trail of every state change — which is essential for HIPAA compliance and fraud investigation."

---

## 🔌 Part 3: Integration Architecture & Patterns

### Enterprise Integration Patterns (EIP) You Must Know

```
1. Message Broker        → Route messages through a central broker (Kafka, Service Bus)
2. Content-Based Router  → Route claim to different adjudication engine based on plan type
3. Aggregator            → Combine eligibility + auth + fraud results before adjudication
4. Splitter              → Split an institutional claim with multiple line items into individual services
5. Dead Letter Queue     → Failed messages go here for investigation — critical for claims integrity
6. Claim Check Pattern   → Store large clinical documents in blob storage; pass reference in event
7. Competing Consumers   → Multiple claim processors consuming from same queue for parallel processing
8. Idempotent Consumer   → Process each claim exactly once, even if message received twice
```

### Batch vs. Real-Time Integration

| Dimension | Batch Integration | Real-Time Integration |
|---|---|---|
| **Pattern** | Scheduled ETL/ELT jobs | Event streaming, REST APIs |
| **Use Cases** | Claims reconciliation, monthly reporting, enrollment feeds | Eligibility check, real-time auth, fraud scoring |
| **Technology** | Azure Data Factory, AWS Glue, GCP Dataflow | Kafka, Service Bus, API Gateway |
| **Latency** | Hours to days | Milliseconds to seconds |
| **Healthcare Example** | Monthly provider directory updates, HEDIS data extraction | Real-time eligibility at point of care |

### Change Data Capture (CDC)
```
Legacy System DB → CDC Tool (Debezium, AWS DMS, Azure Data Factory CDC)
                   → Kafka / Event Hub
                   → Data Lake / Target System

Healthcare Use: Capture every change in the legacy claims system 
in real-time without modifying the source application → 
feed downstream analytics, FHIR API layer, ML pipelines
```

---

## ☁️ Part 4: Cloud Architecture Deep Dive

### Azure (Your Strong Zone — Lead With Confidence)

```
Azure Healthcare Architecture Stack:
┌──────────────────────────────────────────────────────────────────┐
│  CONSUMER LAYER: Provider Portal, Member App, Admin Workbench    │
├──────────────────────────────────────────────────────────────────┤
│  API LAYER: Azure API Management (APIM)                         │
│  → Authentication (Azure AD / B2C), Rate Limiting, Audit Log    │
├──────────────────────────────────────────────────────────────────┤
│  APPLICATION LAYER: Azure Kubernetes Service (AKS)              │
│  → Claims Microservices, Auth Service, Eligibility Service      │
│  → Service Mesh: Istio / Azure Service Fabric                   │
├──────────────────────────────────────────────────────────────────┤
│  INTEGRATION LAYER: Azure Service Bus + Event Hub               │
│  → Async messaging, Event streaming, Dead Letter Queue          │
├──────────────────────────────────────────────────────────────────┤
│  DATA LAYER:                                                     │
│  → Operational DB: Azure SQL / Cosmos DB                        │
│  → Data Lake: Azure Data Lake Storage Gen2 (ADLS)               │
│  → Analytics: Azure Synapse Analytics                           │
│  → Healthcare FHIR: Azure Health Data Services                  │
├──────────────────────────────────────────────────────────────────┤
│  AI LAYER: Azure OpenAI Service, Azure AI Services              │
│  → Document Intelligence, Form Recognizer, Text Analytics       │
├──────────────────────────────────────────────────────────────────┤
│  SECURITY: Azure Key Vault, Azure AD, Microsoft Defender        │
│  → HIPAA-compliant, BAA available                               │
├──────────────────────────────────────────────────────────────────┤
│  OBSERVABILITY: Azure Monitor, Log Analytics, App Insights      │
└──────────────────────────────────────────────────────────────────┘
```

**Azure Key Services to Know:**
- `Azure Health Data Services` — FHIR server, DICOM service, MedTech service
- `Azure API Management (APIM)` — API gateway, developer portal, policy enforcement
- `Azure Event Hub` — High-throughput event streaming (millions of events/sec)
- `Azure Service Bus` — Reliable enterprise messaging with ordering, dead-letter
- `Azure Data Factory` — Data ingestion, ETL/ELT pipelines, CDC
- `Azure Synapse Analytics` — Unified analytics platform (SQL + Spark + Power BI)
- `Azure OpenAI Service` — GPT-4, embeddings, completions for enterprise AI
- `Azure Key Vault` — Secrets management (you've implemented this!)
- `Azure AD B2C` — External identity for patient/provider portals

---

### AWS (Production Experience — Speak Confidently)

```
AWS Healthcare Architecture Stack:
├── API Layer:      Amazon API Gateway, AWS AppSync (GraphQL)
├── Compute:        Amazon EKS (Kubernetes), Lambda (serverless)
├── Integration:    Amazon SQS, SNS, MSK (Kafka), EventBridge
├── Data Ops:       AWS Glue (ETL), Amazon Kinesis (streaming)
├── Storage:        Amazon S3 (data lake), Amazon RDS, DynamoDB
├── Analytics:      Amazon Redshift, Amazon QuickSight
├── Healthcare:     Amazon HealthLake (FHIR-native data lake)
├── AI/ML:          Amazon Bedrock (LLMs), Amazon SageMaker
├── Security:       AWS KMS, IAM, AWS Secrets Manager, Macie (PII detection)
└── Observability:  CloudWatch, AWS X-Ray (distributed tracing)
```

---

### GCP (Bridge Your Knowledge Here — Key Points)

```
GCP Healthcare Architecture Stack:
├── API Layer:      Apigee (enterprise API gateway — industry leading)
├── Compute:        Google Kubernetes Engine (GKE), Cloud Run (serverless)
├── Integration:    Google Cloud Pub/Sub (event streaming), Dataflow
├── Data:           BigQuery (serverless data warehouse — very powerful)
├── Healthcare:     Google Cloud Healthcare API (FHIR, HL7v2, DICOM native)
├── AI/ML:          Vertex AI (end-to-end ML platform), Gemini models
├── Analytics:      Looker (BI / dashboards)
├── Security:       Cloud KMS, VPC Service Controls, Secret Manager
└── Observability:  Cloud Monitoring, Cloud Trace, Cloud Logging
```

**GCP Differentiators to Mention:**
> "GCP has particularly strong capabilities in healthcare — the Google Cloud Healthcare API natively supports FHIR R4, HL7v2, and DICOM, making it a compelling choice for healthcare data platforms. BigQuery's serverless, petabyte-scale analytics is often the best choice for healthcare analytics and HEDIS measure calculations. Vertex AI and Gemini models give strong AI capabilities, and Apigee is one of the most mature API gateway platforms in the market — many large healthcare payers use it as their enterprise API platform."

---

## 📐 Part 5: NFR Framework — Non-Functional Requirements Architecture

### The Complete NFR Checklist for Healthcare Architectures

```
┌─────────────────────────────────────────────────────────────────────┐
│                    NFR ARCHITECTURE FRAMEWORK                        │
├──────────────┬──────────────────────────────────────────────────────┤
│ Performance  │ - API response time: < 500ms (eligibility < 2 sec)   │
│              │ - Throughput: 10,000 claims/minute at peak           │
│              │ - P95/P99 latency targets                            │
│              │ - Load testing gates before production               │
├──────────────┼──────────────────────────────────────────────────────┤
│ Scalability  │ - Horizontal auto-scaling (HPA in Kubernetes)        │
│              │ - Database read replicas for query-heavy workloads   │
│              │ - Event streaming for traffic surge absorption       │
│              │ - Stateless services (scale independently)           │
├──────────────┼──────────────────────────────────────────────────────┤
│ Availability │ - 99.99% for clinical-facing systems                 │
│              │ - Multi-region active-passive or active-active        │
│              │ - RPO (Recovery Point Objective): 15 minutes         │
│              │ - RTO (Recovery Time Objective): 30 minutes          │
│              │ - Blue-Green or Canary deployments                   │
├──────────────┼──────────────────────────────────────────────────────┤
│ Resiliency   │ - Circuit breaker (Hystrix / Resilience4j)           │
│              │ - Retry with exponential backoff                     │
│              │ - Bulkhead pattern (isolate failure domains)         │
│              │ - Graceful degradation (serve cached data if needed) │
├──────────────┼──────────────────────────────────────────────────────┤
│ Security     │ - Zero-Trust Network Architecture                    │
│              │ - mTLS for service-to-service communication          │
│              │ - OAuth 2.0 / OIDC for authentication                │
│              │ - RBAC + ABAC for authorization                      │
│              │ - Encryption at rest (AES-256) and transit (TLS 1.3)│
│              │ - API rate limiting and DDoS protection              │
├──────────────┼──────────────────────────────────────────────────────┤
│ Privacy      │ - PHI classification and tagging                     │
│              │ - Data masking in non-production environments        │
│              │ - De-identification before analytics/AI training      │
│              │ - Consent management (who can access what)           │
│              │ - Right to erasure (CCPA compliance)                 │
├──────────────┼──────────────────────────────────────────────────────┤
│ Observability│ - Distributed tracing (OpenTelemetry)                │
│              │ - Structured logging with correlation IDs            │
│              │ - Metrics: RED (Rate, Errors, Duration)              │
│              │ - USE method (Utilization, Saturation, Errors)       │
│              │ - Real-time alerting with PagerDuty/OpsGenie         │
│              │ - Business metrics dashboards (claim throughput, etc)│
├──────────────┼──────────────────────────────────────────────────────┤
│ Compliance   │ - HIPAA Security Rule (encryption, access control)   │
│              │ - HIPAA Privacy Rule (PHI handling procedures)       │
│              │ - SOC 2 Type II (security, availability, integrity)  │
│              │ - 21 CFR Part 11 (electronic signatures if needed)   │
│              │ - CMS Interoperability Rules (FHIR API mandates)     │
├──────────────┼──────────────────────────────────────────────────────┤
│ Auditability │ - Immutable audit logs for all PHI access            │
│              │ - Event sourcing for business state changes          │
│              │ - Tamper-proof log storage (write-once)              │
│              │ - Audit trail search and reporting capability        │
└──────────────┴──────────────────────────────────────────────────────┘
```

---

## 🏛️ Part 6: TOGAF Quick Reference

### ADM (Architecture Development Method) Phases

```
Preliminary Phase  →  Define architecture framework, principles, governance

Phase A: Architecture Vision
  → Scope definition, stakeholder map, capability overview, business value statement

Phase B: Business Architecture
  → Business capability model, value streams, business processes, organization

Phase C: Information Systems Architecture
  → Application architecture + Data architecture
  → Application portfolio, integration map, data model, data flows

Phase D: Technology Architecture
  → Cloud infrastructure, network, security, operations

Phase E: Opportunities and Solutions
  → Architecture roadmap, phased delivery plan, work packages

Phase F: Migration Planning
  → Detailed migration plan, prioritization, dependency mapping

Phase G: Implementation Governance
  → Architecture compliance reviews, design authority, deviations

Phase H: Architecture Change Management
  → Monitor, change requests, update architecture
```

### TOGAF Architecture Viewpoints (Use These in Answers)

| Viewpoint | Audience | Content |
|---|---|---|
| **Context/Business View** | Business executives | Business capabilities, value streams, high-level scope |
| **Logical Architecture View** | Architects, analysts | Application components, integration flows, data flows |
| **Physical Architecture View** | Technical teams | Cloud services, infrastructure, network topology |
| **Data Architecture View** | Data architects, DBAs | Data models, flows, governance, lineage |
| **Security View** | Security architects | Threat model, controls, compliance mapping |
| **Operational View** | Operations teams | Deployment, monitoring, runbooks |

---

## ❓ Day 2 Interview Questions — Practice These Out Loud

### Q1: "How do you design for high availability in a healthcare claims processing system?"
**Answer:**
> "HA design starts with identifying the availability tier — for real-time eligibility and prior auth APIs, I'd target 99.99% (52 minutes downtime/year). My HA architecture would include: active-active multi-region deployment with Azure Traffic Manager or AWS Route 53 routing, stateless microservices (no sticky sessions), read replicas for database query scaling, asynchronous processing with queuing for non-real-time claims (batch ingest can tolerate some latency), circuit breakers at every service boundary, and chaos engineering practices — we periodically simulate failures to validate our HA posture. I'd also define explicit RPO and RTO targets — 15 minutes and 30 minutes respectively for batch systems, near-zero for real-time clinical APIs."

### Q2: "Explain event-driven architecture and where you'd use it in healthcare."
**Answer:**
> "Event-driven architecture decouples services through an event bus — when something happens in one service, it publishes an event, and other interested services consume it asynchronously. In healthcare, I'd use EDA for the claims processing pipeline — a claim ingested triggers a ClaimReceived event; eligibility service, fraud detection, and authorization service all consume this event and process in parallel; an aggregator service waits for all signals and then runs adjudication. This gives us parallel processing speed and fault isolation. I'd also use EDA for member enrollment events — when a member enrolls or changes plan, downstream systems (pharmacy, provider directory, member portal) all need to be updated. EDA lets this happen asynchronously and reliably through a Service Bus or Kafka topic."

### Q3: "How would you design API security for a provider-facing portal?"
**Answer:**
> "API security layers: First, identity — I'd use OAuth 2.0 with OIDC for authentication, with Azure AD B2B for provider organizations. Provider system-to-system APIs would use client credentials (machine-to-machine). Second, authorization — RBAC based on provider role (billing staff vs physician vs admin), with ABAC for patient-level access control (providers can only see their own patients). Third, the API gateway (Azure APIM or Apigee) enforces rate limiting, request validation, IP allowlisting, and generates an audit log of every API call — essential for HIPAA compliance. Fourth, transport — TLS 1.3 minimum, with certificate pinning for high-value integrations. Fifth, the payload — PHI fields in transit encrypted with field-level encryption for the most sensitive data."

### Q4: "What is CQRS and when would you use it?"
**Answer:**
> "CQRS separates the write model from the read model. In healthcare, a claims system might have a highly normalized transactional write model (optimized for insert/update accuracy) but a denormalized, pre-aggregated read model (optimized for reporting dashboards). Without CQRS, a heavy reporting query would lock the write database and slow down claim submissions. With CQRS, the write side is insulated — changes are propagated to the read model asynchronously via events. I'd use CQRS for any system where the reporting and transactional access patterns differ significantly — claims systems, member management, provider directories."

### Q5: "How do you approach architecture governance in a multi-team program?"
**Answer:**
> "Architecture governance in a large healthcare transformation has three layers. First, standards and principles — I'd establish a set of architecture principles (FHIR-first, cloud-native, API-first, security-by-design) and technology standards (approved services, approved patterns) published in a shared architecture wiki. Second, design authority — a regular Architecture Review Board where solution designs from individual teams are reviewed against standards, with clear escalation paths for deviations. Third, guardrails in the CI/CD pipeline — automated compliance checks (security scanning, API contract validation, dependency version checks) that prevent non-compliant code from reaching production. Governance isn't a gate — it's a feedback loop that helps teams build correctly from the start."
