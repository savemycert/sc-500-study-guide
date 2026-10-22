# Domain 3: Secure compute (24%)

Microsoft weights this domain at 20–25%. It covers three topics in outline order: securing AI (Copilot oversharing, Purview DSPM, Entra Agent ID, Foundry guardrails, Defender for AI Services), then servers and VMs, then application platforms (containers, AKS, Functions, App Service, WAF, API Management). Several AI products are new or in preview, so questions stay on documented behaviour: which control hides versus denies, which identity a policy targets, which plan a feature needs.

## 3.1 Implement security for AI

**SharePoint oversharing before Copilot**

- Microsoft 365 Copilot never grants new access. It answers from what the user can already open, so old broad grants become the risk.
- Data access governance reports (SharePoint Advanced Management):

| Report                                 | Kind                   | Answers                                                                                |
| -------------------------------------- | ---------------------- | -------------------------------------------------------------------------------------- |
| Site permissions for your organization | Snapshot               | Broadly shared sites now, including old "Everyone except external users" (EEEU) grants |
| EEEU report                            | Activity, last 28 days | New EEEU sharing                                                                       |
| Sharing links report                   | Activity, last 28 days | New sharing links                                                                      |
| Sensitivity labels applied             | Snapshot               | Where labelled files sit, not how shared                                               |

- **Trap:** activity reports never show grants older than 28 days. Pre-Copilot cleanup starts with the snapshot.

| Fix                          | Changes access?      | Effect                                                                       |
| ---------------------------- | -------------------- | ---------------------------------------------------------------------------- |
| Restricted Content Discovery | No                   | Site hidden from Copilot and org-wide search (SharePoint only, not OneDrive) |
| Restricted access control    | Yes                  | Only chosen groups get in, whatever permissions say                          |
| Site access review           | Only when owner acts | Site owner fixes permissions                                                 |

- Restricted Content Discovery can take over a week on sites with more than 500,000 items.
- Site access reviews start from a data access governance report, up to 100 sites at once from the web view.
- EEEU exposure is internal; external-sharing controls do not fix it.

**Microsoft Purview DSPM**

- **Default data risk assessment**: automatic, weekly, top 100 SharePoint sites by **usage**.
- **Custom** assessment with item-level scan: SharePoint only, up to 10 sites, needs a registered Entra app. Lets you remove sharing links, label, notify owners.
- Protect-tab options: Restrict access by label (DLP for the Microsoft 365 Copilot location, labelled items only), Restrict all items (Restricted Content Discovery on the site), Auto-labeling (label unlabelled sensitive files), Retention (delete stale content).
- How DSPM sees AI activity:

| AI app                           | Needs                                                                   |
| -------------------------------- | ----------------------------------------------------------------------- |
| Microsoft 365 Copilot and agents | Purview auditing on                                                     |
| Third-party AI websites          | Devices onboarded to Purview, plus Purview browser extension for Chrome |
| Foundry / Azure OpenAI apps      | "Data security for AI interactions" in Defender for AI Services         |

- Completely empty AI views → check auditing first.

**Copilot Studio real-time protection**

- Set up **per Power Platform environment** (Security > Threat detection). No tenant-wide inheritance. Uses an Entra app with a federated credential.
- Default error behaviour **fails open** ("Allow the agent to respond"). Choose "Block the query" to fail closed.
- Only **generative orchestration** agents are evaluated; classic topic-based agents skip it.
- Defender side: keep the **Default rule** (audit) and add scoped **custom rules** that block. Alerts need the Microsoft 365 connector.

**Microsoft Entra Agent ID**

| Access pattern        | Token subject  | Target the CA policy at                         |
| --------------------- | -------------- | ----------------------------------------------- |
| Autonomous / app-only | Agent identity | Agent identity or its blueprint (Agents option) |
| On-behalf-of a user   | The user       | The users or groups                             |
| Agent user account    | Agent user     | Agent users                                     |

