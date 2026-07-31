<!-- DeepWiki source=rmems/Dioscuri-Cloud branch=main locale=en commit=b3f3b6c8 generated_at=2026-07-07T15:16:06.975181  mirrored_by=Grok Build: Grok 4.5 (high) -->

# Provider Runbooks

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/hcp/workspaces.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md)
- [infra/terraform/environments/vultr-dev/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/environments/vultr-dev/README.md)
- [providers/oracle/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/README.md)
- [providers/oracle/bootstrap.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/bootstrap.md)
- [providers/vultr/credit-closeout.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/vultr/credit-closeout.md)

</details>



This page provides a high-level overview of the provider-specific onboarding and operational runbooks maintained within the `providers/` directory. These runbooks define the "Run Discipline" for Dioscuri-Cloud, ensuring that infrastructure deployment across multiple clouds follows a standardized sequence of provisioning, cost tracking, and teardown.

The repository utilizes a multi-provider strategy where each cloud is assigned a specific role based on its strengths, such as persistent free-tier hosting, managed ML services, or credit-based experimentation.

## Provider Roles and Selection

Dioscuri-Cloud categorizes providers based on their technical capabilities and credit availability. Decision criteria for scheduling work include GPU/inference availability, IAM maturity, and the clarity of teardown procedures.

| Provider Group | Primary Role | Key Services | Status |
| :--- | :--- | :--- | :--- |
| **Oracle Cloud** | Persistent Free-Tier | OCI ARM Compute, VCN, Object Storage | Active |
| **IBM Cloud** | Research & Agents | watsonx.ai, Code Engine, Cloud Object Storage | Active |
| **AWS / Azure** | Managed ML | SageMaker, Azure ML, S3/Blob Storage | Planned |
| **DO / GCP** | Specialized Labs | Vertex AI, Droplets, Object Storage | Planned |
| **Vultr** | Credit Closeout | Serverless Inference (Legacy) | Inactive |

**Sources:** [providers/oracle/README.md:1-27](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/README.md), [docs/hcp/workspaces.md:67-101](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md), [providers/vultr/credit-closeout.md:1-11](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/vultr/credit-closeout.md)

### 4.1 Oracle Cloud (OCI) Runbook
Oracle Cloud is designated for persistent free-tier services, lightweight Rust deployments, and vector/RAG backend exploration [providers/oracle/README.md:1-4](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/README.md).
*   **Key Infrastructure:** Ampere A1.Flex ARM instances, VCN networking, and the `dioscuri-cloud-dev-artifacts` bucket [providers/oracle/bootstrap.md:54-56](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/bootstrap.md).
*   **Operational Focus:** Navigating always-free tier constraints, region-specific quota checks, and manual bucket imports into Terraform [providers/oracle/bootstrap.md:37-65](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/bootstrap.md).
*   **For details, see [Oracle Cloud (OCI) Runbook](4.1-Oracle-Cloud-OCI-Runbook)**.

### 4.2 IBM Cloud and watsonx Runbook
IBM Cloud serves as the primary environment for watsonx.ai research and SAAQ artifact pipelines [docs/hcp/workspaces.md:78-85](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).
*   **Key Infrastructure:** IBM Cloud Object Storage (COS) and the `dioscuri-cloud-ibm-dev` workspace [docs/hcp/workspaces.md:70](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).
*   **Operational Focus:** Integration with `Surrogate_Viz.jl` for artifact visualization and managing IBM-specific environment variables like `IBMCLOUD_API_KEY` [docs/hcp/workspaces.md:70-82](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).
*   **For details, see [IBM Cloud and watsonx Runbook](4.2-IBM-Cloud-and-watsonx-Runbook)**.

### 4.3 AWS and Azure Managed ML Runbooks
These providers are reserved for MLOps primitives and managed ML service testing (SageMaker, Azure ML).
*   **Key Infrastructure:** `dioscuri-cloud-aws-mlops` and `dioscuri-cloud-azure-mlops` workspaces [docs/hcp/workspaces.md:91-92](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).
*   **Operational Focus:** Authentication setup using temporary keys or OIDC roles, and experiment manifest pre-population for teardown evidence [docs/hcp/workspaces.md:128-137](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).
*   **For details, see [AWS and Azure Managed ML Runbooks](4.3-AWS-and-Azure-Managed-ML-Runbooks)**.

