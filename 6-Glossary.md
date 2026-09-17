<!-- DeepWiki source=rmems/Dioscuri-Cloud branch=main locale=en commit=b3f3b6c8 generated_at=2026-07-07T15:16:06.975181  mirrored_by=Grok Build: Grok 4.5 (high) -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitlab-ci.yml](https://github.com/rmems/Dioscuri-Cloud/blob/main/gitlab-ci.yml)
- [README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md)
- [cost-ledger.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md)
- [docs/credits/inventory.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md)
- [docs/credits/usage-policy.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md)
- [docs/gitlab/setup.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/gitlab/setup.md)
- [docs/hcp/workspaces.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md)
- [docs/schemas/examples/experiment-manifest.example.json](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/examples/experiment-manifest.example.json)
- [docs/schemas/experiment-manifest.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md)
- [infra/terraform/environments/vultr-dev/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/environments/vultr-dev/README.md)
- [providers/ibm/bootstrap.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/ibm/bootstrap.md)
- [providers/oracle/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/README.md)
- [providers/vultr/credit-closeout.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/vultr/credit-closeout.md)
- [terraform/envs/oracle-dev/main.tf](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf)

</details>



This page provides definitions for codebase-specific terms, abbreviations, and domain concepts used throughout the Dioscuri-Cloud repository. It serves as a technical reference for engineers to understand the relationship between infrastructure code, cost governance, and the SAAQ research framework.

## Core Concepts

### SAAQ (Spiking Adaptive Activity Quantization)
The primary research framework developed in `rmems/corinth-canal`. Dioscuri-Cloud acts as the operational layer for SAAQ, providing the infrastructure to run smoke tests, manage artifact storage, and validate model performance on cloud hardware [README.md:1-6](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).

### Cost Ledger
A mandatory tracking document (`cost-ledger.md`) used to record every cloud change that incurs cost. It requires entries for estimated cost, actual cost, and linkable teardown evidence [cost-ledger.md:1-11](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md). Rules mandate that ledger updates occur in the same PR as billable changes [cost-ledger.md:7-9](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md).

### Run Discipline
A set of mandatory metadata requirements for every cloud experiment, including Git commit SHA, model slug, telemetry source, and teardown confirmation [README.md:50-66](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).

### Experiment Manifest
A provider-neutral schema (`docs/schemas/experiment-manifest.md`) used to document cloud ML runs. It bridges the research vocabulary of `corinth-canal` with cloud operational metadata like `instance_type`, `actual_cost_usd`, and `artifact_uris` [docs/schemas/experiment-manifest.md:1-32](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md).

**Sources:** [README.md:1-6](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md), [cost-ledger.md:1-11](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md), [docs/schemas/experiment-manifest.md:1-32](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md)

---

## Infrastructure & Terraform Terms

### HCP Terraform (HashiCorp Cloud Platform)
The centralized control plane used for infrastructure state management, policy enforcement, and drift detection. It manages the "control plane" logic, while cloud providers (AWS, OCI, IBM) provide the "compute" [docs/hcp/workspaces.md:1-11](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md). The organization name is `Dioscuri-Cloud` [docs/hcp/workspaces.md:14](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).

### Workspace
An isolated environment in HCP Terraform with its own state file and variables. The naming convention follows `dioscuri-cloud-<scope>` [docs/hcp/workspaces.md:24-40](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md). Active workspaces include `dioscuri-cloud-hcp-core`, `dioscuri-cloud-ibm-dev`, and `dioscuri-cloud-oracle-dev` [docs/hcp/workspaces.md:67-72](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).

### Remote State Override
A pattern using `remote_state_override.tf.example` (template for untracked local file) to allow local Terraform execution to point to HCP Terraform workspaces without committing backend configurations to Git.

### Onboarding Skeleton
The initial Terraform control layer located in `infra/terraform/`. It contains provider-neutral modules and environment scaffolds designed to establish the repository's structural conventions [README.md:27](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).

### Common Tags
A standardized set of metadata applied to cloud resources for cost attribution and lifecycle management.
- **`owner`**: The responsible entity (e.g., `rmems`).
- **`linear`**: The associated Linear issue ID (e.g., `#48`).
- **`pr`**: The pull request ID (e.g., `#56`).
- **`teardown_by`**: The scheduled date for resource deletion (e.g., `2026-07-10`).

**Sources:** [terraform/envs/oracle-dev/main.tf:14-25](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf), [docs/credits/usage-policy.md:31-37](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md), [docs/hcp/workspaces.md:12-23](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md)

---

## Code Entity Mapping

### Natural Language to Code Entity Space
The following diagram maps high-level system concepts to their specific implementations and file locations within the codebase.

**System Concept Mapping**
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["CostGovernance"]
        B["CloudInfrastructure"]
        C["ExperimentRecords"]
        D["CICDGates"]
    end

    subgraph "CodeEntitySpace"
        A1["cost-ledger.md"]
        A2["docs/credits/usage-policy.md"]
        A3["docs/credits/inventory.md"]
        
        B1["terraform/envs/oracle-dev/main.tf"]
        B2["terraform/envs/ibm-dev/main.tf"]
        B3["docs/hcp/workspaces.md"]
        
        C1["docs/schemas/experiment-manifest.md"]
        C2["docs/schemas/examples/experiment-manifest.example.json"]
        
        D1[".github/workflows/terraform-validate.yml"]
        D2[".gitlab-ci.yml"]
    end

    A --> A1
    A --> A2
    A --> A3
    B --> B1
    B --> B2
    B --> B3
    C --> C1
    C --> C2
    D --> D1
    D --> D2
```
**Sources:** [README.md:22-31](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md), [docs/hcp/workspaces.md:67-72](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md), [docs/credits/inventory.md:1-10](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md), [.gitlab-ci.yml:1-10](https://github.com/rmems/Dioscuri-Cloud/blob/main/.gitlab-ci.yml)

---

## Provider-Specific Definitions

### Hermes RAG
A RAG (Retrieval-Augmented Generation) and MCP (Model Context Protocol) stack deployed on Oracle Cloud. It consists of a Qdrant vector database (port 6333), an MCP server (port 8000), and an Ollama backend running on an "Always Free" Ampere A1 instance [cost-ledger.md:16](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md), [terraform/envs/oracle-dev/main.tf:106-131](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf).

### Watsonx
IBM Cloud's managed AI and data platform used for synthetic data pipelines, research-agent prototypes, and model evaluation [README.md:43](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md), [docs/credits/inventory.md:17](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md).

### Closeout-Only
A status assigned to providers (specifically Vultr) where all credits have been consumed or expired, and no further resource creation is permitted. Vultr is currently in this status after consuming $237.31 in serverless inference [cost-ledger.md:13-14](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md), [docs/credits/inventory.md:16](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md).

### Always Free Tier
Specific to Oracle Cloud (OCI), this refers to resources like the `VM.Standard.A1.Flex` shape (4 OCPU / 24 GB RAM) and specific storage volumes (up to 200 GB) that do not incur costs even after trial credits expire [cost-ledger.md:16](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md), [terraform/envs/oracle-dev/main.tf:134-141](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf).

### Credit Burn
A strategy to maximize the utility of expiring promotional credits. For example, issue #63 involved deploying multiple `VM.Standard.E5.Flex` instances on OCI to utilize remaining credits before the 2026-06-28 expiry [terraform/envs/oracle-dev/main.tf:168-180](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf), [cost-ledger.md:17](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md).

---

## Technical Data Flow

### Infrastructure Deployment Workflow
The following diagram illustrates the data flow from a developer's local environment through the governance layers to final cloud resource provisioning.

**Infrastructure Provisioning Flow**
```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant Ledger as "cost-ledger.md"
    participant HCP as "HCP Terraform Workspace"
    participant Cloud as "Cloud Provider (OCI/IBM/AWS)"

    Dev->>Ledger: "Add Row (Est. Cost, Linear #, PR #)"
    Dev->>HCP: "terraform plan (Speculative Plan via VCS)"
    Note over Dev, HCP: "CI Validation (.gitlab-ci.yml / GHA)"
    Dev->>HCP: "terraform apply (Manual Trigger)"
    HCP->>Cloud: "Provision oci_core_instance (VM.Standard.A1.Flex)"
    Cloud-->>Dev: "Resource IDs / Public IPs"
    Dev->>Ledger: "Update Actual Cost & Teardown Evidence"
```
**Sources:** [docs/credits/usage-policy.md:16-24](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md), [terraform/envs/oracle-dev/main.tf:137-141](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf), [docs/hcp/workspaces.md:54-61](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md), [.gitlab-ci.yml:29-57](https://github.com/rmems/Dioscuri-Cloud/blob/main/.gitlab-ci.yml)

---

## Resource Reference Table

| Term | Code Pointer | Description |
|---|---|---|
| `effective_region` | [terraform/envs/oracle-dev/main.tf:14-15](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf) | Local variable coalescing `var.region` and `var.location` for OCI compatibility. |
| `operator_cidrs` | [terraform/envs/oracle-dev/main.tf:94](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf) | Input variable defining allowed source IPs for SSH, Qdrant, and MCP server access. |
| `burn_tags` | [terraform/envs/oracle-dev/main.tf:171-179](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf) | Standardized tags for short-lived credit-burn resources. |
| `dioscuri-cloud-hcp-core` | [docs/hcp/workspaces.md:69](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md) | Workspace for control-plane onboarding and shared metadata. |
| `VM.Standard.A1.Flex` | [terraform/envs/oracle-dev/main.tf:141](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf) | Oracle "Always Free" ARM shape used for the Hermes RAG stack. |
| `telemetry_source` | [docs/schemas/experiment-manifest.md:21](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md) | Label for SAAQ telemetry (e.g., `synthetic`, `csv_re4`) aligned with `corinth-canal`. |
| `glrt-` | [docs/gitlab/setup.md:31-40](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/gitlab/setup.md) | Prefix for GitLab runner registration tokens used in the secondary CI pipeline. |
| `saaq_version` | [docs/schemas/experiment-manifest.md:20](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md) | SAAQ version/rule family identifier (e.g., `saaq_v1_5`). |
| `agoge-forger` | [README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md) | `rmems/agoge-forger` — the training implementation repo (Typer CLI `agoge`; TRL SFTTrainer + PEFT + bitsandbytes QLoRA). Dioscuri-Cloud orchestrates it in the cloud but owns no training code. |
| `training/docker/` | [training/docker/Dockerfile](https://github.com/rmems/Dioscuri-Cloud/blob/main/training/docker/Dockerfile) | Pinned CUDA training image (`nvidia/cuda:12.4.1-cudnn-runtime-ubuntu22.04`, torch 2.4.1 cu124). No weights baked in; built locally, pushed to ECR. |
| `training_node` | [terraform/modules/training_node/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/modules/training_node/README.md) | Terraform module: bounded AWS GPU EC2 instance + instance profile. `instance_count` defaults to 0 (fail-closed), max 2. |
| `training_execution` | [terraform/modules/training_execution/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/modules/training_execution/README.md) | Terraform module: SageMaker execution role + ECR image repository (immutable tags, scan-on-push). |
| `aws-training` env | [terraform/envs/aws-training/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/aws-training/README.md) | Terraform env: private versioned S3 training bucket + unattached least-privilege `training/*` IAM policy. Code on `main`, not applied. |
| `metrics.json` | [docs/training/artifact-layout.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/training/artifact-layout.md) | Per-run metrics file (`training/logs/<run_id>/metrics.json`) with `run_id`, `final_step`, `final_loss`, `wall_time_seconds` — required for a run to be comparable from stored artifacts. |
| `index.json` | [docs/training/artifact-layout.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/training/artifact-layout.md) | Optional append-only per-bucket run index (`training/manifests/index.json`); single-writer, rebuildable from per-run manifests. |
| `training-bootstrap.sh` | [docs/training/bootstrap.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/training/bootstrap.md) | One-script fail-closed AWS training preflight: HCP auth → AWS identity → S3 probe → image check → optional GPU dry-run. Provisions nothing. |
| `azure-oidc-preflight.yml` | [.github/workflows/azure-oidc-preflight.yml](https://github.com/rmems/Dioscuri-Cloud/blob/main/.github/workflows/azure-oidc-preflight.yml) | Manual-dispatch workflow proving GitHub Actions → Azure OIDC auth without deploying/mutating any Azure resource. |

**Sources:** [terraform/envs/oracle-dev/main.tf:14-15](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/envs/oracle-dev/main.tf), [docs/hcp/workspaces.md:67-72](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md), [docs/schemas/experiment-manifest.md:14-33](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md), [docs/gitlab/setup.md:20-40](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/gitlab/setup.md)

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Devin DeepWiki (`rmems/Dioscuri-Cloud` @ `b3f3b6c8`, generated 2026-07-07T15:16:06.975181) · package tip `fe20c7e`*
*DeepWiki: https://app.devin.ai/wiki/rmems/Dioscuri-Cloud?branch=main*
