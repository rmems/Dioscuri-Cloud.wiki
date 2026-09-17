<!-- DeepWiki source=rmems/Dioscuri-Cloud branch=main locale=en commit=b3f3b6c8 generated_at=2026-07-07T15:16:06.975181  mirrored_by=Grok Build: Grok 4.5 (high) -->

# Terraform Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/hcp/vcs-integration.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/vcs-integration.md)
- [infra/terraform/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/README.md)
- [infra/terraform/main.tf](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/main.tf)
- [infra/terraform/remote_state_override.tf.example](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/remote_state_override.tf.example)
- [terraform/README.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md)

</details>



The Dioscuri-Cloud infrastructure is managed through a multi-cloud Terraform architecture designed for isolation, cost accountability, and provider-neutral interfaces. The codebase is organized into two distinct trees: `terraform/` for provider-specific environment stacks and `infra/terraform/` for the control-plane skeleton.

HCP Terraform serves as the centralized execution plane and state store, ensuring that no state files or credentials reside within the Git repository [terraform/README.md:35-44](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).

### High-Level Architecture

The following diagram illustrates the relationship between the local development environment, the GitHub VCS integration, and the HCP Terraform workspaces.

**Infrastructure Control Plane and VCS Flow**
```mermaid
graph TD
    subgraph "GitHub_VCS [rmems/Dioscuri-Cloud]"
        PR["Pull Request"]
        GHA["GitHub Actions (terraform-validate.yml)"]
    end

    subgraph "HCP_Terraform_Cloud [Org: Dioscuri-Cloud]"
        CORE["dioscuri-cloud-hcp-core"]
        IBM["dioscuri-cloud-ibm-dev"]
        OCI["dioscuri-cloud-oracle-dev"]
    end

    subgraph "Codebase_Layout"
        INFRA["infra/terraform/environments/dev"]
        T_IBM["terraform/envs/ibm-dev"]
        T_OCI["terraform/envs/oracle-dev"]
    end

    PR --> GHA
    PR -- "Speculative Plan" --> CORE
    PR -- "Speculative Plan" --> IBM
    PR -- "Speculative Plan" --> OCI

    CORE -. "working_directory" .-> INFRA
    IBM -. "working_directory" .-> T_IBM
    OCI -. "working_directory" .-> T_OCI
```
Sources: [terraform/README.md:10-28](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md), [docs/hcp/vcs-integration.md:16-25](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/vcs-integration.md), [infra/terraform/README.md:45-49](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/README.md)

---

### HCP Terraform Control Plane
HCP Terraform (formerly Terraform Cloud) manages the lifecycle of all infrastructure. The organization `Dioscuri-Cloud` hosts three active workspaces that map directly to specific directories in the repository. This mapping ensures that changes to a provider stack only trigger plans for the relevant workspace [docs/hcp/vcs-integration.md:16-25](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/vcs-integration.md).

Key management features include:
*   **VCS Integration:** Speculative plans are automatically triggered on Pull Requests [docs/hcp/vcs-integration.md:39-40](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/vcs-integration.md).
*   **Remote State:** All state is stored in HCP; local state is strictly forbidden [terraform/README.md:44](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).
*   **Variable Management:** Provider credentials (e.g., `OCI_*` and `IBMCLOUD_*`) are stored as sensitive environment variables within HCP, keeping them out of the `terraform/` code [docs/hcp/vcs-integration.md:45-54](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/vcs-integration.md).
*   **Bootstrap Automation:** The `scripts/hcp/bootstrap-workspaces.sh` script automates workspace creation and configuration [docs/hcp/vcs-integration.md:56-58](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/hcp/vcs-integration.md).

For details, see [HCP Terraform Workspaces and VCS Integration](3.1-HCP-Terraform-Workspaces-and-VCS-Integration).

---

### Control-Plane Skeleton (`infra/terraform/`)
The `infra/` tree contains the initial onboarding layer. It is intentionally kept provider-neutral and does not provision managed ML resources. Its primary role is to establish the infrastructure "shape" and metadata baseline using the `onboarding_baseline` module [infra/terraform/README.md:3-10](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/README.md).

