# Domain 5: Operational Excellence and Automation (20%)

> 🔰 New to a term? Concepts link to plain-English explanations in [the basics page](00-architecture-basics.md) on first mention, and every abbreviation is spelled out on first use and listed in the [glossary](00-abbreviations-glossary.md).

> **About 13 of the 65 scored questions.**
>
> Tests whether you can design infrastructure as code (with [policy as code](00-architecture-basics.md#infrastructure-as-code-and-policy-as-code), secrets and multi-account/Region deployment), [Continuous Integration / Continuous Delivery [CI/CD]](00-architecture-basics.md#cicd-and-devsecops) and DevSecOps pipelines (scanning, signing, cross-account promotion, Artificial Intelligence [AI] evaluation, safe deployments), observability (metrics/logs/traces, containers, central logs, alerting, AI monitoring, user experience, [Service Level Objectives [SLOs]](00-architecture-basics.md#sli-slo-and-sla)) and operational automation (health/capacity responses, safe remediation, scaling, self-recovery, [runbooks](00-architecture-basics.md#runbooks-and-automated-remediation)).
>
> Tags like `[also: DOP]` mark material covered in another exam's notes. It is still covered in full here.

## Table of contents

- [Exam tasks and skills](#exam-tasks-and-skills)
- [Task 5.1: Infrastructure as code](#task-51-infrastructure-as-code)
- [Task 5.2: CI/CD and DevSecOps](#task-52-cicd-and-devsecops)
- [Task 5.3: Observability and monitoring](#task-53-observability-and-monitoring)
- [Task 5.4: Operational automation and resilient systems](#task-54-operational-automation-and-resilient-systems)
- [Gotchas and exam traps](#gotchas-and-exam-traps)
- [Quick-recall summary](#quick-recall-summary)

## Exam tasks and skills

> Summarized from the official SAP-C03 exam guide. Exact wording: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

**Task 5.1 Infrastructure as Code (IaC)**: 5.1.1 [declarative](00-architecture-basics.md#declarative-vs-imperative) and imperative IaC (CloudFormation, Cloud Development Kit [CDK]) · 5.1.2 policy as code for proactive validation, enforcement, [drift](00-architecture-basics.md#model-monitoring) remediation (CloudFormation Hooks, CDK Aspects, Config rules, Service Control Policies [SCPs]) · 5.1.3 secrets in IaC (Secrets Manager, Parameter Store) · 5.1.4 multi-account/multi-Region deployment (StackSets).

**Task 5.2 CI/CD and DevSecOps**: 5.2.1 pipelines (CodePipeline, CodeBuild, CodeDeploy, CodeCommit) · 5.2.2 security scanning and artifact signing (Inspector, Elastic Container Registry [ECR] scanning) · 5.2.3 multi-account/Region pipelines with role delegation and artifact promotion · 5.2.4 evaluate AI/ML apps and validate outputs (Bedrock Evaluations) · 5.2.5 deployment strategies with rollback ([blue/green](00-architecture-basics.md#deployment-strategies), canary, rolling).

**Task 5.3 Observability**: 5.3.1 metrics, logs, [traces](00-architecture-basics.md#observability) with standardized instrumentation (CloudWatch, X-Ray, AWS Distro for OpenTelemetry [ADOT]) · 5.3.2 container monitoring (Container Insights for ECS/EKS) · 5.3.3 multi-account log aggregation (cross-account subscriptions, Simple Storage Service [S3] archival tiers) · 5.3.4 alerting (CloudWatch alarms, Simple Notification Service [SNS], Systems Manager) · 5.3.5 AI/ML metrics (model performance, agent performance, inference latency, drift) · 5.3.6 user experience monitoring (Synthetics, [Real User Monitoring [RUM]](00-architecture-basics.md#synthetic-monitoring-and-rum)) · 5.3.7 SLOs (CloudWatch, Application Signals).

**Task 5.4 Operational automation**: 5.4.1 health monitoring, [capacity planning](00-architecture-basics.md#service-quotas-and-capacity-planning), operational responses (CloudWatch alarms, EventBridge, Systems Manager, Service Quotas) · 5.4.2 controlled remediation with safety constraints (circuit breakers, rate limits, [bulkheads](00-architecture-basics.md#resilience-patterns), retries with backoff) · 5.4.3 metric-based and scheduled auto scaling (target tracking, predictive) · 5.4.4 automated failure recovery (Auto Scaling health checks, Elastic Container Service [ECS] task replacement, Lambda retries) · 5.4.5 automated runbooks for patching, remediation, scaling.

---

## Task 5.1: Infrastructure as code

### Declarative and imperative IaC (skill 5.1.1) `[also: DOP, SOA]`

- **CloudFormation (declarative)**: templates (Parameters, Mappings, Conditions, Resources, Outputs/Exports), change sets, drift detection, rollback triggers, stack policies, DeletionPolicy/UpdateReplacePolicy, nested stacks, modules, **custom resources**, registry resource types, **Git sync**, **IaC generator** (templates from existing resources), stack refactoring, `cfn-init`/`cfn-signal`.
- **Amazon Web Services (AWS) CDK (imperative code synthesizing declarative templates)**: constructs **L1/L2/L3**, stacks/stages/apps, `cdk synth/diff/deploy`, **bootstrap**, **CDK Pipelines** (self-mutating multi-account pipelines), assets, context lookups, testing (assertions, snapshots).
- **Terraform** (third-party) for multi-cloud teams; state in S3 with locking.
- **Choosing**: CloudFormation/YAML Ain't Markup Language (YAML) for platform teams and simple templates; CDK for developers wanting abstractions, loops, type safety and reusable constructs; both deploy through CloudFormation (rollback, drift).
- **Exam triggers:** "developers want reusable, testable infrastructure components in TypeScript" → **CDK constructs**. "Bring manually created resources under IaC" → **IaC generator / resource import**.

### Policy as code: proactive validation, enforcement, drift remediation (skill 5.1.2) `[also: SCS, DOP]`

| Stage | Tool |
|---|---|
| **Authoring/CI (shift left)** | **cfn-lint**, **CloudFormation Guard (cfn-guard)** rules, **CDK Aspects** (visit every construct to validate or modify, e.g., cdk-nag rule packs, enforce encryption/tags), Checkov, Identity and Access Management (IAM) Access Analyzer custom policy checks |
| **Deployment time (proactive)** | **CloudFormation Hooks** (Guard hooks, Lambda hooks, managed hook types: evaluate resources/stacks/change sets before provisioning and **fail or warn**), **Control Tower proactive controls** (managed hooks), Config **proactive** evaluation |
| **Preventive [guardrails](00-architecture-basics.md#guardrails)** | **SCPs**/**Resource Control Policies (RCPs)**/declarative policies (deny non-compliant Application Programming Interface [API] calls regardless of tool) |
| **Detective + remediation (runtime)** | **AWS Config rules** (managed/custom/Guard) with automatic Systems Manager (SSM) remediation; conformance packs |
| **Drift remediation** | CloudFormation **drift detection** (stacks/StackSets) + re-deploy or remediation; Config detects manual changes; Control Tower drift repair |

- **Exam triggers:** "block any CloudFormation deployment creating an unencrypted Relational Database Service (RDS) instance, regardless of who deploys" → **CloudFormation Hooks (Guard)** (+ Service Control Policy [SCP] condition). "Ensure all CDK stacks add encryption and tags automatically" → **CDK Aspects**. "Detect and fix manual changes" → **drift detection + Config remediation**.

### Secrets in infrastructure code (skill 5.1.3) `[also: DOP]`

- Never hard-code secrets in templates/parameters/user data/Git.
- **CloudFormation dynamic references**: `{{resolve:secretsmanager:MySecret:SecretString:password}}`, `{{resolve:ssm:/path}}`, `{{resolve:ssm-secure:...}}` (supported resources); **`ManageMasterUserPassword`** for RDS/Aurora (Secrets Manager-managed master password, no secret in template); **`AWS::SecretsManager::Secret` with `GenerateSecretString`** + `SecretTargetAttachment` + rotation schedule resources; parameters with `NoEcho`.
- **CDK**: `Secret.fromSecretNameV2`, `SecretValue.secretsManager()`, `StringParameter.valueForStringParameter`; `Credentials.fromGeneratedSecret` for databases.
- **Terraform**: data sources for Secrets Manager/SSM; mark outputs sensitive; protect state (it may contain secrets).
- **Exam triggers:** "create an RDS database via CloudFormation without exposing the password" → **ManageMasterUserPassword** or **generated secret + dynamic reference**.

### Multi-account and multi-Region deployments (skill 5.1.4) `[also: DOP, SOA]`

- **CloudFormation StackSets**: **service-managed** (Organizations, **automatic deployment** to new accounts in target Organizational Units [OUs], delegated admin) or self-managed roles; deployment options (concurrency, failure tolerance, Region order, **parallel Region** deployment), parameter overrides per account/Region, drift detection, retain stacks on removal.
- **Alternatives**: CDK Pipelines stages per account/Region, CodePipeline cross-account/cross-Region actions, Control Tower Customizations for AWS Control Tower (CfCT)/Account Factory for Terraform (AFT), Service Catalog for self-service, Terraform workspaces with assumed roles, Systems Manager Quick Setup for operational configs.
- **Exam triggers:** "deploy the same IAM roles and Config rules to every account and Region, including new accounts automatically" → **service-managed StackSets with auto-deployment**.

---

## Task 5.2: CI/CD and DevSecOps

### CI/CD orchestration (skill 5.2.1) `[also: DOP, DVA]`

- **CodePipeline V2** (triggers on branches/tags/PRs/file paths, pipeline variables, execution modes QUEUED/SUPERSEDED/PARALLEL, stage conditions and **automatic stage rollback**, manual approvals, cross-Region/cross-account actions), **CodeBuild** (buildspec, managed/custom images, [caching](00-architecture-basics.md#caching-patterns), Virtual Private Cloud [VPC] builds, test/coverage reports, batch builds, Lambda compute), **CodeDeploy** (EC2/on-prem in-place/blue-green, Lambda canary/linear, ECS blue/green; alarms rollback), **CodeCommit** (available to existing customers; most use GitHub/GitLab via **CodeConnections**), **CodeArtifact** (dependencies), ECR (images).
- **Exam triggers:** "pipeline from GitHub with tests, manual approval to prod, auto rollback on alarms" → **CodePipeline + CodeConnections + CodeBuild + approval + CodeDeploy alarms**.

### Security scanning and artifact signing (skill 5.2.2) `[also: SCS]`

- **Scanning**: **Amazon Inspector** (ECR enhanced scanning, CI/CD plug-in scans of images/Software Bills of Materials [SBOMs] before push, Lambda code/dependency scans), **ECR basic scanning**, Static Application Security Testing [SAST] (Amazon CodeGuru Security, Amazon Q Developer reviews), secrets scanning, IaC scanning (cfn-guard/Checkov), dependency checks (CodeArtifact + Inspector), Dynamic Application Security Testing [DAST] (AWS Security Agent penetration tests or third party).
- **Signing**: **AWS Signer** (managed code signing): **Lambda code signing** (code signing configurations enforce trusted signing profiles), **container image signing** with **Notation** + AWS Signer plugin (signatures stored in ECR; verify with admission controllers like Kyverno/Ratify on Elastic Kubernetes Service [EKS]), IoT OTA signing; Key Management Service (KMS) asymmetric keys for custom artifact signing; provenance attestations.
- **Gates**: fail builds on critical Common Vulnerabilities and Exposures entries (CVEs)/policy violations; only promote signed, scanned artifacts.
- **Exam triggers:** "only deploy container images that are scanned and signed" → **Inspector scan gate + Signer/Notation signing + admission verification**. "Ensure Lambda code wasn't tampered" → **Lambda code signing**.

### Multi-account, multi-Region pipelines with artifact promotion (skill 5.2.3) `[also: DOP]`

- **Pattern**: central **tools/deployment account** hosts CodePipeline; artifacts in an S3 artifact bucket encrypted with a **customer managed KMS key** whose policy allows target accounts; **cross-account IAM roles** in each target account (trusted by the tools account) for CloudFormation/CodeDeploy actions (**role delegation**); **cross-Region actions** with per-Region artifact stores; **promote the same immutable artifact** (image digest/zip version) dev → test → prod; approvals between stages; ECR cross-account pull/replication.
- **CDK Pipelines** automate this (bootstrap target accounts with `--trust` the tools account).
- **Exam triggers:** "deploy to prod account from a shared tools account" → **cross-account roles + KMS key policy for artifacts**. "Same build promoted across environments" → **build once, promote artifact**.

### Evaluating AI/ML applications in pipelines (skill 5.2.4) `[also: AIP, MLA]`

- **Amazon Bedrock Evaluations**: **model evaluation** (automatic metrics; **LLM-as-a-judge** for correctness, completeness, faithfulness, harmfulness, etc.; human evaluation) and **[Retrieval-Augmented Generation [RAG]](00-architecture-basics.md#rag) evaluation** (retrieve-only and retrieve-and-generate metrics) on curated datasets; compare models/prompts/knowledge bases; outputs to S3.
- **Pipeline integration**: CodeBuild/Step Functions runs evaluation jobs on each prompt/model/KB change; **quality gates** (fail if scores drop below thresholds), guardrail tests (red-team prompts, Personally Identifiable Information [PII] leakage), regression suites, latency/cost budgets; human approval for production; SageMaker Pipelines evaluation + Model Registry approval for Machine Learning (ML) models; Clarify bias checks.
- **Exam triggers:** "prevent deploying a new prompt version that reduces answer quality" → **Bedrock evaluation gate in the pipeline**.

### Deployment strategies with rollback (skill 5.2.5) `[also: DOP]`

| Strategy | AWS implementations | Rollback |
|---|---|---|
| **Blue/green** | CodeDeploy (EC2/ECS), ECS native blue/green, Elastic Beanstalk Canonical Name (CNAME) swap, Application Load Balancer (ALB) weighted target groups, Route 53 weights, Lambda alias switch, API Gateway stages, SageMaker deployment guardrails | Switch traffic back |
| **Canary** | CodeDeploy canary configs (Lambda/ECS), API Gateway canary, Lambda weighted aliases, AppConfig, CloudFront continuous deployment, SageMaker canary | Automatic on CloudWatch alarms |
| **Linear** | CodeDeploy linear, AppConfig linear, SageMaker linear | Alarms |
| **Rolling** | Auto Scaling group (ASG) instance refresh (checkpoints, auto rollback), ECS rolling (circuit breaker), EKS Deployments, CodeDeploy OneAtATime/HalfAtATime | Circuit breaker / `kubectl rollout undo` / redeploy |

- **Exam triggers:** "shift 10% of Lambda traffic, roll back automatically if errors rise" → **CodeDeploy canary + alarms** (Serverless Application Model [SAM] DeploymentPreference). "ECS deployment failing health checks should revert automatically" → **deployment circuit breaker**.

---

## Task 5.3: Observability and monitoring

### Standardized instrumentation: metrics, logs, traces (skill 5.3.1) `[also: DOP, SOA]`

- **AWS Distro for OpenTelemetry (ADOT)**: AWS-supported OpenTelemetry Software Development Kits (SDKs)/collector; instrument once, export metrics/traces/logs to **CloudWatch**, **X-Ray**, Managed Prometheus, third parties; auto-instrumentation agents (Java, Python, .NET, Node.js).
- **Amazon CloudWatch**: metrics (custom, Embedded Metric Format [EMF], high resolution), logs (Logs Insights, metric filters, anomaly detection), **Application Signals** (automatic service maps, golden signals, SLOs from OpenTelemetry instrumentation), **Transaction Search** (all spans indexed), cross-account observability, dashboards, **CloudWatch investigations** (AI-assisted).
- **AWS X-Ray**: traces, service maps, sampling rules, annotations, groups (now integrated with CloudWatch/OpenTelemetry).
- **Exam triggers:** "vendor-neutral instrumentation sending to CloudWatch and X-Ray" → **ADOT**. "Automatic service-level dashboards without manual instrumentation" → **Application Signals**.

### Monitoring containerized applications (skill 5.3.2) `[also: SOA]`

- **CloudWatch Container Insights** for **ECS** (cluster/service/task Central Processing Unit [CPU], memory, network, storage; enhanced observability) and **EKS** (**enhanced observability** via the CloudWatch Observability add-on: control plane, node, pod, container metrics and logs; Application Signals integration), **Prometheus** metrics (Amazon Managed Service for Prometheus + Managed Grafana), FireLens/Fluent Bit logs, ECS/EKS events in EventBridge.
- **Exam triggers:** "per-pod CPU/memory and restarts for EKS with minimal setup" → **Container Insights enhanced observability (add-on)**.

### Multi-account log aggregation and archival (skill 5.3.3) `[also: SCS]`

- **CloudWatch Logs cross-account subscriptions**: source accounts' **subscription filters** (or **account-level subscription policies**) → **destination** in a central logging account (Kinesis Data Streams/Firehose with destination policy allowing the org) → **Firehose → S3** (and OpenSearch/Splunk); **CloudWatch cross-account observability** for viewing without copying; organization CloudTrail and Config to Log Archive.
- **S3 archival tiers**: lifecycle to **S3 Standard-Infrequent Access (Standard-IA) → Glacier Instant/Flexible Retrieval → Deep Archive**, Object Lock for immutability, Athena for occasional queries (partitioned Parquet via Firehose conversion), **CloudWatch Logs Infrequent Access** class.
- **Exam triggers:** "centralize application logs from 300 accounts cheaply with 7-year retention" → **cross-account subscription → Firehose → S3 (lifecycle to Glacier Deep Archive)**.

### Alerting (skill 5.3.4) `[also: SOA]`

- **CloudWatch alarms** (static, anomaly detection, metric math, **composite alarms** to reduce noise; Metrics Insights alarms across fleets), actions to **SNS** (email/SMS/chat via Amazon Q Developer in chat applications/HTTP), **Lambda**, Auto Scaling, Elastic Compute Cloud (EC2) actions, **Systems Manager OpsItems/Incident Manager** (on-call escalation, runbooks), **EventBridge** routing; **AWS User Notifications** for centralized notification configuration; avoid alert fatigue (SLO-based burn-rate alerts).
- **Exam triggers:** "page on-call engineers with escalation and runbooks when SLOs breach" → **alarm → Incident Manager response plan**.

### AI/ML workload metrics (skill 5.3.5) `[also: MLA, AIP]`

- **Model performance**: quality metrics from offline/online evaluation (Bedrock evaluations on sampled traffic, user feedback), SageMaker **Model Monitor** (data quality, model quality with ground truth, bias drift, feature attribution drift), Clarify.
- **AI agent performance**: task success rate, steps per task, tool call errors/latency, guardrail interventions, token usage per session, loops/timeouts (**AgentCore Observability** traces and CloudWatch **generative AI observability** dashboards).
- **Inference latency**: Bedrock `InvocationLatency`, time to first token, throttles (`InvocationThrottles`), token counts; SageMaker `ModelLatency`, `OverheadLatency`, `Invocation5XXErrors`, utilization.
- **Model drift**: Model Monitor schedules, distribution distance metrics, embedding drift for GenAI inputs, retraining triggers via EventBridge.
- **Exam triggers:** "detect data drift in a production SageMaker model" → **Model Monitor**. "Trace an agent's tool calls and latency per step" → **AgentCore Observability**.

### User experience monitoring (skill 5.3.6) `[also: SOA]`

- **CloudWatch Synthetics**: **canaries** (Node.js/Python scripts with Puppeteer/Selenium) that run on schedules to test Application Programming Interfaces (APIs) and **user journeys** (login, checkout) from AWS Regions or inside Virtual Private Clouds (VPCs); screenshots, HAR files, visual monitoring; alarms on `SuccessPercent`/duration.
- **CloudWatch RUM**: JavaScript snippet collects **real user** page load times (Core Web Vitals), JavaScript errors, Hypertext Transfer Protocol (HTTP) errors, sessions by browser/device/geography; ties to X-Ray traces.
- **CloudWatch Internet Monitor** for ISP-level impact on users.
- **Exam triggers:** "detect checkout failures before customers do, 24/7" → **Synthetics canary**. "Measure actual page load times by country/browser" → **RUM**.

### Service-level objectives (skill 5.3.7)

- **CloudWatch Application Signals SLOs**: define **Service Level Indicators [SLIs]** (latency, availability/error rate) on services/operations or any CloudWatch metric, set **Service Level Objective (SLO) targets** and **intervals** (rolling or calendar), track **attainment** and **error budget** remaining, **burn-rate alarms** (fast and slow burn) to alert before budgets are exhausted; SLO dashboards across services.
- **Design**: user-centric SLIs (successful requests %, p99 latency of critical APIs), realistic targets, error budget policies (freeze releases when exhausted), SLAs looser than SLOs.
- **Exam triggers:** "alert when the checkout API is consuming its monthly error budget too fast" → **Application Signals SLO with burn-rate alarm**.

---

## Task 5.4: Operational automation and resilient systems

### Health monitoring, capacity planning and operational responses (skill 5.4.1) `[also: SOA]`

- **Health**: CloudWatch alarms, ELB/Route 53 health checks, **AWS Health** events (organization view; EventBridge for automation), Synthetics, Application Signals.
- **Capacity planning**: usage trends (CloudWatch, Cost Explorer), predictive scaling forecasts, load tests, **Service Quotas** (view usage vs quotas via CloudWatch usage metrics; **quota utilization alarms**; request increases proactively; **Service Quotas templates** apply increases to new accounts in the org; automatic management/alerts), On-Demand Capacity Reservations/Capacity Blocks for planned events, Disaster Recovery (DR) Region capacity.
- **Operational responses**: **EventBridge** rules (Health events, alarm state changes, ASG/ECS events) → Lambda/**Systems Manager Automation**/Step Functions; OpsCenter OpsItems; Incident Manager.
- **Exam triggers:** "avoid hitting virtual CPU (vCPU) limits during a product launch across 50 accounts" → **Service Quotas utilization alarms + quota templates/increase requests**. "Automatically act on scheduled EC2 retirement notices" → **AWS Health → EventBridge → SSM Automation**.

### Controlled remediation with safety constraints (skill 5.4.2)

- **Circuit breakers**: stop calling failing dependencies (app libraries), ECS **deployment circuit breaker**, Step Functions error handling, stop automated remediation after N failures.
- **Rate limits/throttling**: API Gateway throttles/usage plans, Web Application Firewall (WAF) rate rules, Simple Queue Service (SQS) ESM maximum concurrency, Lambda reserved concurrency; **SSM Automation rate control** (concurrency + **error thresholds**), StackSets failure tolerance, Config remediation retry limits.
- **Bulkheads**: separate pools (reserved concurrency per function, separate queues per tenant/priority, cells, separate accounts) so failures don't cascade.
- **Retries with exponential backoff and jitter** (Software Development Kit [SDK] defaults; Step Functions `Retry` with `BackoffRate` and `JitterStrategy`), [idempotent](00-architecture-basics.md#idempotency) actions, **approvals** for risky remediations (SSM `aws:approve`, Change Manager), **change calendars** (block automation in freeze windows), blast radius limits (target subsets/tags), dry runs.
- **Exam triggers:** "auto-remediation must not take down the whole fleet if it misbehaves" → **SSM rate control + error threshold**. "Prevent a failing downstream from overwhelming retries" → **circuit breaker + backoff with jitter**.

### Metric-based and scheduled scaling (skill 5.4.3) `[also: SOA]`

- **EC2 Auto Scaling**: **target tracking** (CPU, ALB requests per target, custom metrics such as SQS backlog per instance), step scaling, **scheduled** actions, **predictive scaling** (forecast from history, scale ahead; forecast-only mode to validate), warm pools, instance refresh.
- **Application Auto Scaling** for ECS, DynamoDB, Aurora replicas, Lambda provisioned concurrency, SageMaker, Elastic MapReduce (EMR), [Spot](00-architecture-basics.md#pricing-levers) Fleet; **Karpenter**/Horizontal Pod Autoscaler (HPA)/Kubernetes Event-Driven Autoscaling (KEDA) on EKS.
- **Exam triggers:** "daily traffic pattern; instances take 10 minutes to boot" → **predictive scaling + warm pools**.

### Automated failure recovery (skill 5.4.4) `[also: SOA, DVA]`

- **Auto Scaling health checks** (EC2 + **Elastic Load Balancing [ELB]**) replace unhealthy instances; **EC2 automatic recovery**; **ECS** service scheduler replaces stopped/unhealthy tasks (container health checks, ELB health checks, circuit breaker); **EKS** liveness/readiness probes restart/remove pods, node auto-repair (managed node groups/Auto Mode); **Lambda retry policies** (async: retries + max event age + on-failure destinations/DLQ; stream ESMs: bisect, max retries, record age), SQS Dead-Letter Queue (DLQ) redrive; **RDS/Aurora** automatic failover; **Route 53/Global Accelerator** failover; **Application Recovery Controller (ARC) zonal autoshift**.
- **Exam triggers:** "failed async Lambda events must be captured for reprocessing" → **on-failure destination**. "Replace containers that hang without crashing" → **container health checks/liveness probes**.

### Automated runbooks for patching, remediation and scaling (skill 5.4.5) `[also: SOA]`

- **Systems Manager**: **Automation runbooks** (AWS-managed like `AWS-RestartEC2Instance`, `AWS-UpdateLinuxAmi`, `AWSSupport-*`, `AWSConfigRemediation-*`; custom with approvals, branching, scripts), **Patch Manager** (patch policies via **Quick Setup** across the org; maintenance windows), **State Manager**, **Run Command**, **Maintenance Windows**, **Change Manager/Change Calendar**, **Incident Manager** runbooks, **OpsCenter**; triggers from EventBridge, Config remediation, CloudWatch alarms, schedules; multi-account/multi-Region execution from a delegated admin.
- **Scaling runbooks**: scheduled capacity changes (EventBridge Scheduler → Automation to adjust ASG/ECS/Aurora capacity), pre-scaling before events.
- **Exam triggers:** "monthly patching across all accounts with approvals and reporting" → **Patch Manager patch policies + Change Manager**. "Automatically fix noncompliant security groups" → **Config rule + SSM Automation remediation**.

---

## Gotchas and exam traps

- CDK synthesizes **CloudFormation** (still declarative deployment); **CDK Aspects** for policy-as-code in CDK.
- **CloudFormation Hooks** block non-compliant resources **before** provisioning; Config detects **after**.
- Secrets in templates → **dynamic references** / ManageMasterUserPassword.
- **Service-managed StackSets** auto-deploy to new Organizational Unit (OU) accounts.
- Cross-account pipelines need **cross-account roles + KMS key for artifacts**.
- **Signer + Notation** for image signing; Lambda **code signing configurations**.
- **Bedrock Evaluations** as quality gates for prompts/models/KBs.
- **ADOT** for vendor-neutral instrumentation; **Application Signals** for SLOs and burn-rate alarms.
- **Synthetics** = scripted checks; **RUM** = real users.
- **SSM rate control + error thresholds** for safe remediation; circuit breakers/bulkheads/backoff.
- **Service Quotas** alarms and templates before big launches.

## Quick-recall summary

- **IaC**: CloudFormation vs CDK, policy as code (cfn-lint, Guard, Hooks, Aspects, Config, SCPs), secrets via dynamic references, StackSets.
- **CI/CD**: CodePipeline/CodeBuild/CodeDeploy/CodeConnections, Inspector/ECR scanning, Signer signing, cross-account promotion, Bedrock evaluation gates, blue/green/canary/linear/rolling with rollback.
- **Observability**: ADOT/CloudWatch/X-Ray/Application Signals, Container Insights, cross-account log aggregation + S3 tiers, alarms → SNS/Incident Manager, AI/ML metrics (Model Monitor, AgentCore Observability, Bedrock metrics), Synthetics/RUM, SLOs with error budgets.
- **Automation**: health + capacity (Health events, Service Quotas), safe remediation patterns, target tracking/predictive/scheduled scaling, self-healing (ASG, ECS, EKS, Lambda retries), SSM runbooks for patching/remediation/scaling.
