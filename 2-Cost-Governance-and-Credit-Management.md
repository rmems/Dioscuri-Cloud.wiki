<!-- DeepWiki source=rmems/Dioscuri-Cloud branch=main locale=en commit=b3f3b6c8 generated_at=2026-07-07T15:16:06.975181  mirrored_by=Grok Build: Grok 4.5 (high) -->

# Cost Governance and Credit Management

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [cost-ledger.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md)
- [docs/credits/inventory.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md)
- [docs/credits/usage-policy.md](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md)

</details>



The financial control layer of the Dioscuri-Cloud repository ensures that all cloud experimentation is deliberate, auditable, and stays within the constraints of available free credits. This layer is governed by a mandatory documentation pipeline that links every dollar spent to a specific code change or research outcome.

### Core Governance Components

The governance system relies on three primary pillars to maintain financial discipline:

1.  **The Cost Ledger**: A central, append-only record of every billable action taken across all cloud providers [cost-ledger.md:1-17](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md).
2.  **Credit Inventory**: A real-time tracking document of available balances, expiration dates, and provider-specific constraints [docs/credits/inventory.md:1-20](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md).
3.  **Usage Policy**: The mandatory ruleset defining the lifecycle of an experiment, from the initial Linear issue to the final teardown evidence [docs/credits/usage-policy.md:1-56](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md).

### The Financial Control Pipeline

Every experiment follows a strict "No Ledger, No Run" policy. The diagram below illustrates how natural language intent is transformed into tracked code entities and financial records.

**Diagram: Intent-to-Ledger Workflow**
```mermaid
graph TD
    subgraph "NaturalLanguageSpace"
        A["Linear Issue (Purpose/Est. Cost)"] --> B["Experiment Proposal"]
    end

    subgraph "CodeAndInfrastructureSpace"
        B --> C["Pull Request (Terraform/Scripts)"]
        C --> D["'cost-ledger.md' (New Row)"]
        D --> E["Resource Creation (CLI/Terraform)"]
    end

    subgraph "VerificationSpace"
        E --> F["Teardown Execution"]
        F --> G["Teardown Evidence (CLI/Console)"]
        G --> H["'cost-ledger.md' (Reconciliation)"]
    end
```
**Sources:** [docs/credits/usage-policy.md:16-25](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md), [docs/credits/usage-policy.md:38-46](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md), [cost-ledger.md:4-9](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md)

### Cost Ledger Overview
The `cost-ledger.md` file serves as the definitive audit log for the repository. It captures a granular view of resource consumption, including provider-specific identifiers (e.g., `oci:compute:instance:hermes-rag`) and the specific purpose of the spend [cost-ledger.md:11-16](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md). 

*   **Rule of Atomicity**: Ledger updates must be included in the same PR that introduces billable infrastructure changes [cost-ledger.md:6-7](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md).
*   **Reconciliation**: Actual costs must be reconciled against estimates once billing data is available in the provider portal [docs/credits/usage-policy.md:47-51](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md).
*   **Teardown Evidence**: Rows are only considered "closed" once a link to a console, CLI output, or screenshot confirms resource deletion [cost-ledger.md:9](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md).

For details on schema and lifecycle, see **[Cost Ledger (#2.1)]**.

### Credit Inventory and Spend Caps
Dioscuri-Cloud operates across a multi-cloud footprint (Oracle, IBM, AWS, Azure, GCP, DigitalOcean, Vultr) primarily using student and trial credits [docs/credits/inventory.md:10-19](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md). To prevent accidental exhaustion, the system enforces default spend caps:

| Provider | Default Cap | Primary Guardrail |
| :--- | :--- | :--- |
| **DigitalOcean** | $20 / experiment | Teardown within 24h [docs/credits/inventory.md:12](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md) |
| **AWS** | $25 / experiment | No unmanaged long-lived resources [docs/credits/inventory.md:13](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md) |
| **Azure** | $15 / experiment | Teardown same day [docs/credits/inventory.md:14](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md) |
| **Oracle** | $20 / experiment | Monthly review of retained resources [docs/credits/inventory.md:18](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md) |
| **IBM Cloud** | $20 / experiment | Urgent expiration 2026-06-28 [docs/credits/inventory.md:17](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md) |
| **GCP** | $10 / month | Track each run in ledger [docs/credits/inventory.md:19](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md) |
| **HashiCorp** | $25 / experiment | Terraform Cloud runs [docs/credits/inventory.md:15](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md) |

For details on specific balances and the least-privilege policy, see **[Credit Inventory and Usage Policy (#2.2)]**.

### Resource Attribution and Naming
To ensure all resources are attributable to the repository and a specific experiment, the `Usage Policy` mandates a standard naming convention: `dioscuri-cloud-exp-<slug>-YYYY-MM-DD` [docs/credits/usage-policy.md:33-34](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md). This is paired with mandatory tagging for `owner`, `linear`, and `teardown_by` [docs/credits/usage-policy.md:35-36](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md).

**Diagram: Resource Entity Mapping**
```mermaid
graph LR
    subgraph "NamingConvention"
        NC["'dioscuri-cloud-exp-slug-date'"]
    end

    subgraph "CodeEntity"
        direction TB
        T1["'oci:compute:instance:hermes-rag'"]
        T2["'vultr:serverless-inference'"]
        T3["'oci:object-storage:bucket:dioscuri-cloud-dev-artifacts'"]
        T4["'oci:compute:instance:burn-e5-flex-*'"]
    end

    subgraph "GovernanceMetadata"
        M1["'owner' tag"]
        M2["'teardown_by' tag"]
        M3["'linear' issue ref"]
        M4["'pr' tag"]
    end

    NC --> T1
    NC --> T2
    NC --> T3
    NC --> T4
    T1 --- M1
    T1 --- M2
    T1 --- M3
    T1 --- M4
```
**Sources:** [docs/credits/usage-policy.md:31-36](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md), [cost-ledger.md:13-17](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md)

### Security and Credentials
Cost governance is intrinsically linked to security. The repository enforces a strict no-secrets policy to prevent unauthorized spend and maintain security boundaries:
*   No long-lived credentials in the repository [docs/credits/usage-policy.md:53](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md).
*   Mandatory use of least-privilege service accounts/roles [docs/credits/usage-policy.md:54](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md).
*   Immediate rotation or revocation of temporary keys upon experiment teardown [docs/credits/usage-policy.md:55](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md).

**Sources:**
*   [cost-ledger.md:1-17](https://github.com/rmems/Dioscuri-Cloud/blob/main/cost-ledger.md)
*   [docs/credits/inventory.md:1-20](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/inventory.md)
*   [docs/credits/usage-policy.md:1-56](https://github.com/rmems/Dioscuri-Cloud/blob/main/docs/credits/usage-policy.md)

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Devin DeepWiki (`rmems/Dioscuri-Cloud` @ `b3f3b6c8`, generated 2026-07-07T15:16:06.975181) · package tip `b3f3b6c`*
*DeepWiki: https://app.devin.ai/wiki/rmems/Dioscuri-Cloud?branch=main*