- Scale with **custom security attributes**: include all agents, exclude by an approval attribute, Block.
- **Agent risk** condition (ID Protection) blocks high-risk agents. Sign-in risk and service principal risk do not apply. Start in Report-only.
- Licensing: Microsoft 365 E7, or Agent 365 plus at least Entra ID P1 or Microsoft 365 E3. P1 alone does not cover agents.
- **Owner** (technical: modify, re-enable, restore, hard-delete) vs **sponsor** (business: disable, soft-delete, request access packages; cannot re-enable) vs **manager** (request access packages).
- Sponsor groups: dynamic groups or assigned Microsoft 365 groups. Not assigned security groups or role-assignable groups.
- **Access packages** give agents approved, expiring access. Direct group membership and admin consent have no expiry or review.
- **Blast radius**: Defender portal AI agents inventory plus attack paths (Foundry, Bedrock, Vertex agents). Copilot Studio agents are discovery-only there; use the AI Agents queries in Advanced hunting.

**AI Gateway in API Management for Foundry**

- Needs a **v2-tier** APIM in the same tenant and subscription, with API Management Service Contributor or Owner. Create new = Basic v2. Private Foundry → Standard v2 / Premium v2 with private endpoint, or Premium v2 VNet injection.
- Per-project TPM limit exceeded → **429**. Token quota used up → **403** until reset.
- `llm-content-safety`: inbound checks prompts, outbound checks completions; `shield-prompt="true"` adds jailbreak detection; threshold N blocks severity N and above.
- `authentication-managed-identity` removes stored Foundry keys. `validate-jwt` checks callers' tokens instead.

**Defender for AI Services and the dashboard**

- Enable per subscription. Alerts (jailbreak, data leakage, credential theft) flow into Defender XDR.
- **User prompt evidence** adds prompt segments to alerts. **UserSecurityContext** (EndUserId, SourceIP) from the app names the end user.
- **Data and AI security dashboard** needs the Microsoft.Security provider and the Security explorer role. Each tile maps to a plan (Defender CSPM + sensitive data discovery, Defender for AI Services, Storage, Databases). Diagnose empty tiles by plan.

**Foundry guardrails**

- Intervention points: user input, tool call, tool response, output. Indirect prompt injection from grounding data → indirect attack control at **tool response**.
- An agent's own guardrail **fully replaces** its model deployment's guardrail; no merge. No agent guardrail → it inherits the deployment's.
- Agents support annotate-and-block only. Some preview risks (Groundedness, Spotlighting) don't apply to agents. Tool-point controls need tools with moderation support; a custom MCP server is not scanned.

**Microsoft 365 admin center agent registry**

- **Block**: tenant-wide, reversible (for SharePoint and Foundry agents, Copilot Chat only). **Delete**: 30-day soft delete. **Stop** (Foundry only): deallocates compute, cuts off every caller, needs Azure AI Owner. **Assign a new owner** transfers ownership; **Add an owner** is additive.

