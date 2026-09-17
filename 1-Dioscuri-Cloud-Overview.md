<!-- DeepWiki source=rmems/Dioscuri-Cloud branch=main locale=en commit=b3f3b6c8 generated_at=2026-07-07T15:16:06.975181  mirrored_by=Grok Build: Grok 4.5 (high) -->

# Dioscuri-Cloud Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md)
- [docs/certification-lab-map.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/certification-lab-map.md)
- [docs/provider-comparison.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/provider-comparison.md)
- [docs/repository-structure.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/repository-structure.md)
- [docs/schemas/examples/experiment-manifest.example.json](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/examples/experiment-manifest.example.json)
- [docs/schemas/experiment-manifest.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md)
- [experiments/vultr/2026-05-27-serverless-inference-credit-sprint.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/experiments/vultr/2026-05-27-serverless-inference-credit-sprint.md)
- [experiments/vultr/2026-05-28-quantization-queue/queue.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/experiments/vultr/2026-05-28-quantization-queue/queue.md)
- [providers/ibm/bootstrap.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/ibm/bootstrap.md)

</details>



Dioscuri-Cloud is a technical infrastructure lab designed for executing cloud-based Machine Learning (ML) experiments, specifically supporting the **SAAQ (Spiking Adaptive Activity Quantization)** research framework. While the core SAAQ implementation resides in the `rmems/corinth-canal` repository, Dioscuri-Cloud serves as the operational layer for managing reproducible experiments across a multi-provider cloud landscape [README.md:1-6](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).

The repository focuses on high-transparency operations, maintaining a strict cost ledger, documenting provider-specific runbooks, and ensuring all cloud activities are bounded by clear setup and teardown protocols [README.md:7-13](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).

> **2026-08/09 pivot — cloud AI training setup.** The repo's active program is setting up cloud AI training on student/free credits: object storage, a CUDA training image, GPU nodes, managed training jobs (SageMaker / Azure ML), cost tracking, and an HCP Terraform control plane. Training *implementation* lives in [`rmems/agoge-forger`](https://github.com/rmems/agoge-forger) (Typer CLI `agoge` → `agoge_forger.cli:app`; TRL SFTTrainer + PEFT + bitsandbytes QLoRA); Dioscuri-Cloud owns **reproducible cloud infra, runbooks, and experiment records** — Terraform, cloud jobs, costs, provider runbooks, the training image, S3, and the cost ledger. **Agoge is a separate training repo, not part of this codebase.** Upstream data comes from `synthetic-factory` / `operation-prometheus`. As of this refresh the training path is **infra-first readiness**: CUDA image, S3 bucket env, SageMaker execution role + ECR, and a fail-closed bootstrap preflight are code-complete on `main` but **not applied — no live bucket/role/image exists and no cloud training run has completed** (see [Experiments and Run Records](5-Experiments-and-Run-Records)).

### System Relationship Diagram

The following diagram illustrates the relationship between the research runtime, the cloud operations layer, and the multi-provider execution targets.

**System Architecture and Integration**
```mermaid
graph TD
    subgraph "Natural Language Space (Planning)"
        [Linear_Issue] --> [GitHub_PR]
        [GitHub_PR] --> [cost-ledger.md]
    end

    subgraph "Code Entity Space (Implementation)"
        subgraph "rmems/corinth-canal (Runtime)"
            [saaq_latent_calibration.rs] --> [run_manifest.json]
            [saaq_latent_calibration.rs] --> [summary.json]
        end

        subgraph "rmems/Dioscuri-Cloud (Ops)"
            [experiment-manifest.md] -- "Envelopes" --> [run_manifest.json]
            [infra/terraform/] -- "Provisions" --> [Cloud_Resources]
            [providers/] -- "Runbooks" --> [Cloud_Resources]
        end
    end

    subgraph "Cloud Provider Space (Execution)"
        [Cloud_Resources] --> [OCI_ARM_Compute]
        [Cloud_Resources] --> [IBM_COS]
        [Cloud_Resources] --> [AWS_S3_SageMaker]
        [Cloud_Resources] --> [Vultr_Serverless]
    end
```
Sources: [README.md:1-6](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md), [docs/schemas/experiment-manifest.md:84-95](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md), [docs/repository-structure.md:1-4](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/repository-structure.md)

---

## Core Principles

The laboratory operates under a set of strict constraints to maintain security and fiscal responsibility:

*   **Run Discipline**: Every cloud execution must be associated with a Git commit SHA, a model slug, an estimated cost, and a verified teardown confirmation [README.md:50-64](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).
*   **Cost Accountability**: All billable work requires a corresponding entry in `cost-ledger.md` before resources are created [docs/repository-structure.md:14](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/repository-structure.md).
*   **Security Boundaries**: The repository strictly forbids the commitment of API keys, Terraform state files, account IDs, or model weights [README.md:15-20](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md), [docs/repository-structure.md:26-31](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/repository-structure.md).

