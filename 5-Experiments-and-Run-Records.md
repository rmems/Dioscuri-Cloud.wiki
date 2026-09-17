<!-- DeepWiki source=rmems/Dioscuri-Cloud branch=main locale=en commit=b3f3b6c8 generated_at=2026-07-07T15:16:06.975181  mirrored_by=Grok Build: Grok 4.5 (high) -->

# Experiments and Run Records

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md)
- [docs/artifact-storage-plan.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/artifact-storage-plan.md)
- [docs/schemas/examples/experiment-manifest.example.json](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/examples/experiment-manifest.example.json)
- [docs/schemas/experiment-manifest.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md)
- [providers/ibm/bootstrap.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/ibm/bootstrap.md)

</details>



This section provides an overview of the experiment lifecycle within `Dioscuri-Cloud`. Experiments in this repository serve as the cloud operations layer for the SAAQ (Spiking Adaptive Activity Quantization) research conducted in `rmems/corinth-canal`. The focus is on reproducibility, cost accountability, and strict teardown discipline across multiple cloud providers.

## Experiment Directory Structure

The `experiments/` directory is organized by provider and experiment type. It acts as a durable record of execution plans, run logs, and closeout reports [README.md:28-28](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).

*   **Provider-Specific Records**: Directories such as `experiments/vultr/` or `experiments/oracle/` contain historical run data and closeout templates.
*   **Smoke Tests**: Infrastructure validation tests provide a baseline for validating provider integrations (e.g., storage and IAM) before scaling to expensive GPU resources.
*   **Queues and Matrices**: Files like `queue.md` document the bounded run plans and status of multiple related experiments, tracking items from queued to succeeded or skipped.

Sources: [README.md:22-31](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md), [docs/artifact-storage-plan.md:29-30](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/artifact-storage-plan.md)

## Experiment Manifest Schema

Every experiment run is governed by a provider-neutral manifest schema defined in `docs/schemas/experiment-manifest.md`. This schema ensures that metadata remains consistent whether the run is performed on AWS, GCP, or a local runner. It is designed to be human-readable and JSON-friendly [docs/schemas/experiment-manifest.md:3-5](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md).

### Core Manifest Fields
| Field | Purpose |
|---|---|
| `run_id` | Unique slug or timestamped ID [docs/schemas/experiment-manifest.md:16-16](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md). |
| `git_commit_sha` | The specific version of the code executed [docs/schemas/experiment-manifest.md:17-17](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md). |
| `telemetry_source` | Label for the data source (e.g., `synthetic`, `csv_re4`) [docs/schemas/experiment-manifest.md:21-21](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md). |
| `artifact_uris` | Array of full URIs (`s3://`, `gs://`, `https://`) to produced data [docs/schemas/experiment-manifest.md:30-30](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md). |
| `teardown_confirmed` | Boolean flag requiring evidence of resource deletion [docs/schemas/experiment-manifest.md:31-31](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md). |

For a deep dive into the schema and storage layout, see **[Experiment Manifest Schema and Artifact Storage](5.1-Experiment-Manifest-Schema-and-Artifact-Storage)**.

Sources: [docs/schemas/experiment-manifest.md:12-32](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md), [docs/schemas/examples/experiment-manifest.example.json:1-38](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/examples/experiment-manifest.example.json)

## Run Discipline and Artifact Storage

`Dioscuri-Cloud` enforces a strict run discipline to prevent "orphaned" cloud resources and unrecorded costs. Every cloud run must include the Git commit SHA, model slug, SAAQ version, telemetry source, provider/region, instance type, start/end time, estimated cost, and teardown confirmation [README.md:50-63](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).

### Canonical Storage Layout
Artifacts are stored in a predictable, provider-neutral structure to facilitate downstream ingestion. The pattern generally follows:
`<provider>/<YYYY-MM-DD>/<experiment-slug>/` [docs/artifact-storage-plan.md:17-27](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/artifact-storage-plan.md).

### Data Flow: From Execution to Record
Title: Experiment Artifact and Record Flow
```mermaid
graph TD
    subgraph "Execution Space"
        A["corinth-canal Runtime"] --> B["run_manifest.json"]
        A --> C["summary.json"]
        A --> D["telemetry.csv"]
    end

    subgraph "Cloud Provider Space"
        E["Object Storage (S3/GCS/COS/Spaces)"]
        B -- "upload" --> E
        C -- "upload" --> E
        D -- "upload" --> E
    end

    subgraph "Dioscuri-Cloud Records"
        F["experiments/&lt;provider&gt;/&lt;run-id&gt;.md"]
        G["docs/schemas/experiment-manifest.md"]
        H["cost-ledger.md"]
    end

    E -- "artifact_uris" --> F
    F -- "implements" --> G
    F -- "links to" --> H
```
Sources: [docs/schemas/experiment-manifest.md:84-94](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md), [docs/artifact-storage-plan.md:17-45](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/artifact-storage-plan.md), [README.md:50-63](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md)

## Experiment Families

The repository tracks several families of experiments, ranging from infrastructure preflights to model evaluations.

