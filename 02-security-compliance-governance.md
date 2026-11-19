# Domain 2: Security, Compliance, and Governance (25%)

> 🔰 New to a term? Concepts link to plain-English explanations in [the basics page](00-architecture-basics.md) on first mention, and every abbreviation is spelled out on first use and listed in the [glossary](00-abbreviations-glossary.md).

> **About 16 of the 65 scored questions. Tied for the biggest domain.**
>
> Tests whether you can design identity security (federation, app auth, [least privilege](00-architecture-basics.md#least-privilege-abac-and-rbac), data perimeters, workload identities), encryption and key management (including CloudHSM and [post-quantum](00-architecture-basics.md#post-quantum-cryptography-pqc)), multi-account governance (landing zones, centralized logging, sharing, SCP/RCP, compliance monitoring, patching), regulatory compliance (data protection, [sovereignty](00-architecture-basics.md#data-sovereignty-and-residency), residency, audit trails, evidence, [threat modeling](00-architecture-basics.md#threat-modeling)), and responsible Artificial Intelligence (AI) controls.
>
> Tags like `[also: SCS]` mark material covered in another exam's notes. It is still covered in full here.

## Table of contents

- [Exam tasks and skills](#exam-tasks-and-skills)
- [Task 2.1: Identity security architectures](#task-21-identity-security-architectures)
- [Task 2.2: Encryption and key management](#task-22-encryption-and-key-management)
- [Task 2.3: Multi-account governance and compliance](#task-23-multi-account-governance-and-compliance)
- [Task 2.4: Compliance requirements](#task-24-compliance-requirements)
- [Task 2.5: Security and responsible AI controls](#task-25-security-and-responsible-ai-controls)
- [Gotchas and exam traps](#gotchas-and-exam-traps)
- [Quick-recall summary](#quick-recall-summary)

## Exam tasks and skills

> Summarized from the official SAP-C03 exam guide. Exact wording: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

**Task 2.1 Identity security**: 2.1.1 federation (Identity Center, Security Assertion Markup Language [SAML] 2.0, OpenID Connect [OIDC], System for Cross-domain Identity Management [SCIM]) · 2.1.2 app authN/authZ (Cognito user and identity pools, Open Authorization [OAuth] 2.0, Elastic Kubernetes Service [EKS] Pod Identity) · 2.1.3 least privilege incl. cross-account and temporary credentials (roles, policies, boundaries, external IDs, session policies, Attribute-Based Access Control [ABAC]) · 2.1.4 [data perimeter](00-architecture-basics.md#data-perimeter) and external access validation (Identity and Access Management [IAM] Access Analyzer, Virtual Private Cloud [VPC] endpoint policies, Verified Access) · 2.1.5 hybrid/multi-cloud workload identities (IAM Roles Anywhere).

**Task 2.2 Encryption and keys**: 2.2.1 at rest with customer managed keys + automatic rotation (KMS) · 2.2.2 in transit with certificate management (Transport Layer Security [TLS] 1.3, AWS Certificate Manager [ACM], Private Certificate Authority [CA]) · 2.2.3 dedicated Hardware Security Modules [HSMs] (CloudHSM) · 2.2.4 post-quantum cryptography (KMS Module-Lattice Digital Signature Algorithm [ML-DSA], Module-Lattice-Based Key-Encapsulation Mechanism [ML-KEM]).

**Task 2.3 Multi-account governance**: 2.3.1 org structures, [guardrails](00-architecture-basics.md#guardrails), landing zones, account provisioning (Organizations, Organizational Units [OUs], Control Tower, Account Factory) · 2.3.2 centralized logging/configuration incl. AI model invocations (org trails, Config aggregation, GuardDuty, Security Lake, Security Hub, CloudWatch Logs) · 2.3.3 cross-account sharing (RAM, Transit Gateway) · 2.3.4 Service Control Policies (SCPs) and Resource Control Policies (RCPs) · 2.3.5 automated compliance monitoring (Config rules, Security Hub Cloud Security Posture Management [CSPM]) · 2.3.6 vulnerability scanning and patching (Inspector, Patch Manager).

**Task 2.4 Compliance requirements**: 2.4.1 data protection (encryption, access control, audit logging) · 2.4.2 regulatory requirements such as sovereignty · 2.4.3 audit trails incl. AI services · 2.4.4 data residency (Region-specific deployment, transfer restrictions) · 2.4.5 evidence collection and reporting (Artifact) · 2.4.6 risk assessment (threat modeling, mitigations).

**Task 2.5 [Responsible AI](00-architecture-basics.md#responsible-ai)**: 2.5.1 GenAI content filtering and compliance (Bedrock Guardrails) · 2.5.2 access control for generative/agentic AI (AgentCore Identity) · 2.5.3 human oversight approval workflows (Step Functions).

---

## Task 2.1: Identity security architectures

### Identity federation (skill 2.1.1) `[also: SCS]`

- **IAM Identity Center** (organization instance): external Identity Provider [IdP] (Okta, Entra ID, Ping, Google) via **SAML 2.0** + **SCIM** automatic provisioning, or Active Directory (Managed Microsoft AD / AD Connector); **permission sets** → roles in accounts; **assignments** to groups; **ABAC attributes** from IdP; Multi-Factor Authentication (MFA); **trusted identity propagation** to analytics services; **delegated admin**; Command Line Interface (CLI) Single Sign-On (SSO).
- **Direct IAM federation** (per account SAML/OIDC providers) for special cases; **OIDC** for [Continuous Integration / Continuous Delivery [CI/CD]](00-architecture-basics.md#cicd-and-devsecops) (GitHub Actions, GitLab) with `sub` claim conditions; **Cognito** for customers.
- **Exam triggers:** "single sign-on to 200 accounts with Entra ID groups, automatic user lifecycle" → **Identity Center + SAML + SCIM**.

### Application authentication and authorization (skill 2.1.2) `[also: DVA]`

- **Cognito user pools** (sign-up/in, MFA, social/SAML/OIDC federation, **OAuth 2.0 flows**: authorization code + Proof Key for Code Exchange [PKCE] for apps, client credentials for machine-to-machine with resource servers/custom scopes; JSON Web Tokens [JWTs]; Lambda triggers; threat protection), **identity pools** (exchange tokens for temporary Amazon Web Services [AWS] credentials, role mapping, ABAC with principal tags), **Application Programming Interface (API) Gateway authorizers** (Cognito/JWT/Lambda/IAM), **Application Load Balancer (ALB) OIDC/Cognito auth**, **Amazon Verified Permissions** (Cedar fine-grained app authorization), **EKS Pod Identity** (pods get IAM roles via the Pod Identity Agent with simple associations; preferred over IAM Roles for Service Accounts [IRSA] for new clusters; session tags with cluster/namespace for ABAC).
- **Exam triggers:** "service-to-service API calls with OAuth scopes" → **Cognito client credentials + resource server scopes**. "Pods need least-privilege AWS access" → **EKS Pod Identity**.

### Least privilege, cross-account access and temporary credentials (skill 2.1.3) `[also: SCS]`

- **Roles + Security Token Service (STS)** for cross-account (trust policy + permission policy; **external ID** for third parties; `aws:PrincipalOrgID`), **resource policies** for direct cross-account access, **permissions boundaries** for delegated role creation, **session policies** (token vending machines for tenants), **ABAC** with tags/session tags, IAM Access Analyzer policy generation and unused access findings, short session durations, MFA conditions.
- **Exam triggers:** "Software as a Service (SaaS) backend gives each tenant scoped temporary access to its Simple Storage Service (S3) prefix" → **token vending machine (AssumeRole + session policy/tags)**. "Vendor needs access to our account securely" → **role with external ID**.

### Data perimeters and external access validation (skill 2.1.4) `[also: SCS]`

- **Data perimeter** = only trusted identities, accessing trusted resources, from expected networks:
  - **Identity perimeter**: **RCPs** and resource policies with `aws:PrincipalOrgID` (deny principals outside org, except AWS service principals via `aws:PrincipalIsAWSService`).
  - **Resource perimeter**: **SCPs** with `aws:ResourceOrgID` (our identities can only access our org's resources) and **VPC endpoint policies** restricting to org resources.
  - **Network perimeter**: `aws:SourceVpce`/`aws:SourceVpc`/`aws:SourceIp` conditions in RCPs/resource policies; `aws:ViaAWSService` exceptions.
- **IAM Access Analyzer**: external access findings (org as zone of trust), internal access, unused access, policy validation and **custom policy checks** in pipelines (`CheckNoPublicAccess`, `CheckNoNewAccess`).
- **AWS Verified Access**: zero-trust per-request access to internal apps (identity + device posture; Cedar policies) without Virtual Private Network (VPN).
- **Exam triggers:** "prevent data exfiltration to buckets outside the org even with valid credentials" → **Service Control Policy (SCP) + VPC endpoint policy with `aws:ResourceOrgID`**. "Block access to our resources from outside the org even if misconfigured" → **Resource Control Policy (RCP)**.

### Hybrid and multi-cloud workload identities (skill 2.1.5) `[also: SCS]`

- **IAM Roles Anywhere**: trust anchors (AWS Private CA or external CA), profiles (roles + session policies), workloads exchange X.509 certificates for temporary credentials (credential helper); conditions on certificate attributes; CRLs.
- **OIDC federation** from other clouds' workload identities (e.g., GCP/Azure tokens → `AssumeRoleWithWebIdentity`), **EKS Hybrid Nodes/Elastic Container Service (ECS) Anywhere** roles, Systems Manager (SSM) hybrid activations.
- **Exam triggers:** "on-prem/other-cloud servers call AWS Application Programming Interfaces (APIs) without long-term keys" → **Roles Anywhere** (cert-based) or **OIDC federation**.

---

## Task 2.2: Encryption and key management

### Encryption at rest with KMS customer managed keys (skill 2.2.1) `[also: SCS]`

- **Customer managed keys**: key policies (separate admins/users, `kms:ViaService`, encryption context conditions), grants, **automatic rotation** (90–2,560 days, default 365; on-demand rotation), multi-Region keys (Disaster Recovery [DR], global tables, client-side encryption across Regions), cross-account use (key policy + IAM), aliases, tags (ABAC), deletion waiting period, imported material/custom key stores (CloudHSM, External Key Store [XKS]) when required.
- **Service patterns**: S3 Server-Side Encryption with KMS keys (SSE-KMS) with **Bucket Keys** (cost/throughput), Elastic Block Store (EBS) encryption by default, Relational Database Service (RDS)/Aurora (at creation; snapshot copy to encrypt), DynamoDB Customer Master Key (now 'customer managed key') (CMK), per-tenant keys, Secrets Manager/Parameter Store, CloudWatch Logs, Backup vaults, cross-account backup copies (destination key).
- **Exam triggers:** "auditable key use, cross-account sharing of encrypted snapshots" → **customer managed keys**. "Encrypted data must be decryptable in DR Region without cross-Region calls" → **multi-Region keys**.

### Encryption in transit and certificate management (skill 2.2.2) `[also: SCS]`

- **TLS 1.3** support: ALB/Network Load Balancer (NLB) security policies (`ELBSecurityPolicy-TLS13-1-2-2021-06`, TLS 1.3-only policies, Federal Information Processing Standards [FIPS] and **post-quantum hybrid** policies), CloudFront (TLS 1.3 to viewers; security policies), API Gateway TLS policies, S3 `s3:TlsVersion` condition, AWS service endpoints (TLS 1.2+ required; TLS 1.3 broadly supported).
- **ACM**: public certs (Domain Name System [DNS] validation, auto-renew; CloudFront certs in us-east-1), **exportable public certificates** (paid) for EC2/on-prem, private certs via Private CA.
- **AWS Private CA**: private PKI (root/subordinates, general vs short-lived mode, CRL/OCSP), **mutual TLS (mTLS)** for services (ALB mTLS, API Gateway mTLS, VPC Lattice/Service Connect TLS), IoT, Roles Anywhere trust anchor; cross-account via RAM.
- **Exam triggers:** "mutual TLS between [microservices](00-architecture-basics.md#microservices-and-service-mesh) with internal certificates" → **Private CA + Service Connect/Lattice/ALB mTLS**. "Enforce TLS 1.3 on public endpoints" → **Elastic Load Balancing (ELB)/CloudFront security policies**.

### Dedicated HSMs (skill 2.2.3) `[also: SCS]`

- **AWS CloudHSM**: single-tenant FIPS 140-3 Level 3 Hardware Security Module (HSM) clusters in your VPC (≥ 2 HSMs across Availability Zones [AZs] for High Availability [HA]), you manage users/keys (AWS can't access), PKCS#11/JCE/CNG/OpenSSL; TLS offload, Oracle Transparent Data Encryption (TDE), code/document signing, custom key store for KMS; backups to S3 (encrypted), cross-Region backup copy for DR.
- **When**: regulations requiring dedicated hardware/sole control, specific HSM APIs, keys exportable under your control. Otherwise KMS (also FIPS 140-3 Level 3 validated HSMs) is simpler.
- **Exam triggers:** "regulator mandates single-tenant HSM with customer-exclusive control and KMS integration" → **CloudHSM + KMS custom key store**.

### Post-quantum cryptography (skill 2.2.4)

- **Threat**: "**harvest now, decrypt later**": adversaries capture encrypted traffic today to decrypt with future quantum computers; long-lived sensitive data is at risk. Signatures relying on RSA/ECC could also be forged in the future.
- **Algorithms (National Institute of Standards and Technology [NIST] standards)**: **ML-KEM** (FIPS 203, key encapsulation) for key exchange; **ML-DSA** (FIPS 204) for digital signatures; Stateless Hash-Based Digital Signature Algorithm [SLH-DSA] (hash-based signatures).
- **AWS support**:
  - **Hybrid post-quantum TLS** (classical Elliptic Curve Diffie-Hellman Ephemeral [ECDHE] + **ML-KEM**) on AWS service endpoints such as **AWS KMS, ACM, Secrets Manager** (and expanding), and in **s2n-tls**/AWS Software Development Kits [SDKs] (opt-in configuration in clients), plus **post-quantum TLS security policies** for ALB/NLB/CloudFront where available.
  - **AWS KMS ML-DSA keys**: create asymmetric KMS keys with key spec **ML_DSA_44/65/87** for **post-quantum signing/verification** (`Sign`/`Verify`), e.g., firmware/code signing, document signing, JSON Web Token (JWT) signing.
- **Strategy**: inventory cryptography (what uses RSA/ECC, data lifetime), prioritize long-lived secrets and data in transit over untrusted networks, enable **hybrid** Post-Quantum (PQ) TLS (keeps classical security if PQ algorithms prove weak), adopt **crypto agility** (abstract algorithms, rotate keys/certs easily), use ML-DSA for new signing needs where verifiers support it, test performance (larger keys/signatures), follow NIST/agency timelines.
- **Exam triggers:** "protect data in transit against future quantum decryption" → **hybrid PQ TLS (ML-KEM) on endpoints/SDKs**. "Sign firmware with quantum-resistant signatures managed by AWS" → **KMS ML-DSA keys**.

---

## Task 2.3: Multi-account governance and compliance

### Organizational structures and landing zones (skill 2.3.1) `[also: SCS]`

- **AWS Organizations** Organizational Unit (OU) design (Security: Log Archive + Security Tooling; Infrastructure: network, shared services; Workloads: Prod/Non-Prod; Sandbox; Policy Staging; Suspended), management account kept minimal, delegated administrators.
- **AWS Control Tower**: landing zone, **controls** (preventive SCP/RCP, detective Config, proactive hooks), **Account Factory** (standardized accounts via Service Catalog), **Account Factory for Terraform (AFT)**, **Account Factory Customization** blueprints, **Customizations for Control Tower (CfCT)**, Region deny, [drift](00-architecture-basics.md#model-monitoring) detection, enrolling existing accounts.
- **Exam triggers:** "self-service, compliant account provisioning with baseline networking and security" → **Control Tower Account Factory (+ Account Factory Customization [AFC]/AFT customization)**.

### Centralized logging and configuration management incl. AI (skill 2.3.2) `[also: SCS]`

- **CloudTrail organization trail** → Log Archive S3 (Object Lock, KMS, validation); **CloudTrail Lake** for Structured Query Language (SQL); data events where needed.
- **AWS Config** recorders in all accounts/Regions + **aggregator** in Security account; conformance packs.
- **GuardDuty**, **Security Hub** (delegated admin, cross-Region aggregation, central configuration), **Security Lake** (Open Cybersecurity Schema Framework [OCSF] [data lake](00-architecture-basics.md#data-lake-and-lakehouse), subscribers), **CloudWatch Logs** centralization (cross-account subscriptions/observability).
- **AI model invocation logging**: enable **Bedrock model invocation logging** (prompts/responses/metadata to CloudWatch Logs and/or S3) in each account, centralize into the log archive (S3 replication or cross-account delivery), protect with KMS and **CloudWatch Logs data protection** (mask Personally Identifiable Information [PII]), retention policies; CloudTrail captures Bedrock/AgentCore API calls; **AgentCore Observability** [traces](00-architecture-basics.md#observability).
- **Exam triggers:** "auditors need all prompts/responses of GenAI apps across accounts, PII masked" → **Bedrock invocation logging → central logs with data protection policies**.

### Cross-account resource sharing (skill 2.3.3) `[also: ANS]`

- **AWS RAM**: share **Transit Gateways**, VPC subnets, Resolver rules, prefix lists, [IP Address Manager [IPAM]](00-architecture-basics.md#cidr-planning-and-ipam) pools, Network Firewall policies, Private CAs, License Manager configs, Capacity Reservations, Glue catalogs, Aurora clusters, **VPC Lattice service networks**; org-only sharing; customer managed permissions.
- **Transit Gateway** shared via RAM; attachments from workload accounts accepted (auto-accept within org); centralized route tables owned by network account.
- **Exam triggers:** "network team owns Transit Gateway (TGW); workload accounts attach their Virtual Private Clouds (VPCs)" → **share TGW via RAM**.

### SCPs and RCPs (skill 2.3.4) `[also: SCS]`

- **SCPs**: max permissions for principals (Region deny, protect security services, deny leaving org, deny root, enforce IMDSv2/encryption/tags, restrict instance types and Bedrock models); not for management account/service-linked roles.
- **RCPs**: max permissions on resources (S3, STS, KMS, Simple Queue Service [SQS], Secrets Manager…): org-only access, TLS enforcement, deny external role assumption, encryption requirements.
- **[Declarative](00-architecture-basics.md#declarative-vs-imperative) policies** for EC2/VPC configuration baselines (block public Amazon Machine Images [AMIs]/snapshots, Instance Metadata Service version 2 [IMDSv2] defaults, VPC Block Public Access).
- **Exam triggers:** "deny use of non-EU Regions except global services" → **SCP with `aws:RequestedRegion` + `NotAction`**. "Ensure our S3 data can't be accessed by external principals org-wide" → **RCP**.

### Automated compliance monitoring (skill 2.3.5) `[also: SCS, SOA]`

- **AWS Config rules** (managed/custom/Guard; proactive mode), **organization conformance packs**, auto-remediation via SSM Automation, aggregators.
- **AWS Security Hub CSPM**: standards (FSBP, Center for Internet Security [CIS], Payment Card Industry Data Security Standard [PCI DSS], NIST 800-53), security score, automation rules, cross-account/Region aggregation, integrations (GuardDuty, Inspector, Macie, Access Analyzer, Config); central configuration policies.
- **Exam triggers:** "continuous CIS compliance across all accounts with dashboards" → **Security Hub CSPM CIS standard (delegated admin)**.

### Vulnerability scanning and patching (skill 2.3.6) `[also: SCS, SOA]`

- **Amazon Inspector** (Elastic Compute Cloud [EC2] agent/agentless, Elastic Container Registry [ECR] continuous, Lambda code/deps, CI/CD scans, network reachability, Software Bill of Materials [SBOM], CIS assessments) org-wide via delegated admin.
- **Systems Manager Patch Manager** (patch baselines, **patch policies** via Quick Setup across accounts/Regions, maintenance windows, compliance reporting); immutable patterns (Image Builder pipelines + Auto Scaling group [ASG] instance refresh) for golden images.
- **Exam triggers:** "patch all EC2 across 100 accounts weekly and report compliance" → **Patch Manager patch policies (Quick Setup)**.

---

## Task 2.4: Compliance requirements

### Data protection requirements (skill 2.4.1) `[also: SCS]`

- **Encryption** at rest (KMS CMKs, CloudHSM) and in transit (TLS, mTLS, Media Access Control Security [MACsec]/Internet Protocol Security [IPsec]), **access controls** (least privilege, ABAC, Lake Formation fine-grained, S3 Block Public Access, data perimeter), **audit logging** (CloudTrail data events, S3 access logs, database audit logs, Bedrock invocation logs), **data discovery/classification** (Macie), **masking** (CloudWatch Logs/SNS data protection, Guardrails), **backups/immutability** (Backup Vault Lock, Object Lock), **retention/deletion** (lifecycle, Time To Live [TTL], Iceberg deletes for right-to-erasure).

### Regulatory and sovereignty requirements (skill 2.4.2)

- **Data sovereignty controls**: keep data and processing in approved jurisdictions (Region selection + SCP Region deny + Control Tower Region deny), **customer-controlled keys** (CMKs with restrictive policies, **CloudHSM** or **External Key Store** so keys remain outside AWS/under your sole control), **AWS Nitro System** isolation (no AWS operator access to customer workloads), access transparency/logging, dedicated infrastructure (Dedicated Hosts, Outposts, Local Zones) where required; **AWS European Sovereign Cloud** for EU sovereignty needs (separate infrastructure operated in the EU); AWS Digital Sovereignty Pledge controls; compliance programs via Artifact.
- **Exam triggers:** "regulator requires keys never stored in AWS" → **XKS**. "Workloads must remain on-prem but use AWS services" → **Outposts**. "No resources outside Germany" → **SCP Region deny (eu-central-1) + data residency controls**.

### Audit trails incl. AI services (skill 2.4.3)

- **CloudTrail** (org trail, data events, Insights, **CloudTrail Lake** with long retention and immutable event data stores), **Config** history, **Bedrock**: CloudTrail logs control-plane and runtime API calls (e.g., `InvokeModel`, `Converse`, guardrail changes, model access grants); **model invocation logging** records content for audit; **AgentCore** API calls and Observability traces; **SageMaker** lineage and Model Cards; S3 Object Lock for log immutability; log integrity validation; access logging of who read audit data.
- **Exam triggers:** "prove who changed a guardrail and what prompts were sent to a model" → **CloudTrail (guardrail changes) + Bedrock invocation logging**.

### Data residency controls (skill 2.4.4)

- **Region-specific deployments** ([Infrastructure as Code [IaC]](00-architecture-basics.md#infrastructure-as-code-and-policy-as-code) parameterized per Region; StackSets targeted Regions), **SCP Region deny**, opt-in Regions management, **disable cross-Region replication** where prohibited (or replicate only within jurisdiction), restrict **cross-Region [inference profiles](00-architecture-basics.md#foundation-models-and-inference)** to geography-specific profiles (e.g., EU profiles keep Bedrock inference within EU Regions) or use in-Region on-demand only, CloudFront geo restrictions, S3 bucket policies denying replication configuration changes, Config rules detecting resources in unapproved Regions, Database Migration Service (DMS)/DataSync destinations restricted, backups/copies only to approved Regions.
- **Exam triggers:** "Bedrock usage must keep data in the EU while scaling" → **EU geographic cross-Region inference profile**. "Prevent anyone from configuring replication to non-EU Regions" → **SCP/RCP conditions**.

### Evidence collection and reporting (skill 2.4.5) `[also: SCS]`

- **AWS Artifact** (AWS compliance reports: System and Organization Controls [SOC], Payment Card Industry [PCI], ISO, FedRAMP; agreements like Business Associate Addendum [BAA]), **AWS Audit Manager** (continuous evidence mapped to frameworks; assessment reports), Security Hub/Config reports, CloudTrail Lake queries, Backup Audit Manager reports.
- **Exam triggers:** "auditors need AWS's ISO certificate" → **Artifact**. "Automated evidence for our SOC 2 controls" → **Audit Manager**.

### Risk assessment and threat modeling (skill 2.4.6)

- **Threat modeling**: identify assets, data flows, trust boundaries; enumerate threats (**STRIDE**), rate risk (likelihood × impact), define mitigations, validate; tools: **Threat Composer** (AWS open-source threat modeling tool), Well-Architected security pillar reviews, AWS Security Reference Architecture.
- **Mitigation mapping**: spoofing → strong auth/MFA/mTLS; tampering → integrity (signing, Object Lock), least privilege; repudiation → logging/CloudTrail; information disclosure → encryption, access control, data perimeter; denial of service → Shield/Web Application Firewall (WAF)/autoscaling/throttling; elevation of privilege → boundaries, SCPs, IAM Access Analyzer.
- **Continuous risk assessment**: Security Hub scores, Inspector risk scores, GuardDuty, Trusted Advisor, Resilience Hub (resilience risk), Fault Injection Service (FIS) experiments, penetration tests (AWS Security Agent/third party).
- **Exam triggers:** "systematically identify threats in a new architecture before build" → **threat modeling (STRIDE, Threat Composer)**.

---

## Task 2.5: Security and responsible AI controls

### Content filtering and compliance for GenAI (skill 2.5.1) `[also: AIP, SCS]`

- **Amazon Bedrock Guardrails**: content filters (text/image), **prompt attack** detection, **denied topics**, word filters, **sensitive information filters** (block/mask PII, regex), **contextual grounding** (hallucination reduction), **Automated Reasoning checks** (verify responses against formal policy rules); input/output, versions; **`ApplyGuardrail`** for any model; enforce with IAM condition `bedrock:GuardrailIdentifier`; metrics/logging of interventions.
- **Compliance controls**: model allow-lists (SCP), Region/geography controls, invocation logging + retention, PII redaction before indexing, evaluations for bias/toxicity, Model Cards, human review.
- **Exam triggers:** "block financial advice and mask account numbers in responses across all apps" → **Guardrails (denied topics + sensitive info) enforced by IAM condition**.

### Access controls for generative and agentic AI (skill 2.5.2) `[also: AIP]`

- **Amazon Bedrock AgentCore Identity**: **inbound authentication** (who can invoke an agent: IAM SigV4 or OAuth/JWT from Cognito/Okta/Entra ID), **outbound credential management** (secure **token vault** for OAuth tokens/API keys; agents call tools **on behalf of users** with user-consented, scoped tokens, or as themselves with workload identity), integration with Gateway and Runtime; audit via CloudTrail.
- **Other controls**: least-privilege IAM for agent execution roles and each tool (Lambda roles), AgentCore **Policy** on tool calls, Bedrock Agents user confirmation/return of control, KB metadata filtering per user entitlements, Verified Permissions for app-level decisions, session isolation, [quotas](00-architecture-basics.md#service-quotas-and-capacity-planning)/throttling.
- **Exam triggers:** "agent must access each user's calendar and CRM with that user's permissions" → **AgentCore Identity (OAuth on behalf of user)**.

### Human oversight and approval workflows (skill 2.5.3)

- **AWS Step Functions** human-in-the-loop: `.waitForTaskToken` task sends the token to an approver (email via Simple Notification Service [SNS] with approve/reject links → API Gateway → Lambda → `SendTaskSuccess`/`SendTaskFailure`), timeouts/escalation, audit trail in execution history; agent proposes action → workflow pauses → human approves → execute.
- **Other mechanisms**: Bedrock Agents **user confirmation** and **return of control**, **Amazon Augmented AI (A2I)** human review loops for low-confidence outputs, CodePipeline manual approval for AI model/prompt releases, SSM Change Manager approvals for operational actions.
- **Exam triggers:** "AI agent may draft refunds but a manager must approve before execution, with an audit trail" → **Step Functions task token approval**.

---

## Gotchas and exam traps

- **Identity Center + SCIM** for workforce; **Cognito** for customers; **Pod Identity** for EKS; **Roles Anywhere** for on-prem/other clouds.
- Data perimeter = **SCP (resource org) + RCP (principal org) + VPC endpoint policies**.
- **CloudHSM/custom key store/XKS** only when regulation demands; KMS otherwise.
- Post-Quantum Cryptography (PQC): **ML-KEM** = key exchange (hybrid TLS), **ML-DSA** = signatures (KMS keys).
- SCPs don't affect the management account; RCPs constrain resources.
- Bedrock **invocation logging** is off by default; CloudTrail doesn't contain prompt content.
- Residency for Bedrock: **geographic inference profiles**.
- Artifact = AWS's reports; Audit Manager = your evidence.
- Human approval = **Step Functions task token**.
- AgentCore Identity = inbound auth + outbound on-behalf-of credentials.

## Quick-recall summary

- **Identity**: Identity Center (SAML/OIDC/SCIM), Cognito (OAuth flows, identity pools), Pod Identity, roles/STS/external IDs/boundaries/session policies/ABAC, data perimeter (SCP/RCP/endpoint policies), Access Analyzer, Verified Access, Roles Anywhere.
- **Encryption**: KMS CMKs (rotation, multi-Region, policies), TLS 1.3/ACM/Private CA/mTLS, CloudHSM, post-quantum (ML-KEM hybrid TLS, ML-DSA KMS keys, crypto agility).
- **Governance**: Organizations/Control Tower/Account Factory, centralized logging incl. Bedrock invocation logs, RAM/TGW sharing, SCPs/RCPs/declarative, Config/Security Hub CSPM, Inspector/Patch Manager.
- **Compliance**: data protection, sovereignty (Region controls, XKS/CloudHSM, Outposts, European Sovereign Cloud), audit trails for AI, residency (Region-specific deployments, geographic inference profiles), Artifact/Audit Manager, threat modeling (STRIDE, Threat Composer).
- **Responsible AI**: Guardrails, AgentCore Identity, Step Functions human approval, A2I.