For details on how these principles are enforced through directory layout and commit rules, see [Repository Structure and Conventions](1.1-Repository-Structure-and-Conventions).

---

## SAAQ and corinth-canal Integration

Dioscuri-Cloud provides a "provider-neutral envelope" for SAAQ experiments. While `corinth-canal` generates runtime-specific artifacts like `run_manifest.json`, Dioscuri-Cloud uses a standardized `experiment-manifest.md` schema to track cloud-specific metadata such as `instance_type`, `gpu_type`, and `actual_cost_usd` [docs/schemas/experiment-manifest.md:1-32](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md). This schema aligns with `corinth-canal` labels for `telemetry_source` (e.g., `synthetic`, `csv_re4`) and `model_family` (e.g., `Olmoe`, `Gemma4`) [docs/schemas/experiment-manifest.md:21,51]().

For details on the manifest schema and artifact storage strategy, see [SAAQ and the corinth-canal Integration](1.2-SAAQ-and-the-corinth-canal-Integration).

---

## Multi-Provider Strategy

The repository manages a diverse set of cloud providers, each assigned a specific role based on their strengths and available credits [docs/provider-comparison.md:5-15](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/provider-comparison.md).

| Provider | Primary Role | Key Services |
| :--- | :--- | :--- |
| **Oracle Cloud** | Free tier (promo credits **exhausted 2026-08-20**) | ARM Compute, VCN, RAG backends [README.md:44](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md) |
| **IBM Cloud** | Research & AI (promo credits **exhausted 2026-08-20**) | watsonx.ai, Cloud Object Storage [README.md:43](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md) |
| **AWS / Azure** | **Cloud AI training setup (active)** | SageMaker training jobs, S3 training bucket, ECR, CUDA image, Azure ML, Blob Storage [README.md:40-41](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md) |
| **Vultr** | Closeout-Only | Serverless Inference (1.6M+ tokens consumed) [experiments/vultr/2026-05-27-serverless-inference-credit-sprint.md:26](https://github.com/rmems/Dioscuri-Cloud/blob/main/experiments/vultr/2026-05-27-serverless-inference-credit-sprint.md) |

**Provider Selection Logic**
```mermaid
graph TD
    [Start_Experiment] --> [Check_Local_Baseline]
    [Check_Local_Baseline] --> [Select_Provider]
    [Select_Provider] --> |"Always-on / Rust"| [Oracle_Cloud_OCI]
    [Select_Provider] --> |"watsonx / Synthetic_Data"| [IBM_Cloud]
    [Select_Provider] --> |"MLOps_Certification"| [AWS_Azure_GCP]
    [Select_Provider] --> |"Short_Inference_Sprint"| [Vultr_Inactive]

    subgraph "Code_References"
        [Oracle_Cloud_OCI] --- [providers/oracle/README.md]
        [IBM_Cloud] --- [providers/ibm/bootstrap.md]
        [Vultr_Inactive] --- [experiments/vultr/2026-05-27-serverless-inference-credit-sprint.md]
    end
```
Sources: [README.md:35-48](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md), [docs/provider-comparison.md:16-28](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/provider-comparison.md), [experiments/vultr/2026-05-28-quantization-queue/queue.md:40-53](https://github.com/rmems/Dioscuri-Cloud/blob/main/experiments/vultr/2026-05-28-quantization-queue/queue.md), [docs/certification-lab-map.md:17-28](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/certification-lab-map.md)

For a detailed comparison of provider selection criteria and current credit status, see [Provider Strategy and Comparison](1.3-Provider-Strategy-and-Comparison).

---

## Child Sections

*   **[Repository Structure and Conventions](1.1-Repository-Structure-and-Conventions)**: Detailed layout of `providers/`, `experiments/`, and `infra/terraform/` directories, including commit rules and security boundaries.
*   **[SAAQ and the corinth-canal Integration](1.2-SAAQ-and-the-corinth-canal-Integration)**: Technical details on the `experiment-manifest.md` schema and how it acts as an envelope for `corinth-canal` runtime data.
*   **[Provider Strategy and Comparison](1.3-Provider-Strategy-and-Comparison)**: Deep dive into the credit-based scheduling, provider-specific roles (e.g., Oracle for always-on, IBM for watsonx), and the Vultr closeout status.

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Devin DeepWiki (`rmems/Dioscuri-Cloud` @ `b3f3b6c8`, generated 2026-07-07T15:16:06.975181) · package tip `fe20c7e`*
*DeepWiki: https://app.devin.ai/wiki/rmems/Dioscuri-Cloud?branch=main*
