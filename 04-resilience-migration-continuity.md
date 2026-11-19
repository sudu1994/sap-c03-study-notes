# Domain 4: Resilience, Migration, and Business Continuity (15%)

> 🔰 New to a term? Concepts link to plain-English explanations in [the basics page](00-architecture-basics.md) on first mention, and every abbreviation is spelled out on first use and listed in the [glossary](00-abbreviations-glossary.md).

> **About 10 of the 65 scored questions.**
>
> Tests whether you can plan and execute migrations (discovery, [waves](00-architecture-basics.md#wave-planning), rehost, data/database migration, [replatform](00-architecture-basics.md#migration-strategies-7-rs), refactor, legacy and mainframe modernization), design and test disaster recovery, and build business continuity (backup governance, failover tests, resilient design, [ransomware](00-architecture-basics.md#ransomware-resilience) protection, [chaos engineering](00-architecture-basics.md#chaos-engineering)).
>
> Tags like `[also: SAA]` mark material covered in another exam's notes. It is still covered in full here.

## Table of contents

- [Exam tasks and skills](#exam-tasks-and-skills)
- [Task 4.1: Migration strategies](#task-41-migration-strategies)
- [Task 4.2: Disaster recovery architectures](#task-42-disaster-recovery-architectures)
- [Task 4.3: Business continuity and resiliency](#task-43-business-continuity-and-resiliency)
- [Gotchas and exam traps](#gotchas-and-exam-traps)
- [Quick-recall summary](#quick-recall-summary)

## Exam tasks and skills

> Summarized from the official SAP-C03 exam guide. Exact wording: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

**Task 4.1 Migration strategies**: 4.1.1 discovery and portfolio assessment (dependencies, waves) · 4.1.2 rehosting (AWS Transform MGN (formerly Application Migration Service), Amazon Web Services [AWS] Transform) · 4.1.3 database and data migration (Database Migration Service [DMS], DataSync) · 4.1.4 replatforming to managed services (Relational Database Service [RDS], Aurora, Elastic Container Service [ECS], Lambda) · 4.1.5 refactoring ([microservices](00-architecture-basics.md#microservices-and-service-mesh), serverless, incremental modernization, [strangler fig](00-architecture-basics.md#strangler-fig-pattern)) · 4.1.6 modernizing legacy workloads incl. mainframes, applications and databases.

**Task 4.2 Disaster recovery**: 4.2.1 Disaster Recovery (DR) to meet [RTO](00-architecture-basics.md#rpo-and-rto)/RPO/cost · 4.2.2 continuous replication (Elastic Disaster Recovery) · 4.2.3 DR assessment and recovery procedures (Resilience Hub, Systems Manager [SSM] [runbooks](00-architecture-basics.md#runbooks-and-automated-remediation)) · 4.2.4 multi-Region DR with replication and failover (Route 53 health checks, Global Accelerator, Application Recovery Controller [ARC]) · 4.2.5 DR testing and validation (Resilience Hub) · 4.2.6 multi-cluster container High Availability (HA)/DR (Elastic Kubernetes Service [EKS], ECS).

**Task 4.3 Continuity and resiliency**: 4.3.1 centralized backup governance and cross-account policies (AWS Backup) · 4.3.2 failover tests and recovery time measurement (Fault Injection Service [FIS], Route 53 health checks) · 4.3.3 redundancy, fault tolerance, self-healing · 4.3.4 ransomware/accidental deletion protection (Simple Storage Service [S3] Object Lock, Elastic Block Store [EBS] snapshot lock, Backup Vault Lock) · 4.3.5 chaos engineering (FIS experiment templates, steady-state hypotheses).

---

## Task 4.1: Migration strategies

### Discovery, portfolio assessment and wave planning (skill 4.1.1) `[also: SAA]`

- **Phases**: **Assess** (business case: **Migration Evaluator** Total Cost of Ownership [TCO], readiness) → **[Mobilize](00-architecture-basics.md#migration-phases)** (landing zone, discovery, portfolio analysis, skills, pilot migrations) → **Migrate and modernize** (waves).
- **Discovery tools**: **AWS Application Discovery Service** (agentless collector for VMware, Discovery Agents for physical/other Virtual Machines [VMs]: server specs, utilization, running processes, **network connections/dependencies**), import from CMDBs/third-party tools; **AWS Migration Hub** (central tracking, strategy recommendations); **AWS Transform** ([agentic](00-architecture-basics.md#ai-agents) Artificial Intelligence [AI] service for migration and modernization) **assessment** capabilities that analyze discovered inventories to produce business cases, dependency groupings and **wave plans**; **DMS Fleet Advisor** (database inventory).
- **Portfolio analysis**: classify each app with the **7 Rs** (retire, retain, rehost, relocate, replatform, repurchase, refactor) by business value, complexity, dependencies, licensing, compliance; **dependency mapping** → group tightly coupled apps into the same **wave**; plan cutover windows, rollback plans, right-sizing targets.
- **Exam triggers:** "understand server dependencies to group migration waves" → **Application Discovery Service (agents for network connections) + Migration Hub/AWS Transform**. "Build the business case/TCO" → **Migration Evaluator**.

### Rehosting (skill 4.1.2) `[also: SAA]`

- **AWS Transform MGN** (previously **AWS Application Migration Service, Application Migration Service [MGN]**): installs a **replication agent** on source servers (physical, VMware, Hyper-V, other clouds) → **continuous block-level replication** to a low-cost **staging area** in AWS → launch **test instances** non-disruptively → **cutover** with minutes of downtime; launch templates for target instance types/subnets; **post-launch actions** (install SSM agent, run scripts, modernize); supports wave-based mass migrations and large-scale import.
- **AWS Transform**: agentic AI service that accelerates migrations and modernization: VMware migration (discovery, network conversion of VMware networks to Virtual Private Cloud [VPC]/security groups, wave planning, orchestrating MGN rehost), .NET modernization (Windows .NET Framework → cross-platform .NET), mainframe modernization (Common Business-Oriented Language [COBOL] analysis, decomposition, refactoring to Java), with human review checkpoints.
- **Relocate**: **VMware Cloud on AWS** (VMware Hybrid Cloud Extension [HCX] vMotion of VMs without conversion).
- **Exam triggers:** "migrate 500 servers with minimal downtime and no code changes" → **AWS Transform MGN**. "Migrate VMware estate including network conversion with AI assistance" → **AWS Transform for VMware**.

### Database and data migration (skill 4.1.3) `[also: SAA, DEA]`

- **AWS DMS**: **full load**, **full load + Change Data Capture [CDC]** (ongoing replication for near-zero-downtime cutover), CDC only; replication instances or **DMS Serverless**; homogeneous and heterogeneous (with **DMS Schema Conversion** or **Schema Conversion Tool [SCT]** for schema/code conversion; generative AI-assisted conversion); targets include RDS/Aurora, Redshift, DynamoDB, S3, OpenSearch, Kinesis, DocumentDB; validation; **Fleet Advisor**; DMS + **Snowball Edge** for very large databases over slow links.
- **Native/homogeneous tools**: RDS MySQL/PostgreSQL native replication, Percona XtraBackup to Aurora MySQL, pg_dump/logical replication, Oracle Data Pump, Structured Query Language (SQL) Server backup/restore to RDS from S3, **Aurora read replica** promotion from RDS.
- **File/object data**: **AWS DataSync** (online, scheduled, verified; Network File System [NFS]/Server Message Block [SMB]/Hadoop Distributed File System [HDFS]/object/other clouds → S3/EFS/FSx), **Snowball Edge**, **AWS Data Transfer Terminal** (bring devices to AWS facilities for high-speed upload), Storage Gateway for gradual hybrid, Transfer Family for partner feeds.
- **Exam triggers:** "Oracle → Aurora PostgreSQL with minimal downtime" → **Schema Conversion + DMS full load + CDC**. "500 TB of files over 1 Gbps link within 2 weeks" → **Snowball Edge** (or Data Transfer Terminal); "ongoing sync until cutover" → **DataSync**.

### Replatforming to managed services (skill 4.1.4) `[also: SAA]`

| From | Replatform to | Benefit |
|---|---|---|
| Self-managed DB on servers | **RDS / Aurora** | Managed backups/patching/HA, read replicas |
| VMs running apps | **ECS/EKS on Fargate** (containerize with minimal changes; **App2Container** for Java/.NET) | Density, autoscaling, no Operating System (OS) patching |
| Scheduled scripts/cron jobs | **Lambda + EventBridge Scheduler** | No servers |
| Message brokers | **Amazon MQ** | Managed brokers, same protocols |
| File servers | **FSx / Elastic File System (EFS)** | Managed file systems |
| Web apps | **Elastic Beanstalk**/App Runner | Platform as a Service (PaaS) |
| Self-managed Kafka/Hadoop | **Managed Streaming for Apache Kafka (MSK) / Elastic MapReduce (EMR)** | Managed clusters |

- **Exam triggers:** "reduce ops for a self-managed MySQL fleet with minimal app change" → **RDS/Aurora MySQL**. "Containerize existing Java apps quickly" → **App2Container → ECS/EKS on Fargate**.

### Refactoring and incremental modernization (skill 4.1.5)

- **Strangler fig pattern**: put a façade (Application Programming Interface [API] Gateway, Application Load Balancer [ALB] rules, CloudFront behaviors, **Migration Hub Refactor Spaces** concepts) in front of the monolith; route specific paths/features to new microservices (Lambda, containers); progressively move functionality; retire the monolith.
- **Microservices decomposition**: by business capability/domain-driven design bounded contexts; database-per-service (split shared databases; use events/CDC for data sync); asynchronous communication (EventBridge/Simple Notification Service [SNS]/Simple Queue Service [SQS]); **[anti-corruption](00-architecture-basics.md#anti-corruption-layer) layers**; sagas for distributed transactions.
- **Serverless adoption**: [event-driven](00-architecture-basics.md#event-driven-architecture) functions, managed data stores (DynamoDB), Step Functions [orchestration](00-architecture-basics.md#orchestration-vs-choreography).
- **Patterns**: branch by abstraction, parallel run, feature flags (AppConfig), [canary](00-architecture-basics.md#deployment-strategies) releases.
- **Exam triggers:** "modernize a monolith incrementally without big-bang rewrite" → **strangler fig with API Gateway routing**. "Split shared database between new services" → **database-per-service + CDC/events**.

### Legacy, mainframe and database modernization (skill 4.1.6)

- **Mainframes**: **AWS Transform for mainframe** (AI-driven analysis of COBOL/Job Control Language [JCL], documentation, decomposition, refactoring to Java) and **AWS Mainframe Modernization** service patterns: **automated refactoring** (e.g., AWS Blu Age: COBOL → Java on managed runtime) or **replatforming** (Rocket Software/Micro Focus runtime to run COBOL on AWS), data migration (Virtual Storage Access Method [VSAM]/Db2 → Aurora/RDS), file transfer, **mainframe data replication** (Precisely) for coexistence.
- **Applications**: .NET Framework → .NET on Linux (AWS Transform for .NET), Windows → Linux containers, Java version upgrades (Amazon Q Developer/Kiro code transformation), API-enable legacy systems (API Gateway façade).
- **Databases**: commercial → open source (Oracle/SQL Server → Aurora PostgreSQL with DMS Schema Conversion, **Babelfish for Aurora PostgreSQL** to run Transact-SQL [T-SQL] apps with minimal changes), relational → purpose-built (DynamoDB for key-value), data warehouse → Redshift.
- **Exam triggers:** "move COBOL mainframe apps to AWS by converting to Java" → **AWS Transform for mainframe / Blu Age refactoring**. "SQL Server apps to PostgreSQL with minimal code change" → **Babelfish for Aurora PostgreSQL**.

---

## Task 4.2: Disaster recovery architectures

### DR strategy selection (skill 4.2.1) `[also: SAA]`

| Strategy | Recovery Point Objective (RPO) | Recovery Time Objective (RTO) | Cost | Key components |
|---|---|---|---|---|
| **Backup and restore** | Hours | Hours–day | $ | AWS Backup cross-Region copies, S3 Cross-Region Replication (CRR), [Infrastructure as Code [IaC]](00-architecture-basics.md#infrastructure-as-code-and-policy-as-code) to rebuild, Amazon Machine Image (AMI) copies |
| **[Pilot light](00-architecture-basics.md#dr-strategies)** | Minutes | Tens of minutes | $$ | Live data replication (Aurora Global DB, DynamoDB global tables, S3 CRR, **Elastic Disaster Recovery** staging), compute off/at zero |
| **Warm standby** | Seconds | Minutes | $$$ | Scaled-down full stack running; scale up + DNS/Global Accelerator failover |
| **Multi-site active/active** | ~0 | ~0 | $$$$ | Full capacity in multiple Regions; global tables/Aurora DSQL/Global Database with write forwarding; latency routing |

- Choose the cheapest strategy meeting **both RTO and RPO**; consider data consistency (async replication = some data loss), dependencies (identity, Domain Name System [DNS], secrets, [quotas](00-architecture-basics.md#service-quotas-and-capacity-planning) in DR Region), and **[static stability](00-architecture-basics.md#resilience-patterns)** (DR Region shouldn't depend on primary Region control planes).

### Continuous replication with AWS Elastic Disaster Recovery (skill 4.2.2)

- **AWS Elastic Disaster Recovery (DRS)**: agent-based **continuous block-level replication** from on-prem, other clouds or AWS Regions/AZs into a **low-cost staging area** (small instances + EBS); **point-in-time recovery snapshots** (recover to a time before ransomware/corruption); launch **recovery instances** in minutes (drills without disrupting replication); **failback** to the source; RPO seconds, RTO minutes; cross-Region DR for Elastic Compute Cloud (EC2).
- **Exam triggers:** "DR for 200 on-prem servers with RPO seconds and RTO minutes at low cost" → **Elastic Disaster Recovery**. "Recover servers to the state before a ransomware attack" → **DRS point-in-time recovery**.

### DR assessment and recovery procedures (skill 4.2.3)

- **AWS Resilience Hub**: define apps (from CloudFormation, Terraform state, EKS, resource groups, myApplications), set **resiliency policies** (RTO/RPO targets for application, infrastructure, Availability Zone [AZ], Region disruptions), run **assessments** (estimated vs target RTO/RPO), get **recommendations** (architecture changes, alarms, **SOPs**/SSM runbooks, **FIS experiments**), track **resilience score**, [drift](00-architecture-basics.md#model-monitoring) detection, integrate into [Continuous Integration / Continuous Delivery [CI/CD]](00-architecture-basics.md#cicd-and-devsecops).
- **Systems Manager runbooks**: Automation documents for failover steps (promote replica, update DNS, scale Auto Scaling groups [ASGs], restore from backup), with approvals; **Incident Manager** response plans; **ARC Region switch** plans for orchestrated multi-Region recovery.
- **Exam triggers:** "validate whether each app meets RTO/RPO and generate runbooks" → **Resilience Hub**.

### Multi-Region DR with replication and failover (skill 4.2.4) `[also: SAA, ANS]`

- **Data replication**: Aurora Global Database (managed **switchover** RPO 0 for planned, **failover** for unplanned), DynamoDB global tables, S3 CRR (+ Replication Time Control [RTC]) / Multi-Region Access Points with failover controls, ElastiCache Global Datastore, Secrets Manager replicas, multi-Region Key Management Service (KMS) keys, Elastic Container Registry (ECR) replication, AMI/snapshot copies, AWS Backup copies.
- **Traffic failover**: **Route 53** failover/latency routing with **health checks** (calculated checks, alarm-based for private), **Global Accelerator** (endpoint group health, traffic dials; no DNS [caching](00-architecture-basics.md#caching-patterns) delay), **Amazon Application Recovery Controller (ARC)**: **routing controls** (highly available on/off switches in a 5-Region cluster that flip Route 53 health checks), **readiness checks** (verify DR resources/quotas match), **zonal shift/autoshift** (AZ evacuation), **Region switch** (managed plans orchestrating multi-step cross-Region recovery: Aurora failover, scaling, DNS).
- **Exam triggers:** "reliable, manual-but-safe Regional failover independent of the impaired Region's control plane" → **ARC routing controls**. "Orchestrate the whole multi-Region recovery sequence" → **ARC Region switch**. "Failover in seconds for Transmission Control Protocol (TCP) app with static IP addresses (IPs)" → **Global Accelerator**.

### DR testing and validation (skill 4.2.5)

- **Resilience Hub** assessments and recommended **FIS** experiments, **Elastic Disaster Recovery drills** (non-disruptive recovery instance launches), **AWS Backup restore testing** (scheduled automatic restores, measured restore times), ARC readiness checks, game days, failover runbook execution in non-prod and controlled prod tests, measure actual RTO/RPO.

### Multi-cluster containers for HA/DR (skill 4.2.6)

- **EKS**: multiple clusters across AZs/Regions (active/active or active/passive), **Git-based operations [GitOps]** (Argo CD/Flux) to keep clusters in sync, Route 53/Global Accelerator in front of per-cluster ingresses, backups of cluster state and persistent volumes (e.g., Velero, EBS/EFS backups via AWS Backup), cell-based clusters to limit blast radius, cluster upgrades via blue/green clusters.
- **ECS**: services across Availability Zones [AZs] (spread placement), duplicate clusters in another Region deployed via IaC/pipelines, images replicated in ECR, data replicated, DNS/Global Accelerator failover.
- **Exam triggers:** "Kubernetes workloads must survive a Region outage" → **multi-Region EKS clusters + GitOps + global routing + replicated data**.

---

## Task 4.3: Business continuity and resiliency

### Centralized backup governance (skill 4.3.1) `[also: SOA, SCS]`

- **AWS Backup** with **Organizations**: **backup policies** (org-wide plans attached to Organizational Units [OUs]/accounts), **delegated administrator**, **cross-account** and **cross-Region copies** to a central backup account, **Backup Vault Lock**, **logically air-gapped vaults** (shared via RAM to recovery accounts), **Backup Audit Manager** (frameworks/controls/reports), **restore testing**, legal holds, tag-based selection; service opt-in settings.
- **Exam triggers:** "enforce daily backups with 35-day retention and cross-account copy in all accounts" → **AWS Backup org backup policies + central backup account**.

### Failover tests and recovery time measurement (skill 4.3.2)

- **AWS FIS** scenarios (AZ power interruption, cross-Region connectivity disruption, instance/task termination, RDS/Aurora failover, network disruption, API throttling) with **stop conditions** (CloudWatch alarms); measure time to detect/fail over/recover via CloudWatch metrics, **Route 53 health check** status changes and timestamps, [synthetic](00-architecture-basics.md#synthetic-monitoring-and-rum) canaries; record against RTO.
- **Exam triggers:** "measure how long Route 53 failover takes during an AZ failure" → **FIS AZ scenario + health check/canary metrics**.

### Resilient design: redundancy, fault tolerance, self-healing (skill 4.3.3) `[also: SAA]`

- **Redundancy**: multi-AZ everything (ASGs, Elastic Load Balancing [ELB], RDS Multi-AZ, Aurora replicas, Network Address Translation [NAT] per AZ, ElastiCache Multi-AZ), multi-Region for critical, redundant connectivity (Direct Connect [DX] + Virtual Private Network [VPN]).
- **Fault tolerance**: **static stability** (pre-provision capacity to survive AZ loss without scaling; avoid control-plane dependencies during failure), cell-based architecture, bulkheads, graceful degradation, queues to absorb spikes.
- **Self-healing**: Auto Scaling group (ASG) health checks (ELB) replace instances, ECS/EKS reschedule tasks/pods, Lambda retries, Route 53/GA failover, RDS automatic failover, **ARC zonal autoshift**, EC2 auto recovery, automated remediation (EventBridge + SSM).
- **Exam triggers:** "survive loss of an AZ with no scaling actions needed" → **static stability (over-provision across 3 AZs)**.

### Ransomware and accidental deletion protection (skill 4.3.4) `[also: SCS]`

- **S3 Object Lock** (compliance mode Write Once, Read Many [WORM], legal holds) + versioning + Multi-Factor Authentication (MFA) Delete; **EBS snapshot lock** (lock snapshots in **governance** or **compliance** mode for a duration so they can't be deleted); **AWS Backup Vault Lock** (compliance mode immutable after grace period); **logically air-gapped vaults**; **Recycle Bin** rules (recover deleted snapshots/Amazon Machine Images [AMIs]); separate backup account with Service Control Policy (SCP) deny deletions; [least privilege](00-architecture-basics.md#least-privilege-abac-and-rbac); GuardDuty/Macie detection; **Elastic Disaster Recovery point-in-time** recovery.
- **Exam triggers:** "EBS snapshots must not be deletable for 30 days even by admins" → **EBS snapshot lock (compliance)**. "Immutable centralized backups" → **Vault Lock compliance + air-gapped vault**.

### Chaos engineering (skill 4.3.5)

- **Method**: define **steady state** (measurable normal: e.g., p99 latency < 300 ms, error rate < 0.1%), form a **hypothesis** ("if one AZ fails, steady state holds"), run **controlled experiments** with limited **blast radius** and **stop conditions**, observe, learn, fix, automate experiments in pipelines.
- **AWS Fault Injection Service**: **experiment templates** (actions: EC2 stop/terminate/Central Processing Unit [CPU] stress via SSM, ECS/EKS task/pod faults, network latency/packet loss/blackhole, API errors/throttling injection, RDS/Aurora failover, DynamoDB global table replication pause, AZ power interruption scenario, cross-Region connectivity scenario), **targets** by tags/resource IDs with percentage selection, **stop conditions** (CloudWatch alarms), Identity and Access Management (IAM) role, experiment reports, scenario library; safety levers.
- **Exam triggers:** "verify the system tolerates instance failures without customer impact, stopping automatically if errors rise" → **FIS template with stop condition alarms**.

---

## Gotchas and exam traps

- Discovery with **network dependency** data = Application Discovery Service **agents**.
- Rehost = **AWS Transform MGN** (formerly Application Migration Service); AI-assisted migration/modernization = **AWS Transform**.
- Heterogeneous DB = **Schema Conversion/SCT + DMS (full load + CDC)**; Babelfish for SQL Server apps on PostgreSQL.
- Huge data over slow links → **Snowball Edge** / **Data Transfer Terminal**; ongoing sync → **DataSync**.
- **Strangler fig** for incremental modernization.
- **Elastic Disaster Recovery** = continuous replication, low-cost staging, Point-In-Time Recovery (PITR), drills, failback.
- **Resilience Hub** = RTO/RPO assessment + recommendations; **ARC** = routing controls, readiness, zonal shift, Region switch.
- Global Accelerator failover avoids DNS caching.
- **EBS snapshot lock**, **Vault Lock**, **Object Lock** for ransomware; Recycle Bin for accidental deletes.
- FIS experiments need **stop conditions**; chaos needs a **steady-state hypothesis**.

## Quick-recall summary

- **Migrate**: Assess/Mobilize/Migrate; Discovery Service, Migration Hub, Migration Evaluator, AWS Transform; 7 Rs and waves; AWS Transform MGN rehost; DMS/SCT/Schema Conversion, DataSync, Snowball, Data Transfer Terminal; replatform targets; strangler fig/microservices; mainframe/.NET/database modernization (Transform, Blu Age, Babelfish).
- **DR**: strategy table, Elastic Disaster Recovery, Resilience Hub + SSM runbooks, multi-Region data replication + Route 53/Global Accelerator/ARC, DR testing, multi-cluster EKS/ECS.
- **Continuity**: AWS Backup org policies/air-gapped vaults/audit, FIS failover tests, static stability/self-healing, immutability (Object Lock, EBS snapshot lock, Vault Lock), chaos engineering method.