### 4.4 DigitalOcean, GCP, and Vultr Runbooks
This group covers secondary providers and historical closeouts.
*   **DigitalOcean:** Bounded GPU smoke tests using the `dioscuri-cloud-do-gpu-smoke` workspace [docs/hcp/workspaces.md:94](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).
*   **GCP:** Managed ML platform practice and artifact storage via `dioscuri-cloud-gcp-artifacts` [docs/hcp/workspaces.md:93](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).
*   **Vultr:** Now **inactive** following the 2026-05-28 credit closeout ($237.31 consumed) [providers/vultr/credit-closeout.md:1-10](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/vultr/credit-closeout.md). The `dioscuri-cloud-vultr-dev` workspace is historical and must not be reactivated without a new issue [infra/terraform/environments/vultr-dev/README.md:1-12](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/environments/vultr-dev/README.md).
*   **For details, see [DigitalOcean, GCP, and Vultr Runbooks](4.4-DigitalOcean-GCP-and-Vultr-Runbooks)**.

## From Natural Language to Code Entities

The following diagrams illustrate how high-level provider strategies translate into specific code structures and HCP Terraform workspaces.

### Provider Workspace Mapping
This diagram bridges the conceptual "Provider Role" to the HCP Terraform workspaces and directory paths.

```mermaid
graph TD
    subgraph "Natural_Language_Strategy"
        A["Persistent_Free_Tier"]
        B["Managed_ML_Labs"]
        C["Artifact_Storage"]
        D["Inactive_Closeout"]
    end

    subgraph "Code_Entity_HCP_Workspaces"
        A --> E["dioscuri-cloud-oracle-dev"]
        E --- E_DIR["terraform/envs/oracle-dev"]
        
        B --> G["dioscuri-cloud-aws-mlops"]
        B --> H["dioscuri-cloud-azure-mlops"]
        
        C --> I["dioscuri-cloud-ibm-dev"]
        I --- I_DIR["terraform/envs/ibm-dev"]
        
        D --> K["dioscuri-cloud-vultr-dev"]
        K --- K_DIR["infra/terraform/environments/vultr-dev"]
    end
```
**Sources:** [docs/hcp/workspaces.md:67-100](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md), [infra/terraform/environments/vultr-dev/README.md:14-20](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/environments/vultr-dev/README.md)

### Provisioning Logic and Variables
This diagram maps the required variables to the provider-specific authentication logic.

```mermaid
graph LR
    subgraph "Input_Variables"
        V1["OCI_PRIVATE_KEY"]
        V2["IBMCLOUD_API_KEY"]
        V3["VULTR_API_KEY"]
    end

    subgraph "Code_Entity_Logic"
        V1 --> L1["providers/oracle/bootstrap.md"]
        V2 --> L2["docs/hcp/workspaces.md"]
        V3 --> L3["infra/terraform/environments/vultr-dev/README.md"]
    end

    subgraph "Operational_State"
        L1 --> S1["Active"]
        L2 --> S2["Active"]
        L3 --> S3["Inactive_Locked"]
    end
```
**Sources:** [providers/oracle/bootstrap.md:37-44](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/bootstrap.md), [docs/hcp/workspaces.md:144-147](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md), [infra/terraform/environments/vultr-dev/README.md:7-12](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/environments/vultr-dev/README.md)

## Operational Requirements
Every provider runbook adheres to the following mandatory rules:
1.  **Cost Accountability:** Every billable action must be recorded in `cost-ledger.md` with an estimate and teardown plan [providers/oracle/bootstrap.md:11](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/bootstrap.md).
2.  **Teardown Discipline:** Inactive providers (like Vultr) must have their API keys revoked and workspaces marked as inactive [providers/vultr/credit-closeout.md:72-82](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/vultr/credit-closeout.md).
3.  **Credential Hygiene:** No secrets, OCIDs, or private keys are permitted in the repository; they must be stored as sensitive variables in HCP Terraform [providers/oracle/bootstrap.md:9-11](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/bootstrap.md), [docs/hcp/workspaces.md:117-118](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md).

**Sources:**
*   [docs/hcp/workspaces.md:1-161](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/workspaces.md)
*   [providers/oracle/README.md:1-54](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/README.md)
*   [providers/oracle/bootstrap.md:1-81](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/oracle/bootstrap.md)
*   [providers/vultr/credit-closeout.md:1-107](https://github.com/rmems/Dioscuri-Cloud/blob/main/providers/vultr/credit-closeout.md)
*   [infra/terraform/environments/vultr-dev/README.md:1-59](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/environments/vultr-dev/README.md)

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Devin DeepWiki (`rmems/Dioscuri-Cloud` @ `b3f3b6c8`, generated 2026-07-07T15:16:06.975181) · package tip `b3f3b6c`*
*DeepWiki: https://app.devin.ai/wiki/rmems/Dioscuri-Cloud?branch=main*
