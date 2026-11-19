# AWS Certified Solutions Architect – Professional (SAP-C03) Study Notes

Self-contained study notes for **SAP-C03** (in use from November 17, 2026; SAP-C02 retired November 16, 2026), built from the official exam guide and its in-scope service list. Every term is defined where it's used.

## How to study with this repo

1. **Skim [00-architecture-basics.md](00-architecture-basics.md)**: delivery guarantees, idempotency, durable execution, sagas, multi-tenancy, resilience patterns, hub-and-spoke networking, BGP, IPv6, lakehouses, data perimeters, post-quantum cryptography, threat modeling, 7 Rs, DR strategies, chaos engineering, SLOs, AI architecture. Domain files link back to it.
2. **Work through the five domain files.** Each starts with all official skills (115 in total), then covers every service and pattern: what it is, design choices, trade-offs and **exam triggers** (scenario words → answer). Each ends with gotchas and a quick-recall summary.
3. **Review [06-cheat-sheet.md](06-cheat-sheet.md)** before the exam.
4. **Look up abbreviations in [00-abbreviations-glossary.md](00-abbreviations-glossary.md).** Each is also spelled out on first use in every file; inside brackets the abbreviation uses square brackets.

## Files

| File | Domain | Weight |
|---|---|---|
| [00-architecture-basics.md](00-architecture-basics.md) | The 101 layer for SAP | — |
| [01-architecture-design.md](01-architecture-design.md) | Domain 1: Architecture Design and Implementation Built for the Cloud | 25% |
| [02-security-compliance-governance.md](02-security-compliance-governance.md) | Domain 2: Security, Compliance, and Governance | 25% |
| [03-cost-optimized-architecture.md](03-cost-optimized-architecture.md) | Domain 3: Cost-Optimized Architecture Design | 15% |
| [04-resilience-migration-continuity.md](04-resilience-migration-continuity.md) | Domain 4: Resilience, Migration, and Business Continuity | 15% |
| [05-operational-excellence-automation.md](05-operational-excellence-automation.md) | Domain 5: Operational Excellence and Automation | 20% |
| [06-cheat-sheet.md](06-cheat-sheet.md) | Decision tables, traps, numbers | — |
| [00-abbreviations-glossary.md](00-abbreviations-glossary.md) | A–Z abbreviations | — |

## Overlap tags

`[also: SAA]`, `[also: ANS]`, `[also: DOP]`, `[also: SOA]`, `[also: DVA]`, `[also: SCS]`, `[also: MLA]`, `[also: DEA]`, `[also: AIP]` mark material shared with those exams (and the other repos in this series). SAP goes deeper than all of them; everything is still covered in full here.

## Exam at a glance

- 75 questions (65 scored, 10 unscored), **180 minutes**, passing score **720 / 1000**; multiple choice and multiple response.
- New vs C02: five domains instead of four (standalone **Cost** and **Operational Excellence** domains), generative and agentic AI architecture (Bedrock, AgentCore, RAG), responsible AI controls, post-quantum cryptography, durable Lambda functions, VPC Lattice, AWS Transform for migration/modernization, data perimeters with RCPs.
- Official guide: https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html

> Newer services and features are described as far as AWS's official documentation describes them; check the console for the latest limits.