📖 Full lesson: [SC-500 Security for AI: Copilot Oversharing, Purview DSPM, Entra Agent ID, Foundry Guardrails and Defender for AI](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-security-for-ai-agents-copilot-foundry/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

## 3.2 Implement security for servers and virtual machines (VMs)

**Disk encryption**

| Option                           | Covers                                          | Use when                                         |
| -------------------------------- | ----------------------------------------------- | ------------------------------------------------ |
| SSE, platform keys               | Persisted disks, snapshots, images              | Default baseline                                 |
| SSE, customer-managed keys (DES) | Same, your key                                  | You must control or revoke the key               |
| Double encryption at rest        | Same, two layers                                | Two at-rest layers required                      |
| Encryption at host               | Adds temp disk, caches, data flow; no guest CPU | Recommended for new VMs                          |
| Azure Disk Encryption            | In-guest BitLocker / DM-Crypt                   | Existing VMs only; retires 15 September 2028     |
| Confidential disk encryption     | Confidential VM OS disk, keys bound to vTPM     | Data in use must be protected from host/operator |

- **Trap:** SSE never encrypts temp disks or caches.
- ADE → encryption at host has no in-place path: decrypt, create new upload disks, copy data, new VM with encryption at host.
- **Disk encryption set** reaches Key Vault as its managed identity: Key Vault Crypto Service Encryption User (RBAC) or Get/Wrap/Unwrap (access policies). Turn on **automatic key rotation** on the DES. Disabling the key shuts the VMs down.

**Azure Bastion**

| SKU       | Adds                                                                             |
| --------- | -------------------------------------------------------------------------------- |
| Developer | Free, shared, one VM at a time, same VNet only                                   |
| Basic     | Dedicated host, peered VNets                                                     |
| Standard  | Native client, file transfer, host scaling, IP-based connection, shareable links |
| Premium   | Session recording, private-only deployment (no public IP)                        |

- Upgrade only, never downgrade. Diagnostic logs are not session recordings.
- AzureBastionSubnet (/26 or larger) NSG inbound: 443 from Internet, GatewayManager, AzureLoadBalancer; 8080/5701 VNet-to-VNet. Outbound: 3389/22 to VirtualNetwork, 8080/5701, 443 to AzureCloud, 80 to Internet.
- Target subnet: allow 3389/22 only from the Bastion subnet range.

**Just-in-time VM access**

- Part of **Defender for Servers Plan 2** only. Adds deny rules to the NSG (or a classic-rule Azure Firewall via DNAT); approved requests add a time-limited allow for the requester's IP. Defaults: ports 22, 3389, 5985, 5986; three-hour maximum.
- **Trap:** an existing allow rule for the port keeps it open. Remove it.
- Firewall Manager policy-based firewalls are not supported. A VM with no NSG or supported firewall cannot use JIT.
- Request = `jitNetworkAccessPolicies/initiate/action` plus reads. Configure = `jitNetworkAccessPolicies/write` plus `virtualMachines/write`. `virtualMachines/login/action` is unrelated.
- Find candidates via the recommendation "Management ports of virtual machines should be protected with just-in-time network access control". Audit requests in the **Activity log**.

**Azure Arc**

- Onboard at scale with a service principal holding **Azure Connected Machine Onboarding** (connect only).
- Local `azcmagent config` controls stop even Owners: extension allowlist/blocklist, **monitor mode** (monitoring/security extensions only, machine configuration off), `guestconfiguration.enabled`.

**Defender for Servers**

| Machine                                  | Path                                                     |
| ---------------------------------------- | -------------------------------------------------------- |
| Azure VM                                 | Plan on the subscription (Plan 1 can be per VM)          |
| On-premises needing full features        | Azure Arc                                                |
| Already running MDE sensor, no new agent | Direct onboarding (Plan 1 features, no Azure Policy)     |
| AWS / GCP                                | Multicloud connector, ideally with Arc auto-provisioning |

| Capability                           | Plan 1 | Plan 2 |
| ------------------------------------ | ------ | ------ |
| Defender for Endpoint EDR            | Yes    | Yes    |
| Agent-based MDVM, software inventory | Yes    | Yes    |
| MDVM premium, JIT, FIM, OS baselines | No     | Yes    |
| Agentless scanning incl. malware     | No     | Yes    |

- Plan 1 can be enabled per resource. Plan 2 is subscription-on, then resource-off.
- Endpoint protection deploys MDE.Windows / MDE.Linux. Older Windows Server needs the Unified solution opt-in ("Partial" status → Fix). Tag `ExcludeMdeAutoUpdate = true` to manage Linux package versions. Machines in another MDE tenant must be offboarded first.
- **Agentless scanning**: Defender CSPM gives vulnerabilities, software and secrets; Plan 2 adds malware. Fixed 24-hour cycle, running VMs only. Skips Ultra and Premium SSD v2 disks, more than 14 disks; over 4 TB scans the OS disk only. CMK disks need key access for the **Defender for Cloud Servers Scanner Resource Provider**.

**Trusted launch and Machine Configuration**

- Trusted launch (default for Gen2): Secure Boot, vTPM, boot integrity monitoring (Guest Attestation extension). Need an unsigned driver → clear Secure Boot only and suppress the attestation alert.
- Gen1 → Trusted launch: convert to GPT, move Backup to Enhanced policy, suspend BitLocker, change security type.
- **Machine Configuration** on Azure VMs needs the extension plus a **system-assigned** managed identity. Arc servers already have the agent unless disabled locally.
- Modes: Audit, ApplyAndMonitor (apply once), **ApplyAndAutoCorrect** (fixes drift). Apply modes are DeployIfNotExists, so existing machines need a remediation task.

📖 Full lesson: [SC-500 Server and VM Security: Disk Encryption, Bastion, JIT, Arc and Defender for Servers](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-vm-security-bastion-jit-defender-for-servers/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

## 3.3 Implement security for application platform services

**Defender for Containers**

| Component                                   | Needs sensor?          | Gives                                                       |
| ------------------------------------------- | ---------------------- | ----------------------------------------------------------- |
| Agentless registry vulnerability assessment | No                     | Image findings before deployment                            |
| Agentless Kubernetes discovery              | No                     | Inventory, posture, attack paths                            |
| Kubernetes audit-log detections             | No                     | Suspicious API activity alerts                              |
| Defender sensor (eBPF DaemonSet)            | Yes                    | Runtime process detection, drift blocking, gated deployment |
| Azure Policy for Kubernetes                 | No (Gatekeeper add-on) | Audit/deny pod specs                                        |

- Block privileged pod specs → Azure Policy for Kubernetes with Deny. Block images with critical CVEs → **gated deployment** (needs registry findings plus the sensor).

**AKS**

- Make Entra the only way in: `az aks update --disable-local-accounts`, then `az aks rotate-certs` on existing clusters so old admin kubeconfigs stop working.
- Azure RBAC for Kubernetes: Cluster User Role (download kubeconfig only), RBAC Reader / Writer / Admin (namespace-scopable), RBAC Cluster Admin. Generic Reader cannot list pods.
- **Private cluster** (no public API endpoint, usually at creation) vs **authorized IP ranges** (public endpoint filtered, settable later).
- Network policies (Cilium or Calico) filter pod-to-pod traffic; NSGs cannot see pod labels.
- **Workload ID**: OIDC issuer, annotated service account, federated credential (issuer, subject `system:serviceaccount:<ns>:<sa>`, audience `api://AzureADTokenExchange`), pod label. AADSTS70021 = mismatched federated credential. Pod-managed identity is retired.

**Container Registry, Instances and Apps**

- ACR: AcrPull (via `--attach-acr` for AKS), AcrPush for builds, **tokens with scope maps** for clients that cannot use Entra. Admin user should stay disabled. Private endpoints, IP rules and CMK need **Premium**.
- ACI: secure environment variables are hidden from properties; secret volumes deliver files; VNet deployment needs a delegated subnet.
- Container Apps: environment external/internal × app ingress (anywhere / environment only / disabled). Per-app **IP ingress restrictions**. Key Vault reference secrets via managed identity with Key Vault Secrets User; versionless URI picks up new versions.

**Functions, Logic Apps, App Service**

| Functions plan   | Private endpoint | VNet integration | Scale to zero |
| ---------------- | ---------------- | ---------------- | ------------- |
| Consumption      | No               | No               | Yes           |
| Flex Consumption | Yes              | Yes              | Yes           |
| Elastic Premium  | Yes              | Yes              | No            |
| Dedicated        | Yes              | Yes              | No            |

- Require Entra tokens without code → App Service Authentication (Easy Auth). Keys identify apps, not users.
- Identity-based storage: `AzureWebJobsStorage__accountName` plus a data role such as Storage Blob Data Owner.
- Logic Apps: one auth scheme per Request-trigger call (SAS or OAuth); separate IP restrictions for triggers and run history; secure inputs vs secure outputs per step.
- App Service: lock to your Front Door with **AzureFrontDoor.Backend** plus an **X-Azure-FDID** header filter. SCM site can have its own rules. Turn off FTP and SCM basic auth separately. HTTPS Only redirects; minimum inbound TLS has separate site and SCM settings.

**WAF and API Management**

- WAF blocks only in **Prevention** mode. Front Door Standard has custom rules; managed rule set and bot protection need **Premium**.
- Tune with per-rule exclusions or per-site/per-URI policies, not by disabling rules.
- Custom rules run before managed rules, lowest priority number first; Allow stops evaluation.
- APIM: `rate-limit-by-key` (per IP etc.), `validate-jwt` (any OIDC issuer) vs `validate-azure-ad-token` (Entra only). Back end: `authentication-managed-identity` or `authentication-certificate` (mTLS, certificate from Key Vault).

📖 Full lesson: [SC-500 Application Platform Security: AKS, Containers, Functions, App Service, WAF and API Management](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-aks-containers-app-service-waf-api-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

[← Back to the study guide](../README.md)
