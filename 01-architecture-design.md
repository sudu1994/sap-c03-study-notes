# Domain 1: Architecture Design and Implementation Built for the Cloud (25%)

> 🔰 New to a term? Concepts link to plain-English explanations in [the basics page](00-architecture-basics.md) on first mention, and every abbreviation is spelled out on first use and listed in the [glossary](00-abbreviations-glossary.md).

> **About 16 of the 65 scored questions. Tied for the biggest domain.**
>
> Tests whether you can design cloud-native applications (events, [stateless](00-architecture-basics.md#stateless-vs-stateful) services, serverless pipelines, durable workflows, containers, meshes, scaling, ingress, edge, real-time, multi-tenancy), integrate AI/ML (Bedrock, agents, [Retrieval-Augmented Generation [RAG]](00-architecture-basics.md#rag), SageMaker inference), design hybrid integration (connectivity, data sync, legacy integration, Domain Name System [DNS], hybrid compute), networks (multi-VPC, Internet Protocol [IP] planning, inspection, [Internet Protocol version 6 [IPv6]](00-architecture-basics.md#dual-stack-and-ipv6), global routing) and data/storage/database architectures.
>
> Tags like `[also: SAA]` mark material covered in another exam's notes. It is still covered in full here.

## Table of contents

- [Exam tasks and skills](#exam-tasks-and-skills)
- [Task 1.1: Cloud-native architectures](#task-11-cloud-native-architectures)
- [Task 1.2: AI and ML integration](#task-12-ai-and-ml-integration)
- [Task 1.3: Hybrid cloud integration](#task-13-hybrid-cloud-integration)
- [Task 1.4: Network architectures](#task-14-network-architectures)
- [Task 1.5: Data, storage and database architectures](#task-15-data-storage-and-database-architectures)
- [Gotchas and exam traps](#gotchas-and-exam-traps)
- [Quick-recall summary](#quick-recall-summary)

## Exam tasks and skills

> Summarized from the official Amazon Web Services (AWS) Certified Solutions Architect – Professional (SAP-C03) exam guide (in use from November 17, 2026). Exact wording: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

**Task 1.1 Design architectures built for the cloud**: 1.1.1 [event-driven](00-architecture-basics.md#event-driven-architecture) messaging ([idempotency](00-architecture-basics.md#idempotency), [ordering](00-architecture-basics.md#ordering), delivery: EventBridge, Simple Queue Service [SQS] FIFO/standard, Simple Notification Service [SNS], Kinesis partition keys) · 1.1.2 stateless apps with externalized state (DynamoDB, Simple Storage Service [S3], ElastiCache) · 1.1.3 serverless data pipelines (Kinesis, Glue, Athena, Lambda) · 1.1.4 durable multi-step workflows (Step Functions, [durable Lambda functions](00-architecture-basics.md#durable-execution)) · 1.1.5 cross-account/cross-Region event routing · 1.1.6 container [orchestration](00-architecture-basics.md#orchestration-vs-choreography) (Elastic Kubernetes Service [EKS], Elastic Container Service [ECS], Fargate) · 1.1.7 [service mesh](00-architecture-basics.md#microservices-and-service-mesh) (Virtual Private Cloud [VPC] Lattice, ECS Service Connect) · 1.1.8 Elastic Container Registry (ECR) scanning and lifecycle · 1.1.9 auto scaling for serverless/containers (Lambda concurrency, Horizontal Pod Autoscaler [HPA], Cluster Autoscaler, ECS service auto scaling, Application Auto Scaling) · 1.1.10 ingress patterns (Application Load Balancer [ALB], Network Load Balancer [NLB], AWS Load Balancer Controller, Application Programming Interface [API] Gateway) · 1.1.11 edge for latency (CloudFront Functions, Lambda@Edge) · 1.1.12 real-time WebSocket and pub/sub (API Gateway WebSocket) · 1.1.13 [multi-tenant](00-architecture-basics.md#multi-tenancy-and-tenant-isolation) isolation (silo/pool, Cognito tenant context, row-level security, tenant-specific encryption).

**Task 1.2 Integrate Artificial Intelligence (AI) and Machine Learning (ML)**: 1.2.1 generative AI integrations incl. multi-account (Bedrock) · 1.2.2 [agent architectures](00-architecture-basics.md#ai-agents) with tools (AgentCore, Knowledge Bases) · 1.2.3 ML inference (SageMaker AI endpoints) · 1.2.4 RAG ingestion and retrieval (Knowledge Bases with vector stores).

**Task 1.3 Hybrid integration**: 1.3.1 redundant hybrid connectivity (Direct Connect, Virtual Private Network [VPN], Transit Gateway) · 1.3.2 hybrid data sync (DataSync, Storage Gateway, Transfer Family) · 1.3.3 legacy modernization integration with transformations (API Gateway, Lambda, Amazon MQ) · 1.3.4 hybrid DNS (Resolver endpoints, private hosted zones, [split-horizon](00-architecture-basics.md#split-horizon-dns), conditional forwarding) · 1.3.5 hybrid compute (EKS Anywhere, ECS Anywhere, Outposts, Local Zones).

**Task 1.4 Networks**: 1.4.1 multi-VPC hybrid/multi-account connectivity (peering, PrivateLink) · 1.4.2 subnets, [IP Address Manager [IPAM]](00-architecture-basics.md#cidr-planning-and-ipam), segmentation · 1.4.3 network security (Network Firewall, Web Application Firewall [WAF], Gateway Load Balancer [GWLB], Security Groups [SGs], Network Access Control Lists [NACLs], Flow Logs) · 1.4.4 IPv6 and dual-stack migration · 1.4.5 global routing (Route 53 policies, Global Accelerator).

**Task 1.5 Data, storage, databases**: 1.5.1 [data lake](00-architecture-basics.md#data-lake-and-lakehouse)/lakehouse (S3, Lake Formation, Redshift Spectrum, Iceberg) · 1.5.2 real-time and batch analytics (Elastic MapReduce [EMR], Redshift, Managed Streaming for Apache Kafka [MSK], AppFlow) · 1.5.3 database selection · 1.5.4 database High Availability (HA) scaling (read replicas, Aurora Global Database, DynamoDB global tables, Multi-AZ) · 1.5.5 storage by access/performance (S3, Elastic Block Store [EBS], Elastic File System [EFS], FSx) · 1.5.6 [caching](00-architecture-basics.md#caching-patterns) (ElastiCache, DynamoDB Accelerator [DAX]) · 1.5.7 cataloging and cross-account data sharing (Glue Data Catalog, Lake Formation, Clean Rooms).

---

## Task 1.1: Cloud-native architectures

### Event-driven messaging design (skill 1.1.1) `[also: SAA, DVA]`

| Need | Choose | Notes |
|---|---|---|
| Buffer work, one consumer per message, unlimited throughput | **SQS standard** | [At-least-once](00-architecture-basics.md#delivery-guarantees), best-effort order → idempotent consumers; Dead-Letter Queue (DLQ); visibility timeout ≥ processing time |
| Strict order per entity, no duplicates | **SQS First-In, First-Out [FIFO]** (`MessageGroupId` per entity, dedup ID/content-based) | 300 Transactions Per Second (TPS) per API (3,000 batched); **high-throughput mode** scales per message group; parallelism = number of groups |
| Fan-out to many subscribers | **SNS** (+ SQS per consumer); **SNS FIFO** → SQS FIFO for ordered fan-out | Filter policies; DLQ per subscription |
| Content-based routing, AWS/SaaS events, cross-account buses, replay | **EventBridge** | At-least-once, no ordering; archive/replay; schema registry; Pipes |
| Ordered replayable streams, many consumers, high throughput | **Kinesis Data Streams** (partition key → shard) / **MSK** (key → partition) | Retention for replay; enhanced fan-out; checkpointing |
| Durable workflows with state | **Step Functions** | Retries, [compensation](00-architecture-basics.md#saga-and-compensation), human approval |

- **Idempotency**: idempotency keys (order ID) with DynamoDB conditional writes; SQS FIFO dedup (5-min window); Step Functions Standard exactly-once per execution name; Lambda Powertools idempotency.
- **Delivery guarantees in practice**: assume duplicates and out-of-order delivery unless FIFO/partitioned; design consumers to reorder by sequence numbers/timestamps if needed.
- **Poison messages**: Dead-Letter Queues (DLQs) with redrive, Lambda partial batch responses, bisect on stream errors.
- **Exam triggers:** "process payments in order per account, no duplicates, high volume" → **SQS FIFO with message group per account (high-throughput mode)** or **Kinesis with account partition key + idempotency**. "Route events by attributes to different teams' accounts" → **EventBridge rules + cross-account buses**.

### Stateless applications and externalized state (skill 1.1.2) `[also: SAA]`

- Move sessions, carts, user state and files out of instances/containers: **DynamoDB** (durable key-value, Time To Live [TTL] for sessions, global tables for multi-Region), **ElastiCache (Valkey/Redis OSS)** (sub-ms session store, leaderboards; replicas/Multi-AZ; Global Datastore), **S3** (files, large objects; presigned URLs), **EFS** for shared files when unavoidable; JSON Web Token (JWT) tokens to carry identity statelessly.
- Benefits: horizontal scaling, spot/serverless friendliness, zero-downtime deployments, cross-AZ/Region failover.
- **Exam triggers:** "users lose sessions when instances scale in" → **externalize sessions (ElastiCache/DynamoDB)** instead of sticky sessions.

### Serverless data processing pipelines (skill 1.1.3) `[also: DEA]`

- **Ingest**: Kinesis Data Streams (on-demand), Data Firehose (buffer, transform, Parquet conversion, dynamic partitioning, Iceberg delivery), API Gateway → Kinesis/SQS, S3 uploads, EventBridge, MSK Serverless, AppFlow (SaaS).
- **Process**: Lambda (event source mappings, tumbling windows), **Managed Service for Apache Flink** (stateful streaming), **Glue** (serverless Spark Extract, Transform, Load [ETL], streaming ETL, Data Quality, crawlers), **EMR Serverless**, Step Functions Distributed Map (massively parallel S3 processing).
- **Store/query**: S3 (Parquet/Iceberg, partitioned), **Athena** (serverless Structured Query Language [SQL]; CREATE TABLE AS SELECT [CTAS]; federated query), Redshift Serverless, OpenSearch Serverless, DynamoDB.
- **Exam triggers:** "clickstream to S3 as Parquet, queried with SQL, no servers" → **Kinesis/Firehose → S3 (Parquet) → Glue Catalog → Athena**. "Process millions of S3 objects in parallel" → **Step Functions Distributed Map**.

### Durable multi-step workflows (skill 1.1.4) `[also: DVA]`

- **AWS Step Functions**: **Standard** (exactly-once, up to 1 year, auditable history; long-running orders, approvals) vs **Express** (at-least-once, up to 5 min, high volume, cheap; event processing); Retry/Catch, Parallel, Map/**Distributed Map**, **`.waitForTaskToken`** callbacks (human approval/external systems), `.sync` job integration, 200+ Software Development Kit (SDK) integrations, **redrive** failed executions from the failure point, saga compensation.
- **Lambda durable functions**: write multi-step workflows **in Lambda code** with automatic **checkpointing** of completed steps; functions can **wait/suspend** (for time or external callbacks) without paying for idle compute and **resume** after failures from the last checkpoint; suits developers who prefer code over state machine definitions.
- **Choosing**: visual/auditable orchestration across many services, human approval, low-code → **Step Functions**; code-first workflow logic inside Lambda → **durable functions**; high-volume short event flows → **Express**.
- **Exam triggers:** "order process with payment, inventory, shipping, compensation on failure, auditable history" → **Step Functions Standard (saga)**. "Workflow waits days for manager approval" → **task token** (or durable function wait). "Restart a failed 10-hour workflow from the failed step" → **redrive**.

### Cross-account and cross-Region event routing (skill 1.1.5)

- **EventBridge**: rules can target an **event bus in another account or Region** (receiving bus **resource policy** allows the source account/org via `aws:PrincipalOrgID`; Identity and Access Management [IAM] role for cross-Region/cross-account targets); central **event bus in a [hub](00-architecture-basics.md#hub-and-spoke) account** aggregating events from workload accounts; **global endpoints** (active/passive Regions with automatic failover based on Route 53 health checks, with event replication) for Regional resilience; archives/replay.
- **SNS → SQS cross-account** (topic policy + queue policy), **SQS cross-account** access policies, **Kinesis/Firehose** cross-account producers, **CloudWatch Logs** cross-account destinations, **S3 events → EventBridge** forwarding.
- **Exam triggers:** "send security events from 100 accounts to a central account" → **EventBridge cross-account bus with org-wide policy**. "Event ingestion must survive a Regional outage" → **EventBridge global endpoints**.

### Container orchestration for microservices (skill 1.1.6) `[also: SAA, DOP]`

| | **Amazon ECS** | **Amazon EKS** |
|---|---|---|
| Model | AWS-native orchestrator, simpler | Managed Kubernetes control plane, portable, ecosystem |
| Compute | **Fargate**, Elastic Compute Cloud (EC2) capacity providers, ECS Managed Instances, ECS Anywhere | Managed node groups, Karpenter, **EKS Auto Mode**, Fargate profiles, EKS Anywhere, Hybrid Nodes |
| Identity | Task roles | **EKS Pod Identity**/IAM Roles for Service Accounts (IRSA) |
| Networking | `awsvpc` Elastic Network Interface (ENI) per task, Service Connect | VPC CNI (pod IP addresses [IPs] from VPC; prefix delegation), Load Balancer Controller |
| Choose when | Simplicity, AWS-only, smaller teams | Kubernetes skills/tooling, multi-cloud/hybrid portability, complex scheduling |

- **Fargate**: serverless containers (no nodes), per-task billing, Fargate [Spot](00-architecture-basics.md#pricing-levers) for interruptible tasks; limits on Graphics Processing Units (GPUs)/daemonsets (use EC2 for those).
- **Exam triggers:** "existing Kubernetes manifests and Helm charts" → **EKS**. "Least ops for containers, no K8s expertise" → **ECS on Fargate**.

### Service mesh and service-to-service communication (skill 1.1.7)

- **Amazon VPC Lattice**: application networking across **Virtual Private Clouds (VPCs) and accounts** without peering/TGW: **service networks** (shared via RAM), **services** (targets: instances, IPs, Lambda, ALB, EKS pods, ECS tasks), **listeners/rules** (path/header routing, weighted targets), **auth policies** (IAM SigV4-based, zero-trust per request), **resource gateways/configurations** for Transmission Control Protocol (TCP) resources (databases), access logs and metrics. Works with overlapping Classless Inter-Domain Routing ranges (CIDRs).
- **Amazon ECS Service Connect**: ECS-native service discovery + proxy (Envoy) for service-to-service calls within namespaces (Cloud Map), retries/timeouts, traffic metrics in CloudWatch, Transport Layer Security (TLS) with Private Certificate Authority (CA).
- **Others**: Istio/Linkerd on EKS for advanced mesh, **App Mesh** (being retired; migrate to Service Connect or Lattice), Cloud Map service discovery.
- **Exam triggers:** "microservices in many accounts/VPCs need secure Hypertext Transfer Protocol (HTTP) connectivity with IAM auth, no network plumbing" → **VPC Lattice**. "ECS services need discovery, retries and metrics with minimal config" → **Service Connect**.

### Container image management (skill 1.1.8) `[also: SCS]`

- **Amazon ECR**: **basic scanning** (on push) or **enhanced scanning** (Amazon Inspector, continuous, Operating System [OS] + language packages), **lifecycle policies** (expire untagged/old images by count/age), **tag immutability**, **replication** (cross-Region/account), **pull-through cache** (public registries), repository policies (cross-account pull), Key Management Service (KMS) encryption, image signing (AWS Signer/Notation) with admission verification, **registry policies**.
- **Exam triggers:** "continuously detect new Common Vulnerabilities and Exposures entries (CVEs) in already-pushed images" → **enhanced scanning**. "Control image storage growth" → **lifecycle policies**.

### Auto scaling for serverless and containers (skill 1.1.9) `[also: DVA, SOA]`

- **Lambda**: concurrency scales automatically (1,000 per 10 s per function); **reserved concurrency** (cap/guarantee), **provisioned concurrency** (no cold starts; scale it with **Application Auto Scaling** target tracking or schedules), SQS ESM maximum concurrency.
- **ECS**: **service auto scaling** (Application Auto Scaling target tracking on CPU/memory/ALB requests per target, step, scheduled), **capacity providers + cluster auto scaling** (scale EC2 Auto Scaling groups [ASGs] to fit tasks), Fargate needs no node scaling.
- **EKS**: **Horizontal Pod Autoscaler** (pods by CPU/memory/custom metrics), **Vertical Pod Autoscaler**, **Cluster Autoscaler** (scale node groups when pods pending) or **Karpenter** (fast, right-sized node provisioning, consolidation, Spot), **Kubernetes Event-Driven Autoscaling [KEDA]** (event-driven scaling on queue depth), EKS Auto Mode (managed).
- **Application Auto Scaling**: scaling for DynamoDB, Aurora replicas, ECS, Lambda provisioned concurrency, SageMaker endpoints, Spot Fleet, EMR, MSK storage, Comprehend, ElastiCache.
- **Exam triggers:** "EKS nodes provision slowly/inefficiently for varied pod sizes" → **Karpenter**. "Scale consumers on SQS backlog in Kubernetes" → **KEDA**. "Pre-warm Lambda for daily peak" → **scheduled provisioned concurrency**.

### Ingress patterns (skill 1.1.10) `[also: SAA]`

| Ingress | Use |
|---|---|
| **ALB** | HTTP/Hypertext Transfer Protocol Secure (HTTPS)/gRPC, path/host/header routing, Lambda/IP/container targets, OpenID Connect (OIDC)/Cognito auth, WAF |
| **NLB** | TCP/User Datagram Protocol (UDP)/TLS, static/Elastic IPs, millions rps, client IP preservation, PrivateLink provider |
| **AWS Load Balancer Controller** (EKS) | Kubernetes `Ingress` → ALB, `Service type LoadBalancer` → NLB; **IP mode** targets pods directly; **IngressGroups** share one ALB across many ingresses (cost) |
| **API Gateway** | Representational State Transfer [REST] (usage plans, caching, transformations, WAF, private Application Programming Interfaces [APIs]), HTTP API (cheap JWT auth), WebSocket; throttling; Lambda/HTTP/AWS integrations; **VPC Link** to private ALB/NLB |
| **CloudFront** | Global edge ingress, caching, WAF/Shield, VPC origins |
| **Global Accelerator** | Static [anycast](00-architecture-basics.md#anycast) IPs, TCP/UDP, multi-Region failover |
| **VPC Lattice** | East-west service ingress across VPCs |

- **Resource optimization**: consolidate many services behind one ALB (rules) or IngressGroup; HTTP API instead of REST when features unnecessary; NLB for raw throughput; API Gateway caching; Lambda function URLs for simple single-function endpoints.
- **Exam triggers:** "per-customer API keys, [quotas](00-architecture-basics.md#service-quotas-and-capacity-planning) and request validation" → **API Gateway REST**. "100 Kubernetes services, minimize load balancers" → **ALB IngressGroup**. "Static IPs whitelisted by partners in front of ALB" → **Global Accelerator** (or NLB → ALB target).

### Edge architectures for latency (skill 1.1.11) `[also: SAA]`

| | **CloudFront Functions** | **Lambda@Edge** |
|---|---|---|
| Runs at | 600+ edge locations | Regional edge caches |
| Events | Viewer request/response | Viewer + **origin** request/response |
| Runtime | JavaScript, sub-ms, ≤ 10 KB code, no network/file access | Node.js/Python, up to 5 s (viewer) / 30 s (origin), network access, more memory |
| Use | Header manipulation, Uniform Resource Locator (URL) rewrites/redirects, cache key normalization, simple token validation (with **KeyValueStore** lookups) | Auth with external calls, dynamic origin selection, content generation, image transformation, A/B with complex logic |
| Cost | Cheapest | Higher |

- Also: CloudFront caching policies, Origin Shield, **Local Zones/Wavelength** for compute near users, Global Accelerator, multi-Region active-active with latency routing.
- **Exam triggers:** "rewrite URLs and add security headers at lowest latency/cost" → **CloudFront Functions**. "Choose origin based on a call to a user service" → **Lambda@Edge (origin request)**.

### Real-time WebSocket and pub/sub (skill 1.1.12) `[also: DVA]`

- **API Gateway WebSocket APIs**: persistent connections; routes (`$connect` for auth/registration, `$disconnect`, custom by `routeSelectionExpression`, `$default`); store **connection IDs** in DynamoDB; backend pushes via the **`@connections` management API** (`PostToConnection`); fan-out by iterating connections (or through SNS/EventBridge → Lambda); idle timeout 10 min, max connection 2 h (clients reconnect).
- **AWS AppSync** GraphQL subscriptions / **AppSync Events** (managed serverless WebSocket pub/sub channels) and **AWS IoT Core** (Message Queuing Telemetry Transport [MQTT] over WebSockets for massive fan-out) are alternatives.
- **Exam triggers:** "chat app pushing messages to connected browsers" → **API Gateway WebSocket + DynamoDB connections + Lambda**. "Live dashboard updates to millions of clients" → AppSync/IoT Core pub/sub.

### Multi-tenant architectures and isolation (skill 1.1.13)

| Model | Implementation | Trade-off |
|---|---|---|
| **Silo** (per tenant) | Account per tenant, VPC per tenant, database/table per tenant, dedicated stacks | Strongest isolation, simple per-tenant cost/compliance; highest cost and ops |
| **Pool** (shared) | Shared tables with **tenant ID partition keys**, shared compute | Cheapest, efficient; needs strong logical isolation, noisy-neighbor controls |
| **Bridge/hybrid** | Pool most tiers, silo premium tenants/data | Balanced |

- **Isolation mechanisms**: **Cognito** custom attribute/claim `tenant_id` (pre-token generation trigger) propagated in JSON Web Tokens (JWTs); **[Attribute-Based Access Control [ABAC]](00-architecture-basics.md#least-privilege-abac-and-rbac) IAM policies** with session tags `tenant` and conditions like `dynamodb:LeadingKeys` = `${aws:PrincipalTag/tenant}` or S3 prefixes; **token vending machine** (assume role with tenant-scoped session policy); **row-level security** (PostgreSQL RLS policies on `tenant_id`, Redshift RLS, Lake Formation row filters); **tenant-specific KMS keys** (per-tenant CMKs; encryption context with tenant ID); per-tenant throttling (API Gateway usage plans), quotas and metering (cost per tenant via tags/metrics); tenant-aware routing; separate cells.
- **Exam triggers:** "SaaS with strict isolation for regulated tenants and cost efficiency for others" → **bridge model** (silo premium, pool others). "Ensure tenants can only read their own DynamoDB items" → **ABAC with LeadingKeys + tenant claims**. "Each tenant's data encrypted with its own key" → **per-tenant KMS keys**.

---

## Task 1.2: AI and ML integration

### Generative AI integration and multi-account patterns (skill 1.2.1) `[also: AIP]`

- **Amazon Bedrock** integration: `Converse`/`ConverseStream` (unified, tool use), `InvokeModel`, **inference profiles** (cross-Region, and **application inference profiles** for cost/usage tagging per team/app), **[Provisioned Throughput](00-architecture-basics.md#foundation-models-and-inference)**, **batch inference**, **prompt caching**, **Intelligent Prompt Routing**, **[Guardrails](00-architecture-basics.md#guardrails)**, **Prompt Management**, **Flows**, **Knowledge Bases**, Agents, model evaluation; PrivateLink endpoints; invocation logging.
- **Multi-account deployment patterns**:
  - **Centralized AI platform account**: a shared "GenAI gateway" (API Gateway + Lambda or a proxy on ECS) in a platform account that calls Bedrock; workload accounts call the gateway (PrivateLink/VPC Lattice), giving central guardrails, logging, quotas, cost attribution, model allow-lists.
  - **Decentralized**: each workload account calls Bedrock directly with org-level governance: **Service Control Policies (SCPs)** allowing only approved model Amazon Resource Names (ARNs)/Regions, required **guardrail** condition keys, **application inference profiles** per team, centralized **invocation logs** (to a log archive), Bedrock quotas per account.
  - **Cross-account access**: roles in the AI account assumed by workloads; RAM-shared resources where supported; Organizations-wide **AI services opt-out** policy for other AI services.
- **Exam triggers:** "50 teams use Bedrock; enforce approved models, guardrails and per-team [chargeback](00-architecture-basics.md#unit-economics-showback-and-chargeback) with least ops" → **Service Control Policy (SCP)/IAM model allow-list + guardrail enforcement + application inference profiles** (or central gateway account). "Avoid throttling at peak" → **cross-Region inference profiles / Provisioned Throughput**.

### AI agent architectures with tools (skill 1.2.2) `[also: AIP]`

- **Amazon Bedrock AgentCore** (framework-agnostic agent platform): **Runtime** (serverless session-isolated hosting, long-running), **Gateway** (APIs/Lambda/OpenAPI/Smithy → Model Context Protocol [MCP] tools, semantic tool search), **Identity** (inbound auth, outbound OAuth/API-key vault for tools on behalf of users), **Memory** (short/long-term), **Code Interpreter**, **Browser**, **Observability** ([OpenTelemetry](00-architecture-basics.md#observability) → CloudWatch), **Policy** controls on tool use; supports **MCP** and **Agent-to-Agent protocol (A2A)** protocols.
- **Amazon Bedrock Agents** (managed agent definition): action groups (Lambda/return of control), **Knowledge Bases**, memory, guardrails, user confirmation, **multi-agent collaboration**, versions/aliases.
- **Architecture elements**: tools as Lambda/APIs in VPCs (via Gateway/PrivateLink), knowledge via Knowledge Bases, state via AgentCore Memory/DynamoDB, orchestration of long tasks via Step Functions, human approvals (task tokens/return of control), guardrails, per-tool least-privilege roles, observability.
- **Exam triggers:** "deploy a LangGraph agent that calls internal APIs and SaaS on behalf of users with Open Authorization (OAuth)" → **AgentCore Runtime + Gateway + Identity**. "Agent must answer from company docs and update tickets" → **Knowledge Base + action group/Gateway tool**.

### ML inference architectures (skill 1.2.3) `[also: MLA]`

| Pattern | SageMaker AI option |
|---|---|
| Low-latency steady traffic | **Real-time endpoint** (auto scaling, multi-AZ ≥ 2 instances) |
| Intermittent traffic | **Serverless inference** (Central Processing Unit [CPU], cold starts) |
| Large payloads/long jobs, scale to zero | **Asynchronous inference** (S3 in/out, SNS) |
| Offline scoring | **Batch transform** |
| Many models, sporadic | **Multi-model endpoints**; **inference components** for FMs with per-model scaling (to zero) |
| Pre/post-processing | **Inference pipelines** |
| Safe rollout | **Deployment guardrails** ([blue/green](00-architecture-basics.md#deployment-strategies) canary/linear, rolling), **shadow tests**, production variants (A/B) |

- Networking: VPC config, **network isolation**, private `sagemaker.runtime` endpoints; front with API Gateway/Lambda for auth and throttling; Model Monitor for [drift](00-architecture-basics.md#model-monitoring); Inferentia/Graviton for cost.
- **Exam triggers:** "thousands of per-customer models" → **Multi-Model Endpoint (MME)**. "Video analysis requests take 10 minutes" → **async inference**.

### RAG architectures (skill 1.2.4) `[also: AIP, MLA]`

- **Ingestion**: sources (S3, Confluence, SharePoint, Salesforce, web crawler, custom), **parsing** (default, FM-based, Bedrock Data Automation for complex docs), **chunking** (fixed + overlap, hierarchical, semantic, custom Lambda), **embeddings** (Titan v2, Cohere, multimodal), **vector store** (OpenSearch Serverless/managed, Aurora PostgreSQL pgvector, **S3 Vectors**, Neptune Analytics for GraphRAG, MongoDB Atlas, Pinecone), **metadata** for filtering, sync via ingestion jobs (scheduled/event-driven), **structured data** sources (Redshift text-to-SQL).
- **Retrieval**: vector or **hybrid** search, **metadata filters** (tenant/Access Control List [ACL]), **reranking**, **query decomposition**, top-k tuning, citations; `Retrieve` vs `RetrieveAndGenerate`; guardrails with **contextual grounding checks**.
- **Design considerations**: data freshness, access control per user (filters, separate KBs per tenant), cost (vector storage, embeddings), latency, multi-Region (replicate S3 sources and KBs), evaluation (RAG evaluation jobs).
- **Exam triggers:** "employees must only retrieve documents they're entitled to" → **metadata filtering by user groups** (or per-tenant KBs). "Lowest-cost vector store for billions of chunks" → **S3 Vectors**. "Relationship-heavy questions" → **GraphRAG (Neptune Analytics)**.

---

## Task 1.3: Hybrid cloud integration

### Redundant hybrid connectivity (skill 1.3.1) `[also: ANS]`

- **Direct Connect resiliency models** (AWS Resiliency Toolkit): **maximum resiliency** (separate connections terminating on **separate devices in two Direct Connect [DX] locations**, i.e., 4 connections) for critical workloads; **high resiliency** (one connection at each of **two locations**); **development/test** (two connections at one location or one + VPN).
- **Building blocks**: **Direct Connect gateway** (attach VGWs/TGWs across Regions and accounts), **transit virtual interfaces (VIFs)** to **Transit Gateway**, private VIFs, public VIFs, **LAGs**, **SiteLink** (site-to-site over the AWS backbone), **Media Access Control Security (MACsec)** encryption or **private IP VPN over DX**.
- **VPN as backup**: Site-to-Site VPN to Transit Gateway [TGW] (Equal-Cost Multi-Path [ECMP] for bandwidth, accelerated VPN) with [Border Gateway Protocol [BGP]](00-architecture-basics.md#bgp-asn-and-routing-preference); DX routes preferred (BGP: longest prefix/AS-path; AWS prefers DX over VPN for same prefixes).
- **Transit Gateway**: central hub; route tables for segmentation; inter-Region peering; **Cloud WAN** for global policy-based networks with segments.
- **Failover testing**: DX failover testing feature (bring down BGP sessions), Route 53/health checks for app-level.
- **Exam triggers:** "critical workload needs maximum DX resiliency" → **two locations, two devices each (4 connections)**. "Cost-effective DX backup" → **Site-to-Site VPN backup over TGW**. "Connect 30 VPCs in 3 Regions to on-prem over DX" → **DX gateway + transit VIFs + TGWs (inter-Region peering)** or **Cloud WAN**.

### Hybrid data synchronization (skill 1.3.2) `[also: SAA, DEA]`

| Need | Service |
|---|---|
| Online bulk/scheduled transfer and sync (Network File System [NFS]/Server Message Block [SMB]/Hadoop Distributed File System [HDFS]/object/other clouds ↔ S3/EFS/FSx), verification, bandwidth throttling | **AWS DataSync** (agent, enhanced mode for large datasets) |
| On-prem apps keep using NFS/SMB/Internet Small Computer Systems Interface (iSCSI)/VTL with cloud-backed storage and local cache | **AWS Storage Gateway** (S3 File, Volume, Tape) |
| Partner/legacy file exchange via SFTP/File Transfer Protocol Secure (FTPS)/File Transfer Protocol (FTP)/Applicability Statement 2 (AS2) into S3/EFS, managed workflows, SSH File Transfer Protocol (SFTP) connectors | **AWS Transfer Family** |
| Offline/huge volumes or no connectivity | **Snowball Edge**, **AWS Data Transfer Terminal** (physical locations where you bring storage devices to upload at high speed to AWS) |
| Database Change Data Capture (CDC) | **Database Migration Service (DMS)** |
| Windows file shares in AWS | **FSx for Windows** (+ Distributed File System [DFS] replication), FSx for NetApp ONTAP (SnapMirror from on-prem NetApp) |

- **Exam triggers:** "nightly sync of on-prem NAS to S3 with integrity checks" → **DataSync scheduled task**. "Branch offices need local file access with central S3 storage" → **S3 File Gateway**. "Replicate on-prem NetApp volumes" → **FSx for ONTAP SnapMirror**.

### Legacy integration with transformations (skill 1.3.3)

- **Amazon API Gateway** as a façade in front of legacy systems: request/response **mapping templates** (VTL) to convert formats (e.g., JavaScript Object Notation [JSON] ↔ XML/SOAP), validation, auth, throttling, caching, **VPC Link** to private on-prem-connected Network Load Balancers (NLBs); enables **[strangler fig](00-architecture-basics.md#strangler-fig-pattern)** routing (new paths to new services, rest to legacy).
- **AWS Lambda** as transformation/integration glue (format conversion, protocol adaptation, enrichment), triggered by API Gateway, SQS, EventBridge.
- **Amazon MQ** (ActiveMQ/RabbitMQ) to integrate apps using **Java Message Service (JMS), Advanced Message Queuing Protocol (AMQP), MQTT, Simple Text Oriented Messaging Protocol (STOMP), OpenWire** without rewriting; bridge to SQS/SNS/EventBridge via Lambda or Pipes for modernization; network of brokers to on-prem brokers.
- **Others**: EventBridge Pipes (source → filter → enrich → target), Step Functions for orchestration, AppFlow for SaaS, Transfer Family for file-based integrations, DMS for data sync.
- **Exam triggers:** "expose a SOAP mainframe service as REST JSON without changing it" → **API Gateway with mapping templates (+ Lambda)**. "Migrate apps using JMS brokers quickly" → **Amazon MQ**.

### Hybrid DNS (skill 1.3.4) `[also: ANS]`

- **Route 53 Resolver endpoints**: **inbound** (on-prem DNS forwards queries for AWS private zones to these ENI IPs) and **outbound** + **forwarding rules** (VPCs send queries for `corp.example.com` to on-prem DNS); share rules via **RAM**; centralize endpoints in a shared-services VPC; **Route 53 Profiles** to apply DNS configuration to many VPCs/accounts.
- **Private hosted zones** associated with VPCs (cross-account associations), **split-horizon** (public + private zones with same name), **conditional forwarding** on-prem for AWS domains (including `*.vpce.amazonaws.com`/service endpoints when using interface endpoints privately).
- **Resolver DNS Firewall** for filtering; **query logging**; Domain Name System Security Extensions (DNSSEC) validation.
- **Exam triggers:** "on-prem must resolve AWS private hosted zone names" → **inbound endpoint + conditional forwarders**. "Hundreds of VPCs must resolve on-prem names" → **outbound endpoint in shared VPC + rules shared via RAM** (or Profiles).

### Hybrid compute (skill 1.3.5) `[also: SAA]`

| Option | Use |
|---|---|
| **AWS Outposts** (racks/servers) | AWS infrastructure on-prem: low latency to local systems, local data processing/residency; EC2, EBS, S3 on Outposts, ECS/EKS, Relational Database Service (RDS) on Outposts; managed by AWS; needs connectivity to parent Region |
| **AWS Local Zones** | AWS compute in metro areas for single-digit-ms latency to end users (media, gaming, VDI); subset of services |
| **Amazon EKS Anywhere** | Run EKS-compatible Kubernetes on your own infrastructure (VMware, bare metal), self-managed with AWS support |
| **Amazon ECS Anywhere** | Register on-prem servers in ECS clusters (control plane in AWS) |
| **EKS Hybrid Nodes** | On-prem nodes joined to a cloud EKS control plane |
| **Wavelength** | 5G edge |
| **VMware Cloud on AWS** | Lift-and-shift vSphere |

- **Exam triggers:** "data must stay on-prem for regulation but use AWS APIs/services locally" → **Outposts**. "Run containers on factory servers managed from AWS" → **ECS Anywhere/EKS Hybrid Nodes**. "Ultra-low latency for users in a city" → **Local Zone**.

---

## Task 1.4: Network architectures

### Multi-VPC and multi-account connectivity (skill 1.4.1) `[also: ANS, SAA]`

| Option | Characteristics | Use |
|---|---|---|
| **VPC peering** | 1:1, non-transitive, no overlapping CIDRs, no per-GB processing charge, cross-account/Region | Few VPCs, high bandwidth, low cost |
| **Transit Gateway** | Hub, [transitive](00-architecture-basics.md#transitive-routing), route tables, inter-Region peering, VPN/DX attachments, per-GB fee | Many VPCs + hybrid, segmentation |
| **AWS Cloud WAN** | Global network with **core network policy** (segments, attachment policies), built on TGW concepts, managed multi-Region | Global enterprises, policy-driven |
| **AWS PrivateLink** | Expose one service via NLB/GWLB endpoint service; consumers use interface endpoints; overlapping CIDRs OK; one-way | SaaS/provider-consumer, cross-account service sharing |
| **VPC Lattice** | Service-level connectivity with auth policies, cross-VPC/account | Microservices |
| **VPC sharing (RAM)** | Shared subnets from a central network account | Fewer VPCs, centralized network ops |

- **Exam triggers:** "connect 500 VPCs and on-prem with segmentation" → **TGW (or Cloud WAN)**. "Expose an internal service to other teams' VPCs with overlapping CIDRs" → **PrivateLink**. "Two VPCs, heavy traffic, lowest cost" → **peering**.

### VPC design, IPAM and segmentation (skill 1.4.2) `[also: ANS]`

- **Subnet strategy**: per Availability Zone [AZ] (≥ 3 Availability Zones [AZs]): public (ALB/NAT), private app, private data/isolated, TGW attachment subnets (small /28), firewall subnets; size for growth (EKS pods consume IPs; Lambda/Elastic Network Interfaces [ENIs]).
- **Amazon VPC IPAM**: **pools** per Region/environment, allocation rules, automatic Classless Inter-Domain Routing (CIDR) assignment to new VPCs, overlap detection, utilization monitoring, public IP insights, Bring Your Own IP (BYOIP) management; integrate with Organizations.
- **Segmentation**: environment and data-classification boundaries via separate VPCs/accounts, TGW route tables, security groups, NACLs, isolated subnets with VPC endpoints only.
- **Exam triggers:** "prevent overlapping CIDRs across 300 accounts" → **IPAM pools with allocation rules**.

### Network security architectures (skill 1.4.3) `[also: SCS]`

- **Layers**: edge (CloudFront + **WAF** + Shield), ingress VPC with **Network Firewall** or **Gateway Load Balancer** + third-party appliances, **centralized egress** (Network Address Translation [NAT] + Network Firewall domain filtering in an egress VPC via TGW), **[east-west](00-architecture-basics.md#north-south-vs-east-west-traffic) inspection** (inspection VPC with TGW **appliance mode**), security groups (micro-segmentation), NACLs (subnet guardrails), **VPC Flow Logs** (visibility), DNS Firewall.
- **Exam triggers:** "inspect all traffic between VPCs and to the internet with a managed Intrusion Prevention System (IPS)" → **centralized inspection VPC with Network Firewall + TGW appliance mode**. "Use existing Palo Alto appliances" → **GWLB**.

### IPv6 adoption and dual stack (skill 1.4.4) `[also: ANS]`

- **Strategy**: enable **dual stack** VPCs/subnets (Amazon-provided /56, or BYOIPv6 via IPAM), update route tables (`::/0` → Internet Gateway [IGW] for public, **egress-only IGW** for private outbound), security groups/NACLs for IPv6 rules, dual-stack ALB/NLB/CloudFront/API Gateway endpoints, Route 53 **AAAA** records, application readiness (libraries, logging of IPv6 addresses).
- **IPv6-only** subnets for new workloads (no Internet Protocol version 4 [IPv4] exhaustion, no public IPv4 charges) with **Network Address Translation IPv6-to-IPv4 (NAT64) + DNS IPv6-to-IPv4 synthesis [DNS64]** (Route 53 Resolver DNS64 synthesizes IPv6 addresses; NAT gateway translates to IPv4) to reach IPv4-only services.
- **Benefits**: avoids IPv4 exhaustion (EKS pods), reduces public IPv4 costs, simplifies overlapping-range problems.
- **Exam triggers:** "EKS clusters running out of IPv4 addresses" → **IPv6 EKS clusters**. "IPv6-only workloads must call IPv4 APIs" → **DNS64 + NAT64**.

### Global traffic routing (skill 1.4.5) `[also: ANS, SAA]`

- **Route 53 routing policies**: latency, geolocation, geoproximity (bias), weighted, failover, multivalue, IP-based; **health checks** and calculated checks; **Application Recovery Controller** routing controls for reliable failover.
- **Global Accelerator**: anycast static IPs, endpoint groups per Region with **traffic dials** and weights, fast health-based failover (no DNS caching), TCP/UDP, client affinity.
- **CloudFront** for HTTP(S) caching/acceleration with origin failover.
- **Exam triggers:** "fail over between Regions within seconds regardless of DNS caching" → **Global Accelerator**. "Route users to nearest healthy Region for a web app" → **Route 53 latency + health checks** (or Global Accelerator). "Shift 10% of traffic to a new Region" → **weighted records / traffic dials**.

---

## Task 1.5: Data, storage and database architectures

### Data lakes and lakehouses (skill 1.5.1) `[also: DEA]`

- **Amazon S3** storage zones (raw/curated/consumption), **Apache Iceberg** tables (Atomicity, Consistency, Isolation, Durability [ACID], schema/partition evolution, time travel; **S3 Tables** with automatic compaction/maintenance), **Glue Data Catalog**, **Lake Formation** (fine-grained table/column/row/cell permissions, LF-Tags, cross-account sharing), **Athena**, **Redshift Spectrum** (query S3 from Redshift), EMR/Glue for processing, **SageMaker Lakehouse/Unified Studio** for unified access.
- **Exam triggers:** "update/delete records in the S3 data lake (GDPR) with ACID" → **Iceberg**. "Column-level permissions across Athena and Redshift Spectrum" → **Lake Formation**.

### Real-time and batch analytics (skill 1.5.2) `[also: DEA]`

| Need | Service |
|---|---|
| Kafka streaming platform | **Amazon MSK** (provisioned/Serverless, MSK Connect) |
| Native streaming | Kinesis Data Streams, Firehose, Managed Flink |
| Large-scale Spark/Hadoop batch | **Amazon EMR** (on EC2 with Spot task nodes, Serverless, on EKS) |
| Data warehouse | **Amazon Redshift** (RA3, Serverless, streaming ingestion from Kinesis Data Streams [KDS]/MSK, zero-ETL from Aurora/RDS/DynamoDB, data sharing, concurrency scaling) |
| SaaS ingestion | **Amazon AppFlow** |
| Business Intelligence (BI) | Amazon QuickSight (Quick Suite) |

### Database selection (skill 1.5.3) `[also: SAA]`

| Access pattern | Database |
|---|---|
| Relational, joins, transactions | **RDS** / **Aurora** (MySQL/PostgreSQL compatible, 15 replicas, Serverless v2, Global Database, I/O-Optimized, Limitless for [sharded](00-architecture-basics.md#shardingpartitioning) PostgreSQL), **Aurora DSQL** (serverless distributed SQL, active-active multi-Region) |
| Key-value at any scale, single-digit ms | **DynamoDB** (on-demand/provisioned, global tables, DAX, Streams, TTL) |
| Durable in-memory primary DB | **MemoryDB** |
| Cache | **ElastiCache** |
| Document (MongoDB) | **DocumentDB** |
| Graph | **Neptune** |
| Wide-column (Cassandra) | **Keyspaces** |
| Time series | **Timestream** |
| Analytics | **Redshift** |

- **Exam triggers:** "global app needs multi-Region writes with [strong consistency](00-architecture-basics.md#consistency-models) for relational data" → **Aurora DSQL**. "Multi-Region active-active key-value" → **DynamoDB global tables** (multi-Region strong consistency option available).

### Database HA and scaling (skill 1.5.4) `[also: SAA]`

- **RDS Multi-AZ** (instance: sync standby; **DB cluster**: 2 readable standbys, < 35 s failover), **read replicas** (cross-Region, promotable), **RDS Proxy**.
- **Aurora**: 6 copies/3 AZs, replicas with failover tiers, **Aurora Global Database** (< 1 s [lag](00-architecture-basics.md#replication-lag), switchover/failover, **write forwarding**, up to 10 secondary Regions), Serverless v2, auto scaling replicas.
- **DynamoDB global tables** (multi-active, last-writer-wins or **multi-Region strong consistency**), on-demand scaling, Point-In-Time Recovery (PITR).
- **Exam triggers:** "Recovery Point Objective (RPO) ~1 s, [Recovery Time Objective [RTO]](00-architecture-basics.md#rpo-and-rto) ~1 min cross-Region relational" → **Aurora Global Database**. "Reads in every Region locally" → global database secondaries / global tables.

### Storage architectures (skill 1.5.5) `[also: SAA]`

- **S3** (classes, Express One Zone for low latency, Multi-Region Access Points, Object Lambda), **EBS** (gp3/io2 Block Express, Multi-Attach, snapshots), **EFS** (Regional/One Zone, Elastic throughput, lifecycle), **FSx** (Windows SMB/Active Directory [AD], **Lustre** for HPC/ML with S3 link, **NetApp ONTAP** multiprotocol + SnapMirror + tiering, **OpenZFS**), **S3 Files** (file-system access to S3 data), instance store for scratch.
- **Exam triggers:** "High-Performance Computing (HPC) needs hundreds of GB/s on S3 data" → **FSx for Lustre**. "Multiprotocol NFS/SMB migration from NetApp" → **FSx for ONTAP**.

### Caching strategies (skill 1.5.6) `[also: SAA, DVA]`

- **ElastiCache** (Valkey/Redis OSS/Memcached; serverless or node-based; Global Datastore), **DAX** (DynamoDB microsecond reads; write-through; eventually consistent only), **CloudFront** (edge), API Gateway cache, **Aurora/RDS read replicas**, in-app caches, **semantic caching** for GenAI (cache similar prompts).
- **Exam triggers:** "DynamoDB read-heavy, microseconds, no code changes" → **DAX**. "Cache relational query results" → **ElastiCache lazy loading**.

### Data cataloging and cross-account sharing (skill 1.5.7) `[also: DEA]`

- **AWS Glue Data Catalog** (central metadata; cross-account via resource policies or Lake Formation), **Lake Formation** cross-account grants (LF-Tags, via RAM; consumers create resource links), **Redshift data sharing** (live, no copies, cross-account/Region), **Amazon DataZone/SageMaker Catalog** (business catalog, subscriptions), **AWS Clean Rooms** (collaborate on combined datasets with partners **without sharing raw data**: analysis rules, differential privacy, Clean Rooms ML, cryptographic computing).
- **Exam triggers:** "analyze overlapping customers with a partner without exposing raw data" → **Clean Rooms**. "Share curated tables with 20 accounts with column-level control" → **Lake Formation cross-account LF-Tags**.

---

## Gotchas and exam traps

- At-least-once is the default → design **idempotency**; FIFO/partition keys for ordering.
- **Standard** Step Functions for long/auditable; **Express** for high-volume short; redrive from failure; task tokens for approvals.
- EventBridge cross-account needs **bus resource policies**; global endpoints for Regional failover.
- **VPC Lattice** = cross-VPC/account service networking with IAM auth; Service Connect = ECS-native.
- **Karpenter** for efficient EKS node scaling; KEDA for event-driven pods.
- CloudFront Functions (viewer, cheap, JS) vs Lambda@Edge (origin events, network calls).
- Multi-tenant: silo/pool/bridge; ABAC + LeadingKeys; per-tenant KMS keys; RLS.
- Bedrock governance: model allow-list SCPs, guardrail conditions, application inference profiles.
- DX max resiliency = **two locations × two devices**; VPN as cheap backup.
- Resolver **inbound** (on-prem → AWS) vs **outbound** (AWS → on-prem).
- IPv6-only reaching IPv4 → **DNS64 + NAT64**.
- Global Accelerator avoids DNS caching for failover.
- **Clean Rooms** = joint analysis without sharing raw data.

## Quick-recall summary

- **Cloud-native**: messaging semantics, external state, serverless pipelines, durable workflows (Step Functions, Lambda durable functions), cross-account/Region events, ECS vs EKS, Lattice/Service Connect, ECR, scaling (Lambda, HPA, Karpenter, App Auto Scaling), ingress (ALB/NLB/LBC/API Gateway), edge functions, WebSockets, multi-tenancy.
- **AI/ML**: Bedrock integration and multi-account governance, AgentCore/Agents, SageMaker inference options, RAG ingestion/retrieval and vector stores.
- **Hybrid**: DX resiliency + VPN backup + TGW/Cloud WAN, DataSync/Storage Gateway/Transfer Family/Data Transfer Terminal, API Gateway/Lambda/MQ for legacy, hybrid DNS, Outposts/Local Zones/Anywhere.
- **Network**: peering vs TGW vs Cloud WAN vs PrivateLink vs Lattice, IPAM and segmentation, inspection architectures, IPv6/dual stack/NAT64, Route 53 vs Global Accelerator.
- **Data**: lakehouse (S3, Iceberg, Lake Formation), analytics services, database selection and HA, storage selection, caching, Clean Rooms and data sharing.
