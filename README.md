<a id="top"></a>

<div align="center">

<img src="assets/azure-cloud-architecture-banner.svg" alt="Sandeep Gupta — Enterprise Cloud & DevSecOps Architect" width="100%">

<br><br>

[![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-Cloud_Architect-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Terraform](https://img.shields.io/badge/Terraform-Landing_Zones-844FBA?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Azure DevOps](https://img.shields.io/badge/Azure_DevSecOps-CI%2FCD-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)](https://azure.microsoft.com/products/devops/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Automation-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Entra ID](https://img.shields.io/badge/Entra_ID-Zero_Trust_IAM-005A9E?style=for-the-badge&logo=microsoft&logoColor=white)](https://www.microsoft.com/security/business/identity-access/microsoft-entra-id)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-AKS_%26_Containers-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![FinOps](https://img.shields.io/badge/FinOps-Cost_Governance-107C10?style=for-the-badge&logo=icloud&logoColor=white)](#finops)
[![Observability](https://img.shields.io/badge/Azure_Monitor-Observability_%26_AIOps-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](#observability)

<br>

**Architecting Zero Trust Azure Landing Zones, Shift-Left Terraform & DevSecOps Pipelines, 100+ Workload Cloud Migrations, FinOps Governance, and High-Availability Enterprise Platforms.**

<br>

[Profile & Mindset](#executive-profile) •
[100+ App Blueprint](#migration-blueprint) •
[CAF & Hierarchy](#caf-governance) •
[Hub-Spoke & Security](#networking-security) •
[Terraform & CI/CD](#terraform-devsecops) •
[Migrations, FinOps & DR](#migrations-finops-dr) •
[Vendor & Leadership](#leadership-vendor)

</div>

---

<a id="executive-profile"></a>

## 🧭 Executive Profile & Senior Architecture Mindset

<table>
  <tr>
    <td width="52%" valign="top">
      <h3>👋 Hi, I'm Sandeep Gupta</h3>
      <p><strong>Enterprise Cloud &amp; DevSecOps Architect &bull; 9+ Years IT Experience</strong></p>
      <p>I design, automate, and govern production-grade cloud ecosystems on <strong>Microsoft Azure</strong> — combining deep hands-on Terraform and DevSecOps engineering with enterprise architecture, multi-subscription governance, and vendor/team leadership.</p>
      <ul>
        <li><strong>Core Engineering Question:</strong> Every platform decision begins with <em>"What is the business and functional domain?"</em> — aligning blast-radius isolation, SLAs, security posture, and FinOps directly to business value.</li>
        <li><strong>Enterprise Scale:</strong> Hybrid datacenter connectivity and <strong>100+ application migrations</strong> across isolated <code>Dev</code>, <code>UAT</code>, and <code>Production</code> subscriptions.</li>
        <li><strong>Portfolio Standards:</strong> Reusable Terraform modules, shift-left CI/CD YAML templates, Architecture Decision Records (ADRs), and automated compliance guardrails.</li>
        <li><strong>GitHub:</strong> <a href="https://github.com/sg22464-debug">@sg22464-debug</a></li>
      </ul>
    </td>
    <td width="48%" valign="top">
      <h3>⚡ End-to-End Architecture &amp; Delivery Scope</h3>
      <ul>
        <li><strong>CAF Landing Zones &amp; Governance:</strong> Entra ID, Tenant Root &amp; Management Groups, RBAC/PIM, Azure Policy &amp; Initiatives, and automated subscription vending/offboarding.</li>
        <li><strong>Zero Trust Hub-Spoke Networking:</strong> IPAM/CIDR planning, ExpressRoute &amp; S2S VPN, Azure Firewall Premium, UDR inspection, Private DNS, and Private Endpoints.</li>
        <li><strong>Terraform &amp; Azure DevSecOps:</strong> Encrypted remote state, OIDC Workload Identity, TFLint/GitLeaks/Checkov/Trivy/Infracost gates, drift pipelines, and trunk-based CI/CD.</li>
        <li><strong>Migrations, FinOps &amp; HA/DR:</strong> 6Rs wave migrations, 24&times;7 hypercare, waste/DCR/RI optimization, LRS/ZRS/GRS/GZRS, VMSS, and Azure Monitor observability.</li>
        <li><strong>Leadership &amp; Vendor Governance:</strong> RFI/RFP evaluation matrices, SOWs, RACI &amp; escalation matrices, milestone sign-offs, KT handover, and senior technical hiring.</li>
      </ul>
    </td>
  </tr>
</table>

### Dual-Lens Senior Architecture Alignment

```mermaid
flowchart TB
    Mindset["Senior Architect Mindset<br/>9+ Years Enterprise Delivery"] --> Gate{"What is the Business<br/>& Functional Domain?"}

    Gate --> Infra["Infrastructure Design & Implementation"]
    Gate --> App["Application System Design & Implementation"]

    subgraph SG_INFRA["Cloud Platform & DevSecOps Foundation"]
        direction TB
        Infra --> I1["CAF Landing Zones & Tenant Hierarchy"]
        Infra --> I2["Hub-Spoke Networking & Zero Trust Security"]
        Infra --> I3["Terraform IaC & Shift-Left DevSecOps CI/CD"]
        Infra --> I4["100+ App Migrations, HA/DR & FinOps"]
    end

    subgraph SG_APP["Workload & System Architecture"]
        direction TB
        App --> A1["Microservices vs. Monolith Modernization"]
        App --> A2["API Gateways, WAF & Service Mesh"]
        App --> A3["State, Database & Caching Strategy"]
        App --> A4["Messaging & Event-Driven Patterns"]
    end

    style Mindset fill:#040E1E,stroke:#50E6FF,color:#FFFFFF
    style Gate fill:#E5F1FB,stroke:#0078D4,color:#051326
    style Infra fill:#0078D4,stroke:#005A9E,color:#FFFFFF
    style App fill:#5B4B8A,stroke:#3E3263,color:#FFFFFF
```

<details>
<summary><strong>📌 Expand: Cross-Functional Leadership Spectrum &amp; Core Technology Stack</strong></summary>

#### Enterprise Delivery & Leadership Roles Alignment

| Role Lens | Strategic & Engineering Value Delivered |
| :--- | :--- |
| **Enterprise Architect** | Holistic cloud blueprints spanning infrastructure, identity, networking, security, data, and application ecosystems |
| **Technical Lead** | Hands-on sprint execution, Terraform/CI-CD code reviews, PoC validation, ADR governance, and engineering mentorship |
| **Pre-Sales & Solutioning** | Technical architecture demos, RFP/RFI solutioning, TCO/effort estimation, and commercial proposal alignment |
| **TAM & Delivery Governance** | Executive stakeholder cadence, operational escalation management, SLA/OLA health, and vendor accountability |

#### Technology & Governance Ecosystem

| Domain | Platforms, Frameworks & Engineering Controls |
| :--- | :--- |
| **☁️ Cloud & Governance** | Microsoft Azure, Cloud Adoption Framework (CAF), Management Groups, Subscription Vending, Azure Policy & Initiatives |
| **🔑 Identity & Access** | Microsoft Entra ID, Group-Based RBAC, Privileged Identity Management (PIM), Conditional Access, MFA, Managed Identities |
| **🌐 Enterprise Networking** | Hub-and-Spoke VNets, IPAM & On-Prem CIDR Assessment, ExpressRoute, S2S VPN, Azure Firewall Premium, DDoS Standard, UDRs, NSGs/ASGs, Private DNS & Private Endpoints |
| **🛡️ 4-Layer Security** | Identity, Network, Governance, and Compute hardening; Defender for Cloud Secure Score, Key Vault (CMK), JIT VM Access, CIS / MCSB / ISO 27001 |
| **🏗️ Infrastructure as Code** | Terraform, Reusable Versioned Modules, Encrypted Azure Blob Remote State + Lease Lock, TFLint, `terraform test` / Terratest, Drift Pipelines |
| **🚀 Azure DevSecOps CI/CD** | Azure Repos, Azure Pipelines (YAML Templates, Parallel Jobs), GitHub Actions, `CODEOWNERS`, Trunk-Based Branching, GitLeaks, Checkov, tfsec, Trivy |
| **📦 Compute & Containers** | Virtual Machines, VM Scale Sets (VMSS), Custom Data / `cloud-init` Middleware Bootstrap, Docker, Kubernetes, Azure Kubernetes Service (AKS) |
| **💰 FinOps & Resiliency** | Azure Cost Management, Infracost, 1Y/3Y Reserved Instances & Savings Plans, DCR Log Tuning, Auto Start/Stop, LRS/ZRS/GRS/GZRS, Azure Backup & ASR |
| **📊 Observability & AIOps** | Azure Monitor, Log Analytics Workspace, Application Insights, Azure Monitor Agent (AMA), Workbooks, Action Groups, Prometheus & Grafana |
| **🤝 Delivery & Leadership** | RFI/RFP Evaluation Matrices, SOW & SLA Governance, Escalation & RACI Matrices, Deliverable Sign-Off, Payment Milestones, KT & Senior Hiring |

</details>

---

<a id="migration-blueprint"></a>

## 🏗️ 01 · Reference Scenario: 100+ Enterprise Application Migration

**Challenge:** Migrate **100+ heterogeneous enterprise workloads** from an on-premises datacenter to Microsoft Azure across isolated **Development**, **UAT**, and **Production** subscriptions — maintaining business continuity, strict security isolation, and predictable cloud spend.

```mermaid
flowchart TB
    OnPrem["On-Premises Datacenter<br/>100+ Enterprise Workloads"] -->|"ExpressRoute + S2S VPN<br/>Assessed Non-Overlapping CIDRs"| Hub["Connectivity Subscription<br/>Hub VNet • Azure Firewall • Bastion • Private DNS"]

    Hub -->|"Peering + UDR Inspection"| SubDev["Dev Subscription<br/>App Spoke • Auto Start/Stop"]
    Hub -->|"Peering + UDR Inspection"| SubUAT["UAT Subscription<br/>App Spoke • Pre-Prod Validation"]
    Hub -->|"Peering + UDR Inspection"| SubProd["Production Subscription<br/>App Spoke • Multi-AZ VMSS & PaaS"]

    SubDev --> Mgmt["Management & Identity Subscriptions<br/>Entra ID • Azure Monitor • Log Analytics • Defender • Backup/ASR"]
    SubUAT --> Mgmt
    SubProd --> Mgmt

    style OnPrem fill:#5B4B8A,stroke:#3E3263,color:#FFFFFF
    style Hub fill:#0078D4,stroke:#50E6FF,color:#FFFFFF
    style SubProd fill:#004578,stroke:#50E6FF,color:#FFFFFF
    style Mgmt fill:#107C10,stroke:#0B5A0B,color:#FFFFFF
```

### The 11 Non-Negotiable Workload Quality Pillars

| # | Pillar | Production Architecture Mandate |
| :---: | :--- | :--- |
| **1** | **Scalable** | Elastic VMSS autoscaling, AKS node pools, and decoupled PaaS tiers sized for peak demand |
| **2** | **Robust** | Fault-isolated subnets, health probes, retry-tolerant middleware, and zero single points of failure |
| **3** | **Secure** | 4-layer Defense-in-Depth across Identity, Network, Governance, and Compute with Zero Trust defaults |
| **4** | **Reliable** | Idempotent Terraform provisioning, deterministic routing, and tested recovery runbooks |
| **5** | **Portable** | Modular Terraform, containerized workloads, and clean separation of infrastructure from app logic |
| **6** | **Governed** | Management Group hierarchy, Azure Policy guardrails, RBAC groups, and tracked exemptions |
| **7** | **Highly Available** | Multi-AZ placement (ZRS/VMSS), load balancers, and paired-region failover architectures |
| **8** | **Cost-Optimized** | FinOps guardrails from PR stage (`Infracost`) through production (RIs, Savings Plans, DCRs, schedules) |
| **9** | **Backed Up** | Tiered Azure Backup policies, app-consistent snapshots, and validated GRS/GZRS restore drills |
| **10** | **Monitored** | Unified telemetry via Azure Monitor, Log Analytics, App Insights, and Action Group alerting |
| **11** | **Compliant** | Continuous MCSB / CIS / ISO 27001 posture scoring, Defender for Cloud compliance, and audit trails |

---

<a id="caf-governance"></a>

## 🏛️ 02 · Enterprise Governance, CAF Strategy & Tenant Hierarchy

### Microsoft Cloud Adoption Framework (CAF) Operating Model

Enterprise cloud transformation is governed across the full CAF lifecycle so strategy, landing zones, migrations, policy guardrails, and operations move in lockstep:

```mermaid
flowchart LR
    S["1. Strategy<br/>Business Case & ROI"] --> P["2. Plan<br/>Discovery & Skills"]
    P --> R["3. Ready<br/>CAF Landing Zone"]
    R --> A["4. Adopt<br/>Wave Migrations"]
    A --> G["5. Govern<br/>Policy & FinOps"]
    G --> SM["6. Secure & Manage<br/>Defender & Operations"]

    style S fill:#040E1E,stroke:#50E6FF,color:#FFFFFF
    style R fill:#0078D4,stroke:#005A9E,color:#FFFFFF
    style A fill:#5B4B8A,stroke:#3E3263,color:#FFFFFF
    style G fill:#107C10,stroke:#0B5A0B,color:#FFFFFF
    style SM fill:#004578,stroke:#50E6FF,color:#FFFFFF
```

### Microsoft Entra ID, Tenant Root & Management Group Hierarchy

```mermaid
flowchart TB
    Entra["Microsoft Entra ID Tenant<br/>Conditional Access • MFA • PIM • Break-Glass Accounts"] --> RootMG["Tenant Root Management Group"]

    RootMG --> Platform["Platform MG"]
    RootMG --> LZ["Landing Zones MG"]
    RootMG --> Sandbox["Sandbox MG<br/>Time-Boxed & Budget-Capped"]
    RootMG --> Decomm["Decommissioned MG<br/>Deny All New Provisioning"]

    subgraph SG_PLAT["Platform Subscriptions (Shared Core)"]
        direction TB
        Platform --> P1["Identity Sub<br/>AD DS / Entra Connect"]
        Platform --> P2["Management Sub<br/>Log Analytics / Automation"]
        Platform --> P3["Connectivity Sub<br/>Hub VNet / Firewall / ExpressRoute"]
    end

    subgraph SG_LZ["Application Subscriptions (Workload Isolation)"]
        direction TB
        LZ --> Corp["Corp MG<br/>Internal Hybrid Apps"]
        LZ --> Online["Online MG<br/>Public WAF-Protected Apps"]
        Corp --> Env1["Dev Subscription"]
        Corp --> Env2["UAT Subscription"]
        Corp --> Env3["Prod Subscription"]
    end

    style Entra fill:#040E1E,stroke:#50E6FF,color:#FFFFFF
    style RootMG fill:#0078D4,stroke:#005A9E,color:#FFFFFF
    style Platform fill:#5B4B8A,stroke:#3E3263,color:#FFFFFF
    style LZ fill:#005A9E,stroke:#003B66,color:#FFFFFF
    style Sandbox fill:#6B7280,stroke:#374151,color:#FFFFFF
    style Decomm fill:#991B1B,stroke:#7F1D1D,color:#FFFFFF
```

### Tenant, Identity, Policy & Subscription Lifecycle Best Practices

| Governance Control | Production Standard & Engineering Implementation |
| :--- | :--- |
| **Tenant & Subscription Boundaries** | Isolate **Platform** (`Identity`, `Management`, `Connectivity`) from **Application** (`Dev`, `UAT`, `Prod`) subscriptions to contain security blast radius, billing, and API/quota contention |
| **Entra ID & RBAC Group Formation** | **Zero direct user RBAC assignments.** Bind least-privilege roles to Entra security groups paired with **PIM** just-in-time elevation, MFA, and multi-stage approvals |
| **Azure Policy & Initiatives** | Assign MCSB, CIS, and ISO 27001 initiatives at Management Group scope using `Audit`, `Deny` (block public IPs, restrict regions/SKUs), and `DeployIfNotExists` (auto-wire diagnostics & Defender) |
| **Policy Exemptions with Justifications** | Every exception requires a scoped **Policy Exemption** with documented business/technical justification, compensating security controls, owner approval, and a **mandatory expiration date** |
| **Subscription Onboarding (Vending)** | Automated Terraform vending: place subscription into target MG, apply budgets/tags, bind Entra RBAC groups, peer Spoke VNet to Hub, and link diagnostics to central Log Analytics |
| **Subscription Offboarding** | Freeze provisioning, take final backup/archive snapshots, revoke active RBAC & SPN credentials, move to **Decommissioned MG** (`Deny` policy), verify zero residual spend, and cancel subscription |

---

<a id="networking-security"></a>

## 🌐 03 · Enterprise Hub-and-Spoke Networking & 4-Layer Zero Trust Security

### Hub-and-Spoke Topology & IPAM Controls

All hybrid, inter-spoke, and outbound internet traffic routes deterministically through the central **Hub VNet**, isolating application and shared-service spokes behind stateful inspection and private connectivity.

```mermaid
flowchart TB
    OnPrem["On-Premises Datacenter<br/>Assessed Non-Overlapping CIDRs"] <-->|"ExpressRoute Primary<br/>+ S2S VPN Failover"| GW["GatewaySubnet<br/>ExpressRoute / VPN Gateway"]

    subgraph SG_HUB["Hub VNet — Connectivity Subscription"]
        direction TB
        GW --> FW["AzureFirewallSubnet<br/>Azure Firewall Premium • IDPS & TLS Inspection"]
        Bastion["AzureBastionSubnet<br/>Zero-Public-IP Admin"]
        DNS["Central Private DNS Zones<br/>& Private DNS Resolver"]
    end

    FW <-->|"VNet Peering (AllowGatewayTransit / UseRemoteGateways)<br/>+ UDR 0.0.0.0/0 → Firewall"| AppSpoke
    FW <-->|"VNet Peering + UDR"| SharedSpoke

    subgraph SG_APP["Spoke 1: Application VNet (Dev / UAT / Prod)"]
        direction TB
        AppSpoke["App Tier Subnets<br/>NSGs + ASGs"]
        DBSpoke["DB Tier Subnets<br/>Isolated Data Tier"]
        PE["Private Endpoints<br/>Key Vault • Storage • SQL • ACR"]
        AppSpoke --- DBSpoke
        AppSpoke --- PE
    end

    subgraph SG_SHARED["Spoke 2: Shared Services VNet"]
        direction TB
        SharedSpoke["Private CI/CD Runners"]
        SecTools["Bastion & Security Scanning Tools"]
    end

    style OnPrem fill:#5B4B8A,stroke:#3E3263,color:#FFFFFF
    style FW fill:#0078D4,stroke:#50E6FF,color:#FFFFFF
    style GW fill:#005A9E,stroke:#003B66,color:#FFFFFF
    style AppSpoke fill:#E5F1FB,stroke:#0078D4,color:#051326
    style SharedSpoke fill:#E5F1FB,stroke:#0078D4,color:#051326
```

- **IPAM & On-Premises CIDR Assessment:** Audit every on-premises subnet, VPN pool, and multi-region Azure VNet CIDR prior to deployment to prevent overlapping address spaces and enable clean route summarization.
- **Hub & Spoke Peering Best Practices:** Enable `AllowGatewayTransit` on the Hub and `UseRemoteGateways` + `AllowForwardedTraffic` on Spokes; prohibit direct spoke-to-spoke peering so all east-west flows pass through central inspection.
- **UDR Firewall Rules & Controlled Egress/Ingress:** Enforce User-Defined Routes (`0.0.0.0/0` and cross-spoke CIDRs → Azure Firewall private IP) for outbound TLS/FQDN filtering; terminate approved public inbound traffic at **Application Gateway** or **Azure Front Door with WAF**.
- **Private DNS Zones & Private Endpoints:** Disable public network access on PaaS services (Storage, Key Vault, SQL, ACR) and resolve Private Endpoints through Hub-linked **Private DNS Zones**.

### Multi-Layered Defense-in-Depth Security

| Security Layer | Mandatory Controls & Technologies |
| :--- | :--- |
| **1. Identity Level** | Microsoft Entra ID, Conditional Access, enforced MFA, Privileged Identity Management (PIM), group-based RBAC, break-glass emergency accounts, and Managed Identities / OIDC Workload Identity Federation |
| **2. Networking Level** | Hub-and-Spoke segmentation, micro-segmentation via NSGs + ASGs, UDR forced tunneling to Azure Firewall Premium, Private Endpoints, Azure Bastion, WAF, and **DDoS Protection Standard** |
| **3. Governance Level** | Management Group guardrails, Azure Policy enforcement, **CIS / MCSB / ISO 27001** regulatory compliance benchmarks, time-bound justified Exemptions, and Microsoft Defender for Cloud Secure Score |
| **4. Compute Level** | Defender for Servers & Containers, automated vulnerability scanning, JIT VM access, disk encryption with **Customer-Managed Keys (CMK)** in Key Vault, automated OS patch baselines, private AKS clusters, and hardened `custom_data` middleware bootstrap |

---

<a id="terraform-devsecops"></a>

## ⚙️ 04 · Terraform Landing Zone Automation & Azure DevSecOps Pipelines

### Shift-Left Infrastructure CI/CD & Automated Drift Detection

Every infrastructure change passes through formatting, linting, secret scanning, security/compliance checks, unit testing, FinOps cost estimation, and peer-reviewed `terraform plan` artifacts before touching remote state.

```mermaid
flowchart LR
    Branch["Short-Lived Branch<br/>feature/* or fix/*"] --> Val["Validate & Lint<br/>fmt • validate • TFLint"]
    Val --> Sec["Secret & IaC Scan<br/>GitLeaks • Checkov • tfsec • Trivy"]
    Sec --> TestCost["Test & FinOps<br/>Terratest • Infracost"]
    TestCost --> Plan["Terraform Plan<br/>Signed Plan Artifact"]
    Plan --> Approve["PR + Manual Gate<br/>CODEOWNERS & Env Approval"]
    Approve --> Apply["Terraform Apply<br/>Workload Identity (OIDC)"]
    Apply --> State["Remote State<br/>Private Blob + Lease Lock + CMK"]

    style Branch fill:#844FBA,stroke:#5E3590,color:#FFFFFF
    style Sec fill:#D83B01,stroke:#A42600,color:#FFFFFF
    style Approve fill:#107C10,stroke:#0B5A0B,color:#FFFFFF
    style Apply fill:#0078D4,stroke:#005A9E,color:#FFFFFF
```

### Terraform, Azure Repos & Pipeline Engineering Standards

| Capability | Production Standard & Enforcement |
| :--- | :--- |
| **Remote State Security** | Private Azure Storage Account with **Encryption at Rest (CMK)**, blob lease state locking, versioning/soft-delete, private endpoint access, and **least-privilege OIDC Workload Identity** access |
| **Reusable Terraform Modules** | Semantically versioned internal modules (`network`, `firewall`, `vmss`, `aks`, `keyvault`, `alz-vending`) cleanly decoupled from `dev` / `uat` / `prod` environment configurations |
| **Trunk-Based Branching & Policies** | Short-lived `feature/*` & `fix/*` branches into protected `main`: **No Delete `main`**, **No Direct Push**, **PR Mandatory**, **min 2 senior reviewers (with max reviewer policy)**, **`CODEOWNERS` enforcement**, and required CI status checks |
| **Composable YAML Templates & Parallel Jobs** | Standardized templates (`validate-and-test.yml`, `build.yml`, `deploy.yml`, `apply.yml`, `rollback.yml`) executing **parallel jobs** across independent modules and environments |
| **Automated Drift Detection** | Nightly scheduled pipeline running `terraform plan -detailed-exitcode` (`0` = in sync, `1` = error, `2` = console drift detected → instant alert & remediation PR) |
| **Middleware Custom Data Bootstrap** | Version-controlled `custom_data` / `cloud-init` & PowerShell DSC scripts configuring middleware (Nginx, IIS, Tomcat, Java/.NET), OS hardening, AMA telemetry agents, and startup health checks |

<details>
<summary><strong>📜 Expand: 6-Stage Azure DevSecOps YAML Pipeline Flow &amp; Controlled Rollback</strong></summary>

1. **Validate & Test (Parallel Jobs):** `terraform fmt -check`, `terraform validate`, `tflint`, and `terraform test` / Terratest module verification.
2. **Security & Secrets Gate:** `GitLeaks` secret scanning alongside `Checkov`, `tfsec`, and `Trivy` IaC/container vulnerability scans.
3. **Build & FinOps Plan:** Package immutable deployment artifacts, generate environment-scoped `tfplan`, and post **Infracost** monthly cost deltas on the PR.
4. **Approval Gate:** Enforce `CODEOWNERS` peer review + manual Azure DevOps Environment approvals for `UAT` and `Production`.
5. **Deploy & Apply:** Execute `terraform apply` using least-privilege Workload Identity federation and run post-deployment smoke tests.
6. **Controlled Rollback (`rollback.yml`):** Automated failure recovery restores the last-known-good immutable application/pipeline artifact or executes a peer-verified forward-fix without corrupting Terraform state.

</details>

---

<a id="migrations-finops-dr"></a>

## 🔄 05 · Cloud Migrations, FinOps, Backup/HA/DR & Azure Monitor

### End-to-End Cloud Migration Strategy (100+ Workloads)

Workloads are categorized using the **6Rs** (`Rehost`, `Replatform`, `Refactor`, `Rearchitect`, `Retire`, `Retain`) and executed in dependency-ordered waves:

```mermaid
flowchart LR
    D["1. Discovery<br/>Azure Migrate & CMDB"] --> A["2. Assessment<br/>6Rs & TCO / ROI"]
    A --> R["3. Readiness<br/>Landing Zone & DNS"]
    R --> M["4. Migration<br/>Replication Sync"]
    M --> C["5. Cutover<br/>DNS & Smoke Tests"]
    C --> H["6. Hypercare<br/>24x7 War Room"]

    style D fill:#0078D4,stroke:#005A9E,color:#FFFFFF
    style R fill:#005A9E,stroke:#003B66,color:#FFFFFF
    style C fill:#5B4B8A,stroke:#3E3263,color:#FFFFFF
    style H fill:#107C10,stroke:#0B5A0B,color:#FFFFFF
```

<details>
<summary><strong>✅ Expand: Pre-Migration, Cutover (During) &amp; Post-Migration Checklists</strong></summary>

| Phase | Mandatory Engineering Verification Checklist |
| :--- | :--- |
| **Pre-Migration** | • Complete server, database, and dependency mapping via Azure Migrate<br>• Assess on-prem vs. Azure CIDRs, bandwidth sizing, firewall rules, licensing, and target SKU rightsizing<br>• Verify target Landing Zone subscriptions, RBAC, Private Endpoints, Backup Vaults, Monitoring, and DNS<br>• Rehearse cutover & rollback runbooks in UAT and lock stakeholder maintenance windows |
| **During Migration (Cutover)** | • Confirm final storage/database replication delta sync and application quiesce<br>• Reduce DNS TTL ahead of cutover and execute controlled DNS / traffic shift<br>• Validate Private DNS resolution, UDR routing, middleware health, and TLS certificates<br>• Execute automated smoke tests and secure business UAT sign-off before opening live traffic |
| **Post-Migration (Hypercare)** | • Operate a dedicated **2–4 week 24×7 Hypercare War Room** tracking latency, error rates, and saturation<br>• Validate Azure Backup snapshots, Defender onboarding, and FinOps cost/tag baselines<br>• Complete performance benchmarking, decommission legacy on-prem servers safely, and transition to BAU ops |

</details>

<a id="finops"></a>

### 💰 FinOps — Cloud Financial Management

- **Cost Optimization Cadence:** Regular engineering + finance showback/chargeback reviews per subscription and workload owner.
- **Waste Elimination:** Automated detection and removal of **idle compute**, **unattached managed disks**, obsolete snapshots, and unassociated public IPs.
- **Data-Driven Rightsizing:** Resize **oversized VMs** and AKS node pools using 30-day P95 CPU, memory, and IOPS telemetry.
- **Commitment Discounts:** Apply **1-year / 3-year Reserved Instances (RIs)** and **Azure Savings Plans** to steady-state production baselines.
- **Automated Environment Scheduling:** Enforce off-hours **auto-shutdown and auto-start** for `Dev` and `UAT` VMs.
- **Log Ingestion & Backup Retention Tuning:** Filter noisy diagnostic logs at source via **Data Collection Rules (DCRs)**, leverage Basic/Auxiliary log tiers, and align **Backup Retention Periods** (daily/weekly/monthly GFS) to compliance requirements.

### 🛡️ Backup, High Availability (VMSS) & Disaster Recovery

| Redundancy / Continuity Control | Enterprise Architecture & Workload Alignment |
| :--- | :--- |
| **LRS** (Locally Redundant) | 3 synchronous copies within a single datacenter — non-critical dev/scratch workloads |
| **ZRS** (Zone-Redundant) | 3 synchronous copies across **3 Availability Zones** — high availability against zone failure |
| **GRS** (Geo-Redundant) | Asynchronous replication to a **secondary paired region** — regional disaster recovery |
| **GZRS** (Geo-Zone-Redundant) | Availability Zone resilience + cross-region geo-replication — Tier-0 mission-critical workloads |
| **High Availability Compute** | Multi-zone **Virtual Machine Scale Sets (VMSS)** behind Load Balancer / App Gateway for self-healing & elastic scale |
| **RTO, RPO & Region Strategy** | Explicit per-tier targets (e.g., `RPO ≤ 15 min`, `RTO ≤ 2 hrs`) enforced via **Azure Site Recovery (ASR)** replicating Primary → Secondary paired region, validated through periodic non-disruptive DR drills |

<a id="observability"></a>

### 📊 Enterprise Observability & AIOps (Azure Monitor)

- **Centralized Telemetry:** Unified **Log Analytics Workspaces** and **Application Insights** per landing zone fed by **Azure Monitor Agent (AMA)** and cost-filtered **DCRs**.
- **Full-Stack Dashboards & Alerting:** **Azure Workbooks**, **Prometheus & Grafana** for AKS, Network Watcher flow logs, AIOps dynamic-threshold anomaly detection, and **Action Groups** routing critical incidents dynamically to **Microsoft Teams**, **Slack**, or **PagerDuty**.

---

<a id="leadership-vendor"></a>

## 🤝 06 · Vendor Management, Procurement Governance & Team Leadership

Senior architecture leadership bridges technical excellence with commercial rigor, partner accountability, and team capability growth.

### Procurement & Vendor Delivery Lifecycle

```mermaid
flowchart LR
    RFI["1. RFI<br/>Market & Capability"] --> RFP["2. RFP<br/>Solution Proposals"]
    RFP --> Eval["3. Tech Evaluation<br/>Arch • Sec • Cost Matrix"]
    Eval --> SOW["4. SOW & Commercials<br/>Scope • SLA • Risks"]
    SOW --> Sprints["5. Sprints & Milestones<br/>Weekly Review • Retros"]
    Sprints --> Signoff["6. Acceptance Sign-Off<br/>KT & Payment Release"]

    style RFI fill:#040E1E,stroke:#50E6FF,color:#FFFFFF
    style Eval fill:#0078D4,stroke:#005A9E,color:#FFFFFF
    style SOW fill:#5B4B8A,stroke:#3E3263,color:#FFFFFF
    style Signoff fill:#107C10,stroke:#0B5A0B,color:#FFFFFF
```

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📋 Vendor, SOW &amp; Delivery Governance</h3>
      <ul>
        <li><strong>RFI / RFP &amp; Evaluation Matrix:</strong> Score vendor proposals objectively on architecture capability, DevSecOps maturity, security compliance, and commercial competitiveness.</li>
        <li><strong>SOW &amp; Contract Controls:</strong> Define unambiguous <strong>Scope, Deliverables, Acceptance Criteria, Sprints, Dependencies, Risks, Commercials, and Accountability</strong>.</li>
        <li><strong>Execution &amp; Escalation:</strong> Manage <strong>Technical Task Assignments</strong>, weekly status &amp; retro calls, multi-tier <strong>Escalation Matrices</strong>, formal <strong>Deliverable Sign-Offs</strong>, and contract <strong>Payment Milestones</strong>.</li>
        <li><strong>Vendor Least-Privilege Access:</strong> Enforce time-bound Entra PIM elevation and tightly scoped RBAC for all external partner teams.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 Transitions, RACI, KT &amp; Upskilling</h3>
      <ul>
        <li><strong>RACI Ownership Matrix:</strong> Eliminate ambiguity across build/run teams — <strong>R</strong>esponsible (executes), <strong>A</strong>ccountable (single owner for sign-off), <strong>C</strong>onsulted (SME input), <strong>I</strong>nformed (stakeholder updates).</li>
        <li><strong>Transitions &amp; Knowledge Transfer:</strong> Mandate structured <strong>KT sessions</strong>, architecture walkthroughs, shadowing, and <strong>Documentation Handover</strong> (ADRs, runbooks, topologies) prior to sign-off.</li>
        <li><strong>Team Upskilling &amp; Hiring Bar:</strong> Drive hands-on Terraform/DevSecOps coaching, rigorous PR standards, and lead <strong>Senior-Level Technical Interviews</strong> and architecture review panels.</li>
      </ul>
    </td>
  </tr>
</table>

---

<div align="center">

### Quick Navigation

[![Profile](https://img.shields.io/badge/Profile-Sandeep_Gupta-040E1E?style=flat-square&logo=github&logoColor=white)](#executive-profile)
[![100+ Blueprint](https://img.shields.io/badge/Blueprint-100%2B_Apps-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](#migration-blueprint)
[![CAF & Governance](https://img.shields.io/badge/CAF-Governance-5B4B8A?style=flat-square&logo=microsoftazure&logoColor=white)](#caf-governance)
[![Hub-Spoke & Security](https://img.shields.io/badge/Network-Zero_Trust-005A9E?style=flat-square&logo=microsoftazure&logoColor=white)](#networking-security)
[![Terraform & CI/CD](https://img.shields.io/badge/IaC-Terraform_%26_CI%2FCD-844FBA?style=flat-square&logo=terraform&logoColor=white)](#terraform-devsecops)
[![FinOps & DR](https://img.shields.io/badge/Ops-FinOps_%26_DR-107C10?style=flat-square&logo=prometheus&logoColor=white)](#migrations-finops-dr)
[![Vendor & Leadership](https://img.shields.io/badge/Lead-Vendor_%26_KT-D83B01?style=flat-square&logo=azuredevops&logoColor=white)](#leadership-vendor)
[![Back to Top](https://img.shields.io/badge/Top-Return_to_Header-1F2937?style=flat-square)](#top)

<br>

**Think Business-First. Architect Zero Trust. Automate Everything. Govern Continuously.**

</div>
