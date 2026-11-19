# Architecture Basics for SAP (the 101 layer)

> Plain-English explanations of the architecture patterns, distributed-systems ideas, networking, security, cost, migration and operations concepts the SAP-C03 notes rely on. Cloud Practitioner basics are left out. The first mention of each concept in the domain files links back here. Abbreviations are in [00-abbreviations-glossary.md](00-abbreviations-glossary.md).

## How SAP questions think

SAP questions are long scenarios with several valid-looking answers. Pick the one that meets **every** stated requirement (Recovery Time Objective [RTO]/RPO, compliance, scale, latency) with the **least operational overhead** and **lowest cost**, using **managed, multi-account, automated** patterns. Eliminate answers that break a single constraint (e.g., a non-encrypted path, a single point of failure, a manual step, an unsupported feature).

| Phrase | Usually means |
|---|---|
| "least operational overhead" | Managed/serverless, native integrations, no custom code |
| "most cost-effective" | Cheapest option meeting all requirements (watch data transfer, Network Address Translation [NAT], licensing) |
| "minimal changes to the application" | Rehost/replatform; avoid refactors |
| "across many accounts / organization" | Organizations, Control Tower, StackSets, RAM, delegated admins, Service Control Policy (SCP)/Resource Control Policy (RCP) |
| "multi-Region active-active" | Global tables/Global Database, Route 53/Global Accelerator, data replication |
| "near-zero RPO/RTO" | Synchronous/near-real-time replication, warm/hot standby, automated failover |

---

## Distributed systems and application patterns

### Event-driven architecture
Producers emit **events**; consumers react asynchronously via buses (EventBridge), topics (SNS), queues (SQS) or streams (Kinesis/Managed Streaming for Apache Kafka [MSK]). Loosely coupled and independently scalable.

### Delivery guarantees
- **At-most-once**: may lose messages, never duplicates.
- **At-least-once**: never loses, may duplicate (SQS standard, SNS, EventBridge, Kinesis, Lambda async) → consumers must be **idempotent**.
- **Exactly-once processing**: deduplication within a window (SQS First-In, First-Out [FIFO], SNS FIFO, Step Functions Standard).

### Ordering
**Total ordering** is expensive; most systems give **per-key ordering**: SQS FIFO per **message group**, Kinesis per **partition key/shard**, Kafka per partition, DynamoDB Streams per item.

### Idempotency
An operation repeated gives the same result. Implement with idempotency keys stored in DynamoDB (conditional writes), natural keys, or Powertools idempotency.

### Stateless vs stateful
Stateless services keep no session data locally (externalize to DynamoDB, ElastiCache, Simple Storage Service [S3]), so instances/containers/functions can scale and be replaced freely.

### Orchestration vs choreography
**Orchestration**: a central workflow (Step Functions) calls steps and handles retries/compensation. **Choreography**: services react to each other's events (EventBridge) with no central controller.

### Durable execution
Long-running workflows that **checkpoint progress** and survive failures/restarts, resuming where they left off (Step Functions Standard; Lambda durable functions; waits for callbacks without paying for idle compute).

### Saga and compensation
A distributed transaction split into local steps, each with a **compensating action** to undo it if a later step fails (implemented with Step Functions).

### Microservices and service mesh
Small, independently deployable services owning their data. A **service mesh** handles service-to-service discovery, traffic routing, retries, mutual TLS (mTLS) and observability outside app code (Virtual Private Cloud [VPC] Lattice, Elastic Container Service [ECS] Service Connect, Istio).

### Multi-tenancy and tenant isolation
One system serving many customers (tenants). **Silo** (dedicated resources per tenant: strongest isolation, highest cost), **pool** (shared resources with tenant ID partitioning: cheapest, needs strong logical isolation), **bridge** (mix). Isolation tools: per-tenant accounts/VPCs/tables, row-level security, Identity and Access Management (IAM) policies with tenant tags (ABAC), tenant-specific Key Management Service (KMS) keys, Cognito tenant claims. **Noisy neighbor** = one tenant hurting others' performance.

### Strangler fig pattern
Incrementally replace a legacy system by routing specific features to new services (via Application Programming Interface [API] Gateway/Application Load Balancer [ALB] routing) until the old system can be retired.

### Anti-corruption layer
A translation layer between a new system and a legacy one so legacy models don't leak into new code.

### Caching patterns
Lazy loading (cache-aside), write-through, write-behind, TTLs; Content Delivery Network (CDN) edge caching; caching reduces latency, load and cost but adds staleness.

