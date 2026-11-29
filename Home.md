# Dioscuri-Cloud

![Two paired cloud shapes over a tidy modular infrastructure grid with small balanced resource blocks](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Dioscuri-Cloud?branch=main)

Cloud AI training setup lab: object storage, CUDA training image, GPU nodes, managed training jobs (SageMaker / Azure ML), cost tracking, and an HCP Terraform control plane. Training implementation lives in `rmems/agoge-forger` — this repo owns the cloud infra, runbooks, and experiment records. Also: SAAQ experiment ops (core SAAQ lives in `rmems/corinth-canal`), cost tracking, provider evaluations, and runbooks.

| | |
|--|--|
| **Tip (main)** | `fe20c7e` |
| **DeepWiki commit** | `b3f3b6c8` · 2026-07-07T15:16:06.975181 |
| **Repo** | https://github.com/rmems/Dioscuri-Cloud |
| **Live wiki** | https://github.com/rmems/Dioscuri-Cloud/wiki |
| **DeepWiki** | https://app.devin.ai/wiki/rmems/Dioscuri-Cloud?branch=main |
| **Related** | [corinth-canal](https://github.com/rmems/corinth-canal) (SAAQ core) |

## Attribution

- **Maintained by:** Grok Build: Grok 4.5 (high)
- **Primary outline source:** Devin DeepWiki (Devin AI) — exported and mirrored into this GitHub wiki
- **Package source of truth:** https://github.com/rmems/Dioscuri-Cloud @ `fe20c7e`

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Dioscuri-Cloud Overview](1-Dioscuri-Cloud-Overview) | DeepWiki §1 |
| [Repository Structure and Conventions](1.1-Repository-Structure-and-Conventions) | DeepWiki §1.1 |
| [SAAQ and the corinth-canal Integration](1.2-SAAQ-and-the-corinth-canal-Integration) | DeepWiki §1.2 |
| [Cost Governance and Credit Management](2-Cost-Governance-and-Credit-Management) | DeepWiki §2 |
| [Terraform Infrastructure](3-Terraform-Infrastructure) | DeepWiki §3 |
| [Provider Runbooks](4-Provider-Runbooks) | DeepWiki §4 |
| [Experiments and Run Records](5-Experiments-and-Run-Records) | DeepWiki §5 |
| [Glossary](6-Glossary) | DeepWiki §6 |

## Quick orientation

- **Owns:** provider runbooks, Terraform notes, experiment records, cost ledger
- **Does not own:** core SAAQ implementation (see corinth-canal)
- **Rule:** no secrets, no long GPU jobs without cost estimate + teardown plan

See [Getting Started style overview](1-Dioscuri-Cloud-Overview) and [Cost Ledger](2.1-Cost-Ledger).

## All pages

### [Dioscuri-Cloud Overview](1-Dioscuri-Cloud-Overview)

- [Repository Structure and Conventions](1.1-Repository-Structure-and-Conventions)
- [SAAQ and the corinth-canal Integration](1.2-SAAQ-and-the-corinth-canal-Integration)
- [Provider Strategy and Comparison](1.3-Provider-Strategy-and-Comparison)

### [Cost Governance and Credit Management](2-Cost-Governance-and-Credit-Management)

- [Cost Ledger](2.1-Cost-Ledger)
- [Credit Inventory and Usage Policy](2.2-Credit-Inventory-and-Usage-Policy)

### [Terraform Infrastructure](3-Terraform-Infrastructure)

- [HCP Terraform Workspaces and VCS Integration](3.1-HCP-Terraform-Workspaces-and-VCS-Integration)
- [infra/terraform: Onboarding Skeleton and Environments](3.2-infraterraform-Onboarding-Skeleton-and-Environments)
- [Provider Environment Stacks (terraform/envs/)](3.3-Provider-Environment-Stacks-terraformenvs)
- [Reusable Terraform Modules](3.4-Reusable-Terraform-Modules)
- [CI/CD Pipelines (GitHub Actions and GitLab CI)](3.5-CICD-Pipelines-GitHub-Actions-and-GitLab-CI)

### [Provider Runbooks](4-Provider-Runbooks)

- [Oracle Cloud (OCI) Runbook](4.1-Oracle-Cloud-OCI-Runbook)
- [IBM Cloud and watsonx Runbook](4.2-IBM-Cloud-and-watsonx-Runbook)
- [AWS and Azure Managed ML Runbooks](4.3-AWS-and-Azure-Managed-ML-Runbooks)
- [DigitalOcean, GCP, and Vultr Runbooks](4.4-DigitalOcean-GCP-and-Vultr-Runbooks)

### [Experiments and Run Records](5-Experiments-and-Run-Records)

- [Experiment Manifest Schema and Artifact Storage](5.1-Experiment-Manifest-Schema-and-Artifact-Storage)
- [GPU Smoke-Test Readiness and Teardown Runbooks](5.2-GPU-Smoke-Test-Readiness-and-Teardown-Runbooks)
- [No-GPU Object Storage Smoke Test](5.3-No-GPU-Object-Storage-Smoke-Test)
- [Vultr Experiment Records](5.4-Vultr-Experiment-Records)
- [HCP, IBM, and Oracle Experiment Records](5.5-HCP-IBM-and-Oracle-Experiment-Records)

### [Glossary](6-Glossary)

## Sources

- Package: https://github.com/rmems/Dioscuri-Cloud @ `fe20c7e`
- Devin DeepWiki: `rmems/Dioscuri-Cloud` branch `main`, generated `2026-07-07T15:16:06.975181` from `b3f3b6c8` (mirror of an older tree; content refreshed to tip `fe20c7e` on 2026-09-16)
- DeepWiki UI: https://app.devin.ai/wiki/rmems/Dioscuri-Cloud?branch=main
- Conventions: project `llm-wiki-skill` + `SCHEMA.md`
- Mirrored by: Grok Build: Grok 4.5 (high)

---

*Last updated: 2026-09-16*
*Sources: Devin DeepWiki · refreshed to package tip `fe20c7e`*

## Latest documentation refresh

- [HCP credit closeout](2.2-Credit-Inventory-and-Usage-Policy#hcp-credit-closeout)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Dioscuri-Cloud?branch=main)
- [Repository revision reviewed](https://github.com/rmems/Dioscuri-Cloud/tree/1d7afcf271199588b5526be7e4708e978a6cb8eb)

*Wiki updates by Codex (OpenAI).*