| Directory | HCP Workspace | Purpose |
| :--- | :--- | :--- |
| `infra/terraform/environments/dev` | `dioscuri-cloud-hcp-core` | Core onboarding and shared metadata [infra/terraform/README.md:46](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/README.md). |
| `infra/terraform/environments/vultr-dev` | `dioscuri-cloud-vultr-dev` | Inactive scaffold for Vultr credit closeout [infra/terraform/README.md:47](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/README.md). |

For details, see [infra/terraform: Onboarding Skeleton and Environments](3.2-infraterraform-Onboarding-Skeleton-and-Environments).

---

### Provider Environment Stacks (`terraform/envs/`)
Provider-specific infrastructure lives under `terraform/envs/`. These are "thin compositions" that consume reusable modules to deploy actual cloud resources like OCI ARM instances or IBM Cloud Object Storage [terraform/README.md:18-26](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).

*   **oracle-dev:** Deploys the `hermes-rag` stack on OCI [terraform/README.md:20](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).
*   **ibm-dev:** Manages IBM Cloud Object Storage and service accounts [terraform/README.md:19](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).
*   **gcp-artifacts:** A scaffold for future GCP artifact storage [terraform/README.md:21](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).

For details, see [Provider Environment Stacks (terraform/envs/)](3.3-Provider-Environment-Stacks-terraformenvs).

---

### Reusable Terraform Modules
To maintain consistency across providers, common patterns are abstracted into modules under `terraform/modules/`. These modules define stable interfaces (inputs/outputs) while allowing provider-specific implementations internally [terraform/README.md:30-33](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).

**Module-to-Provider Mapping**
```mermaid
graph LR
    subgraph "Reusable_Modules [terraform/modules/]"
        AB["artifact_bucket"]
        SA["service_account"]
    end

    subgraph "Provider_Stacks [terraform/envs/]"
        IBM_ENV["ibm-dev"]
        OCI_ENV["oracle-dev"]
    end

    IBM_ENV --> AB
    IBM_ENV --> SA
    OCI_ENV --> AB
    OCI_ENV --> SA

    subgraph "Cloud_Resources"
        IBM_COS["IBM Cloud Object Storage"]
        OCI_OS["OCI Object Storage"]
    end

    AB -- "implementation" --> IBM_COS
    AB -- "implementation" --> OCI_OS
```
Sources: [terraform/README.md:12-16](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md), [terraform/README.md:32-33](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md)

For details, see [Reusable Terraform Modules](3.4-Reusable-Terraform-Modules).

---

### CI Validation and Local Overrides
The repository uses a dual-validation strategy. GitHub Actions provides a fast, credential-free gate for syntax and basic configuration, while HCP Terraform handles the full plan/apply lifecycle with credentials [terraform/README.md:50-59](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).

*   **GitHub Actions:** Executes `terraform fmt -check` and `terraform validate` with `-backend=false` for the `dev`, `vultr-dev`, `ibm-dev`, and `oracle-dev` environments [terraform/README.md:52-56](https://github.com/rmems/Dioscuri-Cloud/blob/main/terraform/README.md).
*   **Remote State Overrides:** Developers can interact with remote state from the local CLI by copying `infra/terraform/remote_state_override.tf.example` to an untracked `remote_state_override.tf` file in the target directory [infra/terraform/README.md:62-66](https://github.com/rmems/Dioscuri-Cloud/blob/main/infra/terraform/README.md).
*   **GitLab CI:** A secondary pipeline exists for local-runner experiments and dual-remote Git topologies [terraform/README.md:3.5]().

For details, see [CI/CD Pipelines (GitHub Actions and GitLab CI)](3.5-CICD-Pipelines-GitHub-Actions-and-GitLab-CI).

---

*Last updated: 2026-09-16*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Devin DeepWiki (`rmems/Dioscuri-Cloud` @ `b3f3b6c8`, generated 2026-07-07T15:16:06.975181) · package tip `fe20c7e`*
*DeepWiki: https://app.devin.ai/wiki/rmems/Dioscuri-Cloud?branch=main*