### Resilience patterns
**Retries with exponential backoff and jitter**, **timeouts**, **circuit breakers** (stop calling a failing dependency), **bulkheads** (isolate resource pools so one failure doesn't sink all), **rate limiting/throttling**, **load shedding**, **static stability** (keep working without needing control-plane actions during failures), **cell-based architecture** (independent copies serving subsets of customers), **graceful degradation**.

---

## Networking concepts

### CIDR planning and IPAM
Plan non-overlapping Internet Protocol (IP) ranges for all Virtual Private Clouds (VPCs) and on-prem networks so they can be connected. **IP Address Manager (IPAM)** allocates and tracks ranges centrally.

### Hub-and-spoke
A central hub (Transit Gateway/Cloud WAN) connects many spokes (VPCs, Virtual Private Network [VPN], Direct Connect), with route tables controlling who talks to whom. Avoids a full mesh of peering connections.

### Transitive routing
A → B → C traffic through B. **VPC peering is not transitive**; Transit Gateway is.

### North-south vs east-west traffic
In/out of your network vs between internal workloads; both may need inspection.

### BGP, ASN and routing preference
Border Gateway Protocol exchanges routes for Direct Connect/VPN. Influence paths with **longest prefix match**, **AS-path prepending**, **local preference** (Border Gateway Protocol [BGP] communities) and Multi-Exit Discriminator (MED).

### Split-horizon DNS
The same domain name resolves to different answers inside vs outside a network (Route 53 private + public hosted zones).

### Dual stack and IPv6
Running Internet Protocol version 4 (IPv4) and Internet Protocol version 6 (IPv6) together. IPv6 addresses are globally unique and plentiful; outbound-only internet via **egress-only internet gateway**; **Network Address Translation IPv6-to-IPv4 (NAT64)/DNS IPv6-to-IPv4 synthesis (DNS64)** lets IPv6-only resources reach IPv4 services.

### Anycast
One IP announced from many locations; users reach the nearest (Global Accelerator, CloudFront).

---

## Data concepts

### OLTP vs OLAP
Transactions (Relational Database Service [RDS], Aurora, DynamoDB) vs analytics (Redshift, Athena).

### Data lake and lakehouse
A **data lake** stores raw/curated data in S3 with a catalog; a **lakehouse** adds table formats (**Apache Iceberg**) for Atomicity, Consistency, Isolation, Durability (ACID) updates, schema evolution and time travel, queried by multiple engines.

### Consistency models
**Strong** consistency (read returns latest write) vs **eventual** (replicas converge later). Multi-Region replication is usually asynchronous (eventual), with conflict resolution (last writer wins) unless using strongly consistent multi-Region options.

### Replication lag
Delay before replicas receive changes; drives Recovery Point Objective (RPO) for asynchronous Disaster Recovery (DR).

### Sharding/partitioning
Splitting data across nodes by a key to scale horizontally.

---

## Security concepts

### Least privilege, ABAC and RBAC
Minimal permissions; attribute (tag)-based vs role-based access control.

### Data perimeter
A set of preventive guardrails so only **trusted identities** access **trusted resources** from **expected networks**: Service Control Policies [SCPs] (identities), RCPs (resources), VPC endpoint policies (networks), with conditions like `aws:PrincipalOrgID`, `aws:ResourceOrgID`, `aws:SourceVpce`.

### Encryption and key management
At rest (KMS keys, CloudHSM), in transit (Transport Layer Security [TLS] 1.2/1.3, mTLS), envelope encryption, key rotation, separation of key administrators and users.

### Post-quantum cryptography (PQC)
Future quantum computers could break today's public-key algorithms (RSA, ECC). **Post-Quantum Cryptography (PQC)** algorithms resist that: **ML-KEM** (Module-Lattice-Based Key-Encapsulation Mechanism, Federal Information Processing Standards [FIPS] 203) for key exchange (e.g., hybrid post-quantum TLS) and **ML-DSA** (Module-Lattice Digital Signature Algorithm, FIPS 204) for signatures. Threat: "harvest now, decrypt later" (attackers record traffic today to decrypt later) → adopt hybrid Post-Quantum (PQ) TLS for long-lived secrets.

### Threat modeling
Systematically identify what can go wrong (e.g., **Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege [STRIDE]**: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege), rate risks, and design mitigations.

### Data sovereignty and residency
**Residency**: data stored/processed in specific locations (Regions). **Sovereignty**: data subject to the laws of a jurisdiction, often requiring controls on operator access and key control.

### Responsible AI
Safety (content filters), fairness, transparency, privacy, human oversight and auditability for Artificial Intelligence (AI) systems.

---

## Cost concepts

### Pricing levers
On-Demand, **Savings Plans** (Compute, Elastic Compute Cloud [EC2] Instance, SageMaker, Database), **Reserved Instances/reserved capacity**, **Spot**, serverless pay-per-use, Graviton, right-sizing, storage tiering, data transfer reduction, licensing (BYOL).

### Unit economics, showback and chargeback
Cost per business unit (per customer, per transaction). **Showback** reports costs to teams; **chargeback** bills them internally.

### Data transfer costs
Inbound free; same-AZ private free; cross-AZ and cross-Region charged; NAT gateway and Transit Gateway processing fees; CloudFront egress usually cheaper than direct.

---

## Migration and continuity concepts

### Migration strategies (7 Rs)
**Retire**, **Retain**, **Rehost** (lift and shift), **Relocate** (e.g., VMware to VMware Cloud on Amazon Web Services [AWS]), **Replatform** (lift, tinker and shift: e.g., to RDS/containers), **Repurchase** (move to Software as a Service [SaaS]), **Refactor/Re-architect** (cloud-native).

### Migration phases
**Assess** (business case, readiness) → **Mobilize** (discovery, portfolio analysis, dependency mapping, landing zone, wave planning, pilot) → **Migrate and modernize** (waves, cutovers).

### Wave planning
Grouping applications and their dependencies into migration batches ("waves") moved together.

### RPO and RTO
Maximum acceptable data loss (time) and downtime. Drive DR strategy choice.

### DR strategies
**Backup and restore** → **pilot light** → **warm standby** → **multi-site active/active**, increasing cost and decreasing RPO/RTO.

### Chaos engineering
Deliberately injecting failures under controlled conditions to verify resilience: define **steady state**, form a **hypothesis**, run the experiment with **stop conditions**, learn and fix (AWS Fault Injection Service [FIS]).

### Ransomware resilience
Immutable backups (WORM), isolated recovery accounts, Multi-Factor Authentication (MFA)/least privilege on deletion, detection and tested restores.

---

## Operations concepts

### Infrastructure as Code and policy as code
Infrastructure defined in templates/code (CloudFormation, Cloud Development Kit [CDK], Terraform); **policy as code** validates/enforces rules automatically (CloudFormation Hooks, Guard, CDK Aspects, Config rules, SCPs).

### Declarative vs imperative
Declare desired state (CloudFormation) vs write steps/programs (CDK code synthesizes declarative templates; scripts are imperative).

### CI/CD and DevSecOps
Automated build/test/deploy pipelines with security (scanning, signing, least-privilege deploy roles) built in; promote the same artifact through environments/accounts.

### Deployment strategies
All-at-once, rolling, blue/green, canary, linear, with automated rollback on alarms.

### Observability
Metrics, logs and **distributed traces** with standardized instrumentation (**OpenTelemetry**), dashboards and alerts.

### SLI, SLO and SLA
**SLI** (service level indicator): a measured metric like availability or p99 latency. **Service Level Objective [SLO]** (objective): the target (99.9% of requests < 300 ms). **Service Level Agreement [SLA]** (agreement): a contractual promise with penalties. **Error budget** = allowed unreliability (1 − SLO).

### Synthetic monitoring and RUM
Scripted checks of endpoints/user journeys on a schedule vs measuring real users' browser experience.

### Runbooks and automated remediation
Codified operational procedures (Systems Manager [SSM] Automation) triggered by alarms/events, with safety limits (rate control, approvals).

### Service quotas and capacity planning
Per-account limits and capacity forecasts; raise quotas proactively (especially in DR Regions).

---

## AI architecture concepts

### Foundation models and inference
Pre-trained large models (Bedrock) invoked via API; **on-demand** (pay per token), **provisioned throughput**, **batch** inference; **cross-Region inference profiles** route requests across Regions for capacity.

### RAG
Retrieval-Augmented Generation: retrieve relevant chunks from a vector store and add them to prompts for grounded answers. Ingestion (parse, chunk, embed, index) and retrieval (vector/hybrid search, reranking, filters).

### AI agents
Model-driven systems that plan and call tools (APIs) with memory and identity; need least-privilege tool access, session isolation, guardrails and human approval for risky actions.

### Guardrails
Filters on model inputs/outputs: harmful content, denied topics, Personally Identifiable Information (PII) masking, prompt injection detection, grounding checks.

### Model monitoring
Track latency, errors, token usage, quality/drift, agent task success and tool failures.
