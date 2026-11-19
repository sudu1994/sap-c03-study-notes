# SAP-C03 Cheat Sheet

> 🔰 New to a term? Concepts link to plain-English explanations in [the basics page](00-architecture-basics.md) on first mention, and every abbreviation is spelled out on first use and listed in the [glossary](00-abbreviations-glossary.md).

> Rapid review: "if the scenario says X → choose Y," traps and numbers. 75 questions (65 scored + 10 unscored), 180 minutes, pass 720/1000. Domains: Architecture Design 25%, Security/Compliance/Governance 25%, Cost 15%, Resilience/Migration/Continuity 15%, Operational Excellence/Automation 20%. SAP-C03 is in use from November 17, 2026.

## Keyword → answer decoder

### Architecture design

| If the scenario says… | Choose… |
|---|---|
| Ordered per entity, no duplicates, high volume | **Simple Queue Service (SQS) First-In, First-Out [FIFO] (message group per entity, high-throughput)** or **Kinesis partition key** + [idempotency](00-architecture-basics.md#idempotency) |
| Route events across 100 accounts centrally | **EventBridge cross-account buses** (org policy) |
| Event ingestion survives Region outage | **EventBridge global endpoints** |
| Long, auditable workflow with [compensation](00-architecture-basics.md#saga-and-compensation) | **Step Functions Standard (saga)** |
| Workflow logic in code with checkpoints and waits | **Lambda [durable functions](00-architecture-basics.md#durable-execution)** |
| Millions of short workflows cheaply | **Step Functions Express** |
| Process millions of Simple Storage Service (S3) objects | **Distributed Map** |
| [Microservices](00-architecture-basics.md#microservices-and-service-mesh) across VPCs/accounts with Identity and Access Management (IAM) auth | **Virtual Private Cloud (VPC) Lattice** |
| Elastic Container Service (ECS) service discovery + metrics | **ECS Service Connect** |
| Efficient Elastic Kubernetes Service (EKS) node scaling | **Karpenter**; queue-driven pods → **Kubernetes Event-Driven Autoscaling (KEDA)** |
| Many K8s services, few load balancers | **Application Load Balancer (ALB) IngressGroup** |
| Static IP addresses (IPs) + global failover | **Global Accelerator** |
| Cheap header/Uniform Resource Locator (URL) logic at edge | **CloudFront Functions**; network calls → **Lambda@Edge** |
| Push to browsers | **Application Programming Interface (API) Gateway WebSocket** (+ DynamoDB connections) |
| Regulated tenants isolated, others cheap | **Bridge model** ([silo](00-architecture-basics.md#multi-tenancy-and-tenant-isolation) + pool) |
| Tenant can only read own items | **[Attribute-Based Access Control [ABAC]](00-architecture-basics.md#least-privilege-abac-and-rbac) + `dynamodb:LeadingKeys`**, tenant claims |
| Per-tenant encryption | **Per-tenant Key Management Service (KMS) keys** |
| GenAI governance across teams | **Service Control Policy (SCP) model allow-list + guardrail condition + application [inference profiles](00-architecture-basics.md#foundation-models-and-inference)** (or central gateway) |
| Agent with Open Authorization (OAuth) tools on behalf of users | **AgentCore Runtime + Gateway + Identity** |
| Thousands of per-customer models | **SageMaker Multi-Model Endpoint (MME)** |
| Entitlement-aware [Retrieval-Augmented Generation [RAG]](00-architecture-basics.md#rag) | **KB metadata filters** / per-tenant KBs |
| Cheapest huge vector store | **S3 Vectors** |
| Max Direct Connect (DX) resiliency | **2 locations × 2 devices** |
| Cheap DX backup | **Site-to-Site Virtual Private Network (VPN) via Transit Gateway (TGW)** |
| Branch Network File System (NFS) with S3 backend | **S3 File Gateway** |
| Nightly NAS → S3 with verification | **DataSync** |
| SOAP legacy as Representational State Transfer (REST) | **API Gateway mapping templates (+ Lambda)** |
| Existing Java Message Service (JMS) apps | **Amazon MQ** |
| On-prem resolves Amazon Web Services (AWS) private zones | **Resolver inbound endpoint** |
| AWS resolves on-prem names (many Virtual Private Clouds [VPCs]) | **Outbound endpoint + RAM-shared rules / Profiles** |
| Data must stay on-prem with AWS Application Programming Interfaces (APIs) | **Outposts** |
| Containers on factory servers | **ECS Anywhere / EKS Hybrid Nodes** |
| Hundreds of VPCs + hybrid | **Transit Gateway / Cloud WAN** |
| Service to many VPCs, overlapping Classless Inter-Domain Routing ranges (CIDRs) | **PrivateLink** |
| No overlapping CIDRs across org | **[IP Address Manager [IPAM]](00-architecture-basics.md#cidr-planning-and-ipam)** |
| Central inspection [east-west](00-architecture-basics.md#north-south-vs-east-west-traffic) | **Network Firewall + TGW appliance mode** |
| Third-party firewalls | **Gateway Load Balancer (GWLB)** |
| IPv6-only to Internet Protocol version 4 (IPv4) services | **DNS IPv6-to-IPv4 synthesis (DNS64) + Network Address Translation IPv6-to-IPv4 (NAT64)** |
| Atomicity, Consistency, Isolation, Durability (ACID) updates in [data lake](00-architecture-basics.md#data-lake-and-lakehouse) | **Iceberg (S3 Tables)** |
| Column-level lake permissions | **Lake Formation** |
| Multi-Region relational writes, [strong consistency](00-architecture-basics.md#consistency-models) | **Aurora DSQL** |
| [Recovery Point Objective [RPO]](00-architecture-basics.md#rpo-and-rto) ~1 s relational Disaster Recovery (DR) | **Aurora Global Database** |
| Multi-Region key-value | **DynamoDB global tables** |
| High-Performance Computing (HPC) on S3 data | **FSx for Lustre** |
| Joint analysis without sharing raw data | **Clean Rooms** |

### Security, compliance, governance

| If the scenario says… | Choose… |
|---|---|
| Single Sign-On (SSO) + automatic user lifecycle | **Identity Center + Security Assertion Markup Language (SAML) + System for Cross-domain Identity Management (SCIM)** |
| Machine-to-machine OAuth scopes | **Cognito client credentials** |
| EKS pod permissions | **EKS Pod Identity** |
| Tenant-scoped temporary access | **Token vending machine (session policy/tags)** |
| No exfiltration to non-org buckets | **SCP + VPC endpoint policy `aws:ResourceOrgID`** |
| No external access to our resources | **Resource Control Policy (RCP) `aws:PrincipalOrgID`** |
| On-prem/other-cloud workloads | **IAM Roles Anywhere / OpenID Connect (OIDC) federation** |
| Mutual Transport Layer Security (TLS) internal | **Private Certificate Authority (CA)** |
| Dedicated Hardware Security Module (HSM) + KMS | **CloudHSM custom key store** |
| Keys outside AWS | **External Key Store (XKS)** |
| Quantum-safe transit | **Hybrid Post-Quantum (PQ) TLS ([ML-KEM](00-architecture-basics.md#post-quantum-cryptography-pqc))** |
| Quantum-safe signatures | **KMS Module-Lattice Digital Signature Algorithm (ML-DSA) keys** |
| Self-service compliant accounts | **Control Tower Account Factory** |
| Audit all prompts, Personally Identifiable Information (PII) masked | **Bedrock invocation logging + Logs data protection** |
| Share TGW | **RAM** |
| Center for Internet Security (CIS) compliance org-wide | **Security Hub Cloud Security Posture Management (CSPM)** |
| Org patching | **Patch Manager patch policies** |
| Keys never in AWS / [sovereignty](00-architecture-basics.md#data-sovereignty-and-residency) | **XKS**, Region deny, European Sovereign Cloud |
| Bedrock data stays in EU | **Geographic (EU) inference profile** |
| AWS's compliance reports | **Artifact**; our evidence → **Audit Manager** |
| Identify threats early | **Threat modeling ([Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege [STRIDE]](00-architecture-basics.md#threat-modeling), Threat Composer)** |
| Block topics/mask PII in GenAI | **Bedrock [Guardrails](00-architecture-basics.md#guardrails)** |
| Agent access with user permissions | **AgentCore Identity** |
| Manager approves Artificial Intelligence (AI) action | **Step Functions task token** |

### Cost

| If the scenario says… | Choose… |
|---|---|
| Compute moving across EC2/Fargate/Lambda | **Compute [Savings Plans](00-architecture-basics.md#pricing-levers)** |
| Steady databases changing engines | **Database Savings Plans** |
| Reserved Graphics Processing Unit (GPU) capacity for training | **Capacity Blocks for Machine Learning (ML) / Training Plans** |
| Interruptible containers | **Fargate Spot** |
| Offline Large Language Model (LLM) processing | **Bedrock batch inference** |
| Repeated long prompts | **Prompt [caching](00-architecture-basics.md#caching-patterns)**; similar questions → **semantic cache** |
| Reduce origin fetches | **CloudFront Origin Shield** |
| Network Address Translation (NAT) costs from S3 | **Gateway endpoint** |
| Heavy traffic between 2 VPCs via TGW | **Peering** |
| Cross-AZ Kafka charges | **Managed Streaming for Apache Kafka (MSK) follower fetching** |
| Bedrock throttling without buying capacity | **Cross-Region inference profiles** |
| Shared EKS cost per team | **Split cost allocation data** |
| Shared costs split | **Cost Categories split charges** |
| GenAI [chargeback](00-architecture-basics.md#unit-economics-showback-and-chargeback) | **Application inference profiles + tags** |
| Unexpected spend | **Cost Anomaly Detection** |
| Enforce tags at creation | **SCP `aws:RequestTag`** + tag policies |
| Unknown access patterns | **S3 Intelligent-Tiering** |
| gp2 oversized for Input/Output Operations Per Second (IOPS) | **gp3** |
| Aurora I/O heavy | **I/O-Optimized** |
| Dev DB few hours/day | **Aurora Serverless v2 auto-pause** |
| Logs rarely read | **Retention + S3 archive / IA class** |

### Resilience, migration, continuity

| If the scenario says… | Choose… |
|---|---|
| Dependency mapping for [waves](00-architecture-basics.md#wave-planning) | **Application Discovery Service agents + Migration Hub / AWS Transform** |
| Business case | **Migration Evaluator** |
| [Rehost](00-architecture-basics.md#migration-strategies-7-rs) hundreds of servers | **AWS Transform MGN** |
| VMware migration with AI help | **AWS Transform for VMware** |
| Oracle → Aurora PostgreSQL | **Schema Conversion + Database Migration Service (DMS) full load + Change Data Capture (CDC)** |
| Structured Query Language (SQL) Server apps on PostgreSQL | **Babelfish** |
| Hundreds of TB, slow link | **Snowball Edge / Data Transfer Terminal** |
| Incremental modernization | **[Strangler fig](00-architecture-basics.md#strangler-fig-pattern)** |
| Common Business-Oriented Language (COBOL) → Java | **AWS Transform for mainframe / Blu Age** |
| Server DR, RPO seconds, low cost | **Elastic Disaster Recovery** |
| Validate Recovery Time Objective (RTO)/RPO + [runbooks](00-architecture-basics.md#runbooks-and-automated-remediation) | **Resilience Hub** |
| Safe Regional failover switches | **Application Recovery Controller (ARC) routing controls**; orchestrated → **Region switch** |
| Org backup enforcement | **AWS Backup org policies** |
| Snapshots undeletable | **Elastic Block Store (EBS) snapshot lock** |
| Immutable backups | **Vault Lock compliance + air-gapped vault** |
| Survive Availability Zone (AZ) loss without scaling | **[Static stability](00-architecture-basics.md#resilience-patterns)** |
| Chaos with auto stop | **Fault Injection Service (FIS) + stop conditions** |

### Operational excellence

| If the scenario says… | Choose… |
|---|---|
| Reusable typed infra components | **Cloud Development Kit (CDK)** |
| Block non-compliant stacks before create | **CloudFormation Hooks (Guard)** |
| Enforce rules on all CDK constructs | **CDK Aspects** |
| DB password not in template | **ManageMasterUserPassword / dynamic reference** |
| Baseline to all accounts incl. new | **Service-managed StackSets** |
| Scanned + signed images only | **Inspector + Signer/Notation + admission control** |
| Cross-account prod deploys | **Tools account pipeline + cross-account roles + KMS artifacts** |
| Prompt/model quality gate | **Bedrock Evaluations** |
| Canary with auto rollback | **CodeDeploy [canary](00-architecture-basics.md#deployment-strategies) + alarms** |
| Vendor-neutral instrumentation | **AWS Distro for OpenTelemetry (ADOT)** |
| EKS pod metrics | **Container Insights enhanced** |
| Central logs, 7-year retention | **Cross-account subscription → Firehose → S3 Glacier** |
| Page on-call with runbooks | **Incident Manager** |
| Agent step tracing | **AgentCore Observability** |
| Synthetic user journeys | **Synthetics**; real users → **[Real User Monitoring [RUM]](00-architecture-basics.md#synthetic-monitoring-and-rum)** |
| Error-budget alerting | **Application Signals [Service Level Objective [SLO]](00-architecture-basics.md#sli-slo-and-sla) burn-rate** |
| Avoid quota limits at launch | **[Service Quotas](00-architecture-basics.md#service-quotas-and-capacity-planning) alarms/templates** |
| Safe fleet remediation | **Systems Manager (SSM) rate control + error threshold** |
| Daily pattern + slow boot | **Predictive scaling + warm pools** |

## Top traps

1. [At-least-once](00-architecture-basics.md#delivery-guarantees) by default → idempotency.
2. VPC peering not [transitive](00-architecture-basics.md#transitive-routing); TGW charges per GB.
3. Gateway endpoints only from inside the VPC.
4. Service Control Policies (SCPs) limit principals, Resource Control Policies (RCPs) limit resources; SCPs don't apply to the management account.
5. Bedrock invocation logs off by default.
6. Compute SP covers Fargate/Lambda; Elastic Compute Cloud (EC2) Instance SP doesn't.
7. Savings Plans don't reserve capacity.
8. Global Accelerator avoids Domain Name System (DNS) caching; Route 53 failover depends on Time To Live (TTL).
9. Pilot light (data live, compute off) vs [warm standby](00-architecture-basics.md#dr-strategies) (small running stack).
10. Elastic Disaster Recovery ≠ AWS Backup (continuous block replication vs periodic backups).
11. Hooks prevent; Config detects.
12. Build once, promote the same artifact.

## Numbers

| Item | Value |
|---|---|
| Exam | 75 questions (65 scored), 180 min, pass 720 |
| Step Functions | Standard ≤ 1 year; Express ≤ 5 min |
| SQS FIFO | 300 Transactions Per Second (TPS) per API (3,000 batched); high-throughput mode higher |
| API Gateway WebSocket | idle 10 min, max connection 2 h |
| Aurora Global Database | < 1 s [lag](00-architecture-basics.md#replication-lag); up to 10 secondary Regions |
| DX resiliency | max = 2 locations × 2 devices |
| Spot / Compute SP / EC2 SP | up to 90% / 66% / 72% |
| S3 IA / Glacier Instant Retrieval (Glacier IR) & Flexible / Deep Archive min | 30 / 90 / 180 days |
| KMS rotation | 90–2,560 days |
| Backup cold storage | ≥ 90 days |
