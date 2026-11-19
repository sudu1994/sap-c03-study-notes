# Domain 3: Cost-Optimized Architecture Design (15%)

> 🔰 New to a term? Concepts link to plain-English explanations in [the basics page](00-architecture-basics.md) on first mention, and every abbreviation is spelled out on first use and listed in the [glossary](00-abbreviations-glossary.md).

> **About 10 of the 65 scored questions.**
>
> Tests whether you can pick pricing models and cost-efficient architectures (including AI/ML), cut [data transfer](00-architecture-basics.md#data-transfer-costs) and network costs, build cost allocation/visibility (tagging, reporting, [chargeback](00-architecture-basics.md#unit-economics-showback-and-chargeback), alerts), and optimize storage, database, backup and observability costs.
>
> Tags like `[also: SAA]` mark material covered in another exam's notes. It is still covered in full here.

## Table of contents

- [Exam tasks and skills](#exam-tasks-and-skills)
- [Task 3.1: Architectures based on pricing models](#task-31-architectures-based-on-pricing-models)
- [Task 3.2: Data transfer and network costs](#task-32-data-transfer-and-network-costs)
- [Task 3.3: Cost allocation and visibility](#task-33-cost-allocation-and-visibility)
- [Task 3.4: Storage and database costs](#task-34-storage-and-database-costs)
- [Gotchas and exam traps](#gotchas-and-exam-traps)
- [Quick-recall summary](#quick-recall-summary)

## Exam tasks and skills

> Summarized from the official SAP-C03 exam guide. Exact wording: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

**Task 3.1 Pricing models**: 3.1.1 purchase options (provisioned capacity, Reserved Instances [RIs], [Savings Plans](00-architecture-basics.md#pricing-levers), Spot, On-Demand) · 3.1.2 cost-optimized architectures (Graviton, Step Functions Standard vs Express, Lambda) · 3.1.3 rightsizing and scaling (Compute Optimizer, scheduled/target tracking, Fargate Spot) · 3.1.4 AI/ML cost (service tiers, batching, [caching](00-architecture-basics.md#caching-patterns); Bedrock, SageMaker Artificial Intelligence [AI]).

**Task 3.2 Data transfer and network**: 3.2.1 content delivery, origin selection, caching, failover (CloudFront, Origin Shield) · 3.2.2 private connectivity, Regional patterns, inter-AZ/Region strategies (Virtual Private Cloud [VPC] endpoints, Network Address Translation [NAT] gateways, AZ-aware) · 3.2.3 cost-aware multi-Region replication (Simple Storage Service [S3] Cross-Region Replication [CRR], DynamoDB global tables) · 3.2.4 cost-effective networks (Transit Gateway [TGW] processing charges, PrivateLink pricing) · 3.2.5 AI/ML data transfer (cross-Region inference routing).

**Task 3.3 Allocation and visibility**: 3.3.1 tagging for allocation · 3.3.2 reporting (Cost Explorer, Cost and Usage Report [CUR]) · 3.3.3 policy-based tag enforcement (Service Control Policies [SCPs], Config rules, tag policies) · 3.3.4 chargeback/showback (cost categories, split cost allocation, Bedrock token usage) · 3.3.5 monitoring/alerting (Budgets, Cost Anomaly Detection).

**Task 3.4 Storage and database**: 3.4.1 tiering and lifecycle (S3 Intelligent-Tiering, Lifecycle, Glacier, Elastic File System [EFS] lifecycle) · 3.4.2 block storage (gp3, gp2, Provisioned Input/Output Operations Per Second [IOPS]) · 3.4.3 database capacity modes and reservations (DynamoDB modes, Relational Database Service [RDS] reserved, Aurora Serverless, I/O-Optimized, Database Savings Plans) · 3.4.4 cost-optimized backup/DR retention (Amazon Web Services [AWS] Backup, Data Lifecycle Manager [DLM]) · 3.4.5 cost-effective observability (log filtering, metric aggregation, retention).

---

## Task 3.1: Architectures based on pricing models

### Purchase options (skill 3.1.1) `[also: SAA]`

| Option | Discount | Commitment / flexibility | Best for |
|---|---|---|---|
| **On-Demand** | — | None | Spiky, short-term, unknown |
| **Compute Savings Plans** | up to ~66% | $/h for 1 or 3 years; any family/size/Region/Operating System (OS), **Fargate, Lambda** | Steady spend with changing compute |
| **Elastic Compute Cloud (EC2) Instance Savings Plans** | up to ~72% | One family in one Region | Stable family |
| **SageMaker Savings Plans** | up to ~64% | SageMaker usage (training, inference, notebooks) | Machine Learning (ML) platforms |
| **Database Savings Plans** | Commitment-based discount | $/h commitment across managed database services | Steady database spend with engine/size changes |
| **Standard RIs / Convertible RIs** | up to 72% / 66% | Specific attributes (Standard can be sold on Marketplace); Convertible exchangeable; **zonal RIs reserve capacity** | Fixed fleets; capacity needs |
| **Reserved DB instances / reserved nodes / reserved capacity** | Large | RDS, Aurora, Redshift, ElastiCache, OpenSearch, DynamoDB reserved capacity | Steady databases |
| **Spot Instances** | up to 90% | Interruptible (2-min notice) | [Stateless](00-architecture-basics.md#stateless-vs-stateful), batch, CI, containers, big data |
| **On-Demand Capacity Reservations** / **Capacity Blocks for ML** | — | Reserve capacity (combine with Savings Plans for discount) | Guaranteed capacity (Disaster Recovery [DR], events, Graphics Processing Unit [GPU] training) |
| **Provisioned capacity** (DynamoDB, Kinesis shards, Bedrock [Provisioned Throughput](00-architecture-basics.md#foundation-models-and-inference), Aurora provisioned) | vs on-demand | Pay for set capacity | Predictable steady load |

- **Strategy**: cover the **baseline** with Savings Plans/RIs (use Cost Explorer recommendations, coverage/utilization reports), burst with On-Demand, interruptible parts on Spot (mixed instances policies, Spot Fleet/EC2 Fleet, price-capacity-optimized), review commitments centrally in the management account (shared across the org).
- **Exam triggers:** "steady compute that will move from EC2 to Fargate and Lambda" → **Compute Savings Plans**. "Guaranteed GPU capacity for a 2-week training job" → **Capacity Blocks for ML**. "Steady RDS that might change engines" → **Database Savings Plans** (vs reserved instances tied to engine/class).

### Cost-optimized architecture choices (skill 3.1.2) `[also: SAA, DVA]`

- **Graviton** (ARM) EC2, RDS/Aurora, ElastiCache, OpenSearch, Lambda (arm64), Fargate: ~20–40% better price-performance.
- **Step Functions Standard vs Express**: Standard billed **per state transition** (good for long-running, low-volume, auditable); Express billed **per request + duration/memory** (much cheaper for high-volume, short workflows). Use Express (or nested Express within Standard) for high-frequency processing.
- **Lambda**: right-size memory (Power Tuning), arm64, avoid idle waits (use Step Functions waits or [durable functions](00-architecture-basics.md#durable-execution) that suspend without compute charges), batch event processing, provisioned concurrency only where needed; for steady very high throughput compare with Fargate/EC2.
- **Serverless vs containers vs EC2**: serverless for spiky/low utilization; containers/EC2 with Savings Plans for steady high utilization.
- **Managed services** reduce ops cost (TCO) even if unit price higher.
- **Exam triggers:** "millions of short workflow executions per day are expensive in Standard" → **Express Workflows**. "Reduce compute cost with no app changes on supported runtimes" → **Graviton/arm64**.

### Rightsizing and scaling (skill 3.1.3) `[also: SOA]`

- **AWS Compute Optimizer** (EC2, Auto Scaling groups [ASGs], Elastic Block Store [EBS], Lambda, Elastic Container Service [ECS] on Fargate, RDS/Aurora, licenses, idle resources; org-wide; enhanced metrics), Cost Explorer rightsizing, CloudWatch agent memory metrics.
- **Scaling**: target tracking, step, **scheduled** (business hours; scale dev to zero nights/weekends), **predictive scaling**, warm pools; ECS/EKS autoscaling (Karpenter consolidation), **Fargate Spot** for interruptible tasks (up to ~70% off), Spot in ASGs with capacity rebalancing, Instance Scheduler for non-prod.
- **Exam triggers:** "dev environments idle outside business hours" → **scheduled scaling/stop**. "Interruptible container batch jobs" → **Fargate Spot**.

### AI/ML cost optimization (skill 3.1.4) `[also: AIP, MLA]`

- **Bedrock service tiers/options**: on-demand (pay per token), **Provisioned Throughput** (steady high volume/custom models), **batch inference** (~50% cheaper for asynchronous jobs), **latency-optimized** vs standard inference, **service tiers** for different priority/price trade-offs where offered, smaller/cheaper models (**Intelligent Prompt Routing**, model distillation), **prompt caching** (reuse long static context), concise prompts/outputs (`maxTokens`), reranking to reduce context, **semantic caching** (ElastiCache/MemoryDB/OpenSearch vector cache of prior answers), application inference profiles for cost tracking.
- **SageMaker AI**: **Savings Plans**, **Managed Spot Training** (checkpoints), right instance families (**Inferentia/Trainium**, Graviton CPUs), **serverless/async inference with scale to zero**, **multi-model endpoints/inference components** to share hardware, **batch transform** for offline, auto scaling, quantization/compilation, stop idle notebooks/Studio apps, Training Plans for reserved capacity.
- **Batching**: batch inference jobs, micro-batching requests, Lambda event batching, embedding documents in batches.
- **Exam triggers:** "nightly summarization of 2 million documents cheaply" → **Bedrock batch inference**. "Many low-traffic custom models" → **Multi-Model Endpoint (MME)/inference components with scale to zero**. "Repeated similar questions" → **semantic caching**.

---

## Task 3.2: Data transfer and network costs

### Content delivery and caching (skill 3.2.1) `[also: SAA]`

- **CloudFront**: S3/ALB origins (S3→CloudFront transfer free; CloudFront egress cheaper than direct), **cache policies** (minimal cache keys → higher hit ratio), long TTLs + versioned assets, compression, **Origin Shield** (central regional cache layer that collapses requests to origin: fewer origin fetches/lower origin load, especially for multi-Region or live video), **origin groups** for failover, **price classes** to exclude expensive edge regions, **CloudFront Security Savings Bundle** (commitment discount), Lambda@Edge vs CloudFront Functions (cost), VPC origins (no public Application Load Balancer [ALB]).
- **Origin selection**: S3 for static, ALB/API Gateway for dynamic, MediaPackage/MediaStore for video, multi-origin behaviors.
- **Exam triggers:** "reduce origin load from many edge locations" → **Origin Shield**. "Cut egress cost of serving S3 assets globally" → **CloudFront**.

### Private connectivity and AZ/Region traffic patterns (skill 3.2.2) `[also: SAA, ANS]`

- **VPC endpoints**: **gateway endpoints** for S3/DynamoDB (free; remove NAT processing charges), **interface endpoints** (hourly + per-GB; cheaper than NAT per GB for heavy AWS Application Programming Interface [API] traffic; centralize shared interface endpoints in a [hub](00-architecture-basics.md#hub-and-spoke) VPC with Route 53 private zones to reduce count—watch TGW processing charges).
- **NAT gateways**: per-AZ for High Availability (HA) and to avoid cross-AZ charges; **centralized egress VPC** via TGW reduces NAT count but adds TGW per-GB processing; [Internet Protocol version 6 [IPv6]](00-architecture-basics.md#dual-stack-and-ipv6) + egress-only Internet Gateway (IGW) avoids NAT charges.
- **AZ-aware architectures**: keep chatty traffic within the same Availability Zone [AZ] (AZ-affinity routing: ALB cross-zone off where appropriate, Network Load Balancer [NLB] cross-zone off by default (cross-zone charged), Kafka **rack awareness** / Managed Streaming for Apache Kafka [MSK] follower fetching, ElastiCache reads from same-AZ replicas, Elastic Kubernetes Service [EKS] **topology-aware routing**), private IP addresses (IPs) instead of public/Elastic IP addresses (EIPs).
- **Regional patterns**: process data in the Region where it lives; avoid unnecessary cross-Region replication; use Direct Connect for large on-prem transfers (lower egress rate).
- **Exam triggers:** "NAT gateway costs from S3 downloads" → **S3 gateway endpoint**. "High cross-AZ charges between Kafka clients and brokers" → **MSK follower fetching (rack-aware consumers)**.

### Cost-aware multi-Region replication (skill 3.2.3) `[also: SAA]`

- **S3 CRR**: replicate only needed prefixes/tags (filters), choose cheaper destination storage class (e.g., Standard-IA/Glacier for DR copies), Replication Time Control (RTC) only when Service Level Agreement (SLA) required (extra cost), avoid replicating delete markers if not needed, batch replication for existing objects as one-off.
- **DynamoDB global tables**: replicated write capacity (rWCU) in every replica Region → replicate only tables that need multi-Region; consider on-demand vs provisioned per Region; Time To Live (TTL) deletes replicate (free deletes); alternatives: export/backup copies for DR (cheaper, higher [Recovery Point Objective [RPO]](00-architecture-basics.md#rpo-and-rto)).
- **Aurora Global Database** (replicated I/O and storage costs per secondary) vs cross-Region snapshot copies for backup-and-restore DR.
- **Exam triggers:** "DR copy of S3 data at minimal cost, RPO hours" → **CRR to Glacier/IA class or AWS Backup copies** rather than RTC to Standard.

### Cost-effective network architectures (skill 3.2.4) `[also: ANS]`

| Component | Pricing | Cost tips |
|---|---|---|
| **Transit Gateway** | Per attachment-hour + **per-GB data processing** | Use **peering** for high-volume VPC pairs (no processing fee), avoid hairpinning through TGW, consolidate attachments (VPC sharing) |
| **VPC peering** | No hourly; data transfer only (same-AZ free) | Best for few heavy flows |
| **PrivateLink** | Interface endpoint per AZ-hour + per-GB (provider pays NLB) | Share endpoints centrally; prefer gateway endpoints for S3/DynamoDB |
| **NAT gateway** | Per hour + per-GB processed | Endpoints, IPv6, per-AZ placement |
| **Cloud WAN** | Core network edge hours + attachments + data | Global policy simplicity vs cost |
| **Direct Connect** | Port hours + lower data-out rate | Large steady transfer volumes |
| **Virtual Private Network (VPN)** | Per connection-hour + data out | Low volume/backup |
| **Global Accelerator** | Hourly + data transfer premium | Only when static IPs/failover needed |

- **Exam triggers:** "two Virtual Private Clouds (VPCs) exchange 100 TB/month through TGW; reduce cost" → **VPC peering** for that pair. "Hundreds of VPCs need S3 privately" → **gateway endpoints per VPC (free)**.

### AI/ML data transfer costs (skill 3.2.5)

- **Cross-Region inference routing** (Bedrock inference profiles) distributes requests across Regions within a geography for throughput **without extra charge for the routing itself** (billed at source Region pricing), avoiding over-provisioning; keep data and models co-located (training data in the training Region; vector stores near apps), use PrivateLink endpoints for Bedrock (avoid NAT), compress payloads, cache embeddings/results, batch transfers, avoid repeatedly downloading models (SageMaker Fast Model Loader/container caching; Elastic Container Registry [ECR] pull-through and same-Region replication).
- **Exam triggers:** "throttling at peak; avoid buying extra provisioned capacity" → **cross-Region inference profile**. "NAT costs from Bedrock calls in private subnets" → **Bedrock interface endpoint**.

---

## Task 3.3: Cost allocation and visibility

### Tagging strategies (skill 3.3.1) `[also: SCS]`

- Standard keys: `CostCenter`, `BusinessUnit`, `Project`, `Environment`, `Application`, `Owner`, `Tenant`; **activate** user-defined and AWS-generated **cost allocation tags** (not retroactive); tag at creation via [Infrastructure as Code [IaC]](00-architecture-basics.md#infrastructure-as-code-and-policy-as-code) default tags; account structure as a primary allocation dimension (one workload per account simplifies cost attribution).

### Cost reporting and analytics (skill 3.3.2) `[also: SAA]`

- **AWS Cost Explorer** (trends, forecasts, filters/grouping by tag/account/service/usage type, Reserved Instance [RI]/SP recommendations and utilization/coverage, rightsizing), **AWS Cost and Usage Report / CUR 2.0 via Data Exports** (hourly line items, resource IDs, tags, amortized costs) to S3 → **Athena**/QuickSight dashboards (**Cloud Intelligence Dashboards**), **FinOps Open Cost and Usage Specification (FOCUS)** format exports, AWS Billing Conductor (pro forma rates), Cost Optimization Hub (consolidated recommendations).

### Policy-based tag enforcement (skill 3.3.3) `[also: SCS]`

- **Tag policies** (allowed keys/values, case, enforce on resource types), **SCPs** denying create actions without required tags (`aws:RequestTag` + `Null` condition) and denying tag deletion, **AWS Config `required-tags`** rule with remediation, Service Catalog TagOptions, CloudFormation hooks/cfn-guard checks.
- **Exam triggers:** "resources must not be created without CostCenter tag" → **Service Control Policy (SCP) with `aws:RequestTag`** (+ tag policy for allowed values).

### Chargeback and showback (skill 3.3.4)

- **AWS Cost Categories**: rules grouping costs by account, tag, service, charge type into business-defined categories (teams, products), with **split charge rules** (allocate shared costs like support or networking proportionally/fixed).
- **Split cost allocation data**: allocate shared **ECS** and **EKS** cluster costs to individual tasks/pods (Central Processing Unit [CPU]/memory reservations/usage) in CUR, for per-team/namespace chargeback.
- **Bedrock token usage monitoring**: **application inference profiles** with tags per team/app (costs and CloudWatch metrics per profile), `InputTokenCount`/`OutputTokenCount` metrics, invocation logs aggregated in Athena by user/tenant for internal billing.
- **Billing Conductor** for custom rate showback; per-tenant cost via tags/metrics in Software as a Service (SaaS).
- **Exam triggers:** "charge each team for its share of a shared EKS cluster" → **split cost allocation data**. "Allocate shared networking costs across business units" → **Cost Categories split charges**. "Bill internal teams for GenAI usage" → **application inference profiles + tags**.

### Cost monitoring and alerting (skill 3.3.5) `[also: SAA]`

- **AWS Budgets**: cost/usage/RI/SP budgets per account, tag, cost category; alerts on actual/forecast thresholds via email/SNS/chat; **Budget actions** (apply Identity and Access Management [IAM] policy/SCP, stop EC2/RDS) for automatic [guardrails](00-architecture-basics.md#guardrails).
- **AWS Cost Anomaly Detection**: ML monitors (by service, account, cost category, tag) alerting on unusual spend with root cause hints; daily/weekly summaries or individual alerts via Simple Notification Service (SNS).
- **Exam triggers:** "detect unexpected spend spikes automatically" → **Cost Anomaly Detection**. "Stop sandbox resources when budget exceeded" → **Budget actions**.

---

## Task 3.4: Storage and database costs

### Storage tiering and lifecycle (skill 3.4.1) `[also: SAA]`

- **S3 Intelligent-Tiering** (automatic tiers: Frequent, Infrequent (30 days), Archive Instant (90 days), optional Archive Access/Deep Archive Access; monitoring fee per object ≥ 128 KB; no retrieval fees) for unknown/changing access; **S3 Lifecycle** transitions (Standard → IA (≥ 30 days) → Glacier Instant/Flexible → Deep Archive) and expirations, noncurrent version expiration, abort incomplete multipart uploads; **S3 Glacier classes** (Instant Retrieval ms; Flexible minutes–hours; Deep Archive 12–48 h; minimum durations 90/90/180 days); **S3 Storage Lens** for optimization insights; **EFS lifecycle** (IA, Archive), EFS One Zone for non-critical; **FSx** Hard Disk Drive (HDD)/dedup/ONTAP tiering.
- **Exam triggers:** "access pattern unknown, minimize management" → **Intelligent-Tiering**. "Compliance archive rarely read" → **Glacier Deep Archive** via lifecycle.

### Block storage optimization (skill 3.4.2) `[also: SAA, SOA]`

- **gp3** (baseline 3,000 IOPS/125 MiB/s included; provision IOPS/throughput independently; ~20% cheaper than gp2) → migrate gp2 with Elastic Volumes; **io2 Block Express** only for very high IOPS/durability; **st1/sc1** for throughput/cold; right-size volumes (pay for provisioned), delete unattached volumes, snapshot archive for long retention, use instance store for scratch.
- **Exam triggers:** "gp2 volumes over-sized to get IOPS" → **gp3 with provisioned IOPS at smaller size**.

### Database cost optimization (skill 3.4.3) `[also: SAA]`

- **DynamoDB**: **on-demand** (spiky/unknown) vs **provisioned + auto scaling** (steady) + **reserved capacity**; **Standard-Infrequent Access (Standard-IA) table class** for cold tables; TTL for free deletes; avoid scans; DynamoDB Accelerator (DAX) to reduce Read Capacity Units (RCUs).
- **RDS/Aurora**: **reserved DB instances**, **Database Savings Plans**, Graviton classes, right-size (Compute Optimizer), **Aurora Serverless v2** (scale with demand, scale to zero/auto-pause for dev), **Aurora I/O-Optimized** (no per-I/O charge; choose when I/O > ~25% of Aurora spend) vs Standard, read replicas only when needed, stop non-prod instances, storage autoscaling caps, gp3 storage for RDS, open-source engines instead of commercial licenses.
- **Redshift**: Serverless for intermittent; reserved nodes for steady; pause/resume provisioned; Spectrum for cold data in S3.
- **Exam triggers:** "Aurora bill dominated by I/O charges" → **Aurora I/O-Optimized**. "Dev databases used a few hours a day" → **Aurora Serverless v2 with auto-pause**.

### Cost-optimized backup and DR retention (skill 3.4.4) `[also: SOA]`

- **AWS Backup**: plans with **lifecycle to cold storage** (≥ 90 days in cold), retention aligned to policy (not "forever"), cross-Region copies only for critical data, **Backup Audit Manager** to verify; **EBS snapshots** are incremental; **Data Lifecycle Manager** retention counts and **snapshot archive** for long-term; RDS automated backups vs manual snapshots (delete old), exports to S3 Parquet for cheap long retention; choose cheapest DR strategy meeting Recovery Time Objective (RTO)/RPO (backup & restore/pilot light).
- **Exam triggers:** "keep monthly backups for 7 years cheaply" → **AWS Backup lifecycle to cold storage** (or snapshot archive).

### Cost-effective observability (skill 3.4.5) `[also: SOA]`

- **Logs**: set **retention** per log group, **log filtering** at the source (log levels, sampling, drop noisy fields; Lambda log level controls; FireLens filters), **CloudWatch Logs Infrequent Access** class for rarely queried logs, export/archive to S3 (Glacier tiers) instead of keeping in CloudWatch, subscription filters only for needed data, avoid duplicate ingestion.
- **Metrics**: **aggregate** (embedded metric format, fewer dimensions; avoid high-cardinality custom metrics), Metrics Insights queries instead of many alarms, standard vs high resolution only where needed, composite alarms.
- **Traces**: sampling rules (X-Ray/OpenTelemetry), Transaction Search with indexing ratios.
- **Exam triggers:** "CloudWatch Logs costs growing; logs rarely read after 30 days" → **retention + export to S3/IA class**. "Custom metrics bill high due to per-user dimensions" → **reduce dimensions/aggregate**.

---

## Gotchas and exam traps

- Compute SP covers **Fargate and Lambda**; EC2 Instance SP doesn't.
- Zonal RIs/Capacity Reservations reserve capacity; Savings Plans don't.
- **Express Workflows** for high-volume short flows.
- **Gateway endpoints** are free; interface endpoints and NAT charge per GB.
- **TGW** has per-GB processing; peering doesn't.
- **Origin Shield** reduces origin fetches.
- Intelligent-Tiering: objects < 128 KB aren't monitored/tiered.
- Aurora **I/O-Optimized** when I/O > ~25% of spend.
- **Split cost allocation data** for ECS/EKS chargeback; **Cost Categories** for shared costs.
- **Cost Anomaly Detection** for unexpected spikes; **Budgets actions** for automatic controls.
- Bedrock batch inference ~50% cheaper; prompt caching cuts repeated context costs.

## Quick-recall summary

- **Pricing**: On-Demand/SPs (Compute, EC2, SageMaker, Database)/RIs/Spot/Capacity Reservations/provisioned capacity; Graviton; Step Functions pricing models; Compute Optimizer and scaling; AI/ML tiers, batching, caching.
- **Network**: CloudFront + Origin Shield, endpoints vs NAT, AZ-aware traffic, cost-aware replication, TGW vs peering vs PrivateLink pricing, cross-Region inference.
- **Visibility**: tags, Cost Explorer/CUR/Data Exports/Athena, tag enforcement (tag policies, SCPs, Config), Cost Categories/split cost allocation/Bedrock inference profiles, Budgets/Anomaly Detection.
- **Storage/DB**: Intelligent-Tiering/Lifecycle/Glacier/EFS lifecycle, gp3, DynamoDB modes/reserved/IA class, RDS reserved/Database SPs/Serverless v2/I/O-Optimized, Backup lifecycle/DLM, observability cost controls.