### Infrastructure Preflights
These validate that a provider's IAM, storage, and networking are correctly configured via Terraform before any compute is provisioned [providers/ibm/bootstrap.md:1-6](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/ibm/bootstrap.md).
*   **No-GPU Smoke Tests**: Validates artifact storage and provider-specific upload commands (e.g., `aws s3 cp`, `ibmcloud cos`) before GPU runs are gated.
*   **Provider Bootstraps**: Documents the initial setup for environments like IBM Cloud or Oracle Cloud [providers/ibm/bootstrap.md:90-103](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/ibm/bootstrap.md).

For details, see **[No-GPU Object Storage Smoke Test](5.3-No-GPU-Object-Storage-Smoke-Test)** and **[HCP, IBM, and Oracle Experiment Records](5.5-HCP-IBM-and-Oracle-Experiment-Records)**.

### GPU Readiness and Execution
Before any GPU-based SAAQ run, a readiness checklist must be satisfied. This includes local baselines, cost estimates, and SKU selection [README.md:65-66](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).
For details, see **[GPU Smoke-Test Readiness and Teardown Runbooks](5.2-GPU-Smoke-Test-Readiness-and-Teardown-Runbooks)**.

### AWS SageMaker Training Smoke — Readiness Record (2026-09)

`experiments/aws/sagemaker-training-smoke.md` (2026-09-07) is a **readiness record for the AWS training-job path**, not a completed run. Status: **BLOCKED — sibling PRs on `main`; nothing applied; no spend.** GitHub issue `rmems/Dioscuri-Cloud#54`, Linear issue `RM-77`.

| Prerequisite | Status |
|---|---|
| S3 training bucket (`terraform/envs/aws-training`, #47) | Merged PR #67 — **on `main`, not applied** — no live bucket |
| SageMaker execution role + ECR repo (`terraform/modules/training_execution`, #61) | Merged PR #68 — **on `main`, not instantiated in `terraform/envs/aws-training`, not applied** — no live role/repo |
| Training image + `providers/aws/training-image-runbook.md` | Same merged PR #68 — runbook and `training/docker/` are on `main`; **image not built/pushed** |
| Fail-closed bootstrap preflight (`scripts/training-bootstrap.sh`, #62) | Merged PR #71 — script is on `main`; optional once live resources exist; would fail closed today |
| Tiny training dataset staged in S3 | Not staged — no live bucket exists yet |

Key discipline rules in the record: do not invent live ARNs/URIs; `terraform validate` passing in CI is not a reviewed `terraform plan`; the local container exercise must happen before the paid SageMaker launch is the first real exercise. At launch, the echoed `SAGEMAKER_JOB_NAME` and commit SHA are recorded in this file and in the manifest `notes` so monitor/teardown don't depend on re-deriving the name.

Source: [experiments/aws/sagemaker-training-smoke.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/experiments/aws/sagemaker-training-smoke.md)

### Historical and Inactive Records
Records of completed or pivoted experiments are maintained for auditing. For example, the Vultr sprint record documents the transition from GPU execution to serverless inference evaluation [README.md:45-45](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md).
For details, see **[Vultr Experiment Records](5.4-Vultr-Experiment-Records)**.

### System Mapping: Experiment Entities
Title: Experiment Entity Association
```mermaid
graph LR
    subgraph "Natural Language Space"
        "Run Record"
        "Cost Entry"
        "Artifact Manifest"
        "Storage Plan"
    end

    subgraph "Code Entity Space"
        RR["experiments/&lt;provider&gt;/&lt;run&gt;.md"]
        CL["cost-ledger.md"]
        EM["docs/schemas/experiment-manifest.md"]
        SP["docs/artifact-storage-plan.md"]
    end

    "Run Record" --- RR
    "Cost Entry" --- CL
    "Artifact Manifest" --- EM
    "Storage Plan" --- SP
```
Sources: [README.md:22-31](https://github.com/rmems/Dioscuri-Cloud/blob/main/README.md), [docs/schemas/experiment-manifest.md:1-12](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/schemas/experiment-manifest.md), [docs/artifact-storage-plan.md:1-5](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/artifact-storage-plan.md)

## Child Pages
*   **[Experiment Manifest Schema and Artifact Storage](5.1-Experiment-Manifest-Schema-and-Artifact-Storage)**: Detailed schema definitions and SAAQ cloud store design.
*   **[GPU Smoke-Test Readiness and Teardown Runbooks](5.2-GPU-Smoke-Test-Readiness-and-Teardown-Runbooks)**: Mandatory gates and evidence requirements for high-cost runs.
*   **[No-GPU Object Storage Smoke Test](5.3-No-GPU-Object-Storage-Smoke-Test)**: Implementation details of the primary provider-gate experiment.
*   **[Vultr Experiment Records](5.4-Vultr-Experiment-Records)**: Post-mortem and closeout data for the Vultr serverless inference sprint.
*   **[HCP, IBM, and Oracle Experiment Records](5.5-HCP-IBM-and-Oracle-Experiment-Records)**: Preflight logs and bootstrap status for active provider environments.

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Devin DeepWiki (`rmems/Dioscuri-Cloud` @ `b3f3b6c8`, generated 2026-07-07T15:16:06.975181) · package tip `fe20c7e`*
*DeepWiki: https://app.devin.ai/wiki/rmems/Dioscuri-Cloud?branch=main*
