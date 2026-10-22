# Domain 4: Manage and monitor security posture (24%)

Microsoft weights this domain at 20–25%. Three tools: Defender for Cloud for posture and workload protection (including AWS, GCP and EASM), Microsoft Sentinel for collecting events and automating response, and Microsoft Security Copilot. Questions usually ask which plan unlocks a feature, which role is least privilege, which connector or table data lands in, or what a setting does and does not change.

## 4.1 Manage security posture by using Defender for Cloud

**Foundational CSPM vs Defender CSPM**

| Capability                                                        | Foundational (free) | Defender CSPM (paid) |
| ----------------------------------------------------------------- | ------------------- | -------------------- |
| MCSB recommendations, secure score, inventory                     | Yes                 | Yes                  |
| Compliance dashboard with MCSB                                    | Yes                 | Yes                  |
| Workflow automation, continuous export                            | Yes                 | Yes                  |
| Other regulatory standards (PCI DSS, ISO 27001, CIS, NIST)        | No                  | Yes                  |
| Custom recommendations                                            | No                  | Yes                  |
| Attack paths, cloud security explorer, risk prioritization        | No                  | Yes                  |
| Governance rules                                                  | No                  | Yes                  |
| Agentless machine scanning, data and AI posture, EASM integration | No                  | Yes                  |

- **Trap:** workload protection plans (Storage, Resource Manager, Servers Plan 1) are not posture plans and do not produce attack paths.
- Plan components have their own switches. Turning off agentless scanning removes the data attack paths depend on, while the plan still shows On.

**Secure score (classic)**

- Counts only **GA, built-in MCSB** recommendations. Preview recommendations and custom ones don't count.
- Points per **control**: a resource is healthy for a control only when every recommendation in it is resolved.
- Recalculated roughly every eight hours. Assigning owners does not change the score; a governance grace period can keep in-deadline findings from lowering it.

**Attack paths vs cloud security explorer**

- Attack paths = precomputed chains (entry point → target). Explorer = your own graph queries. Both need Defender CSPM; Security Reader can view.
- No paths despite vulnerable exposed VMs → check that **agentless scanning** is on.
- Resolved paths can take up to 24 hours to disappear. "Additional recommendations" don't break the path.
- With Servers Plan 2 alone, the explorer only runs queries about keys and secrets on machines.

**Governance rules**

- Assign an owner (by resource tag or email) and a due date (7, 14, 30 or 90 days) to matching recommendations, with weekly emails. Defender CSPM feature.
- Grace period protects secure score until overdue. Choose "apply to existing recommendations" to cover the backlog.
- Management-scope rules apply before single-scope rules, then priority (1 is highest).
- Not the same as email notifications (alerts), workflow automation (Logic Apps) or a Policy modify effect.

**Compliance evidence**

| Need                           | Use                              |
| ------------------------------ | -------------------------------- |
| Your status against a standard | Download report (PDF/CSV)        |
| Azure's own certifications     | Audit reports                    |
| Microsoft's part of a control  | Microsoft Actions tab            |
| Process controls               | Manual attestation with evidence |

- Assessments refresh about every 12 hours.
- **Trap:** Security Reader cannot see the compliance data; **Reader** can (least-privilege fix for an empty dashboard).
- MCSB is default for Azure, AWS and GCP. AWS also gets AWS Foundational Security Best Practices; GCP gets GCP Default. Other standards need Defender CSPM.

**Getting data out**

- **Continuous export** → Log Analytics (queries, Sentinel) or Event Hubs (third-party SIEMs). Streaming = per change; Snapshots = full state weekly (`IsSnapshot`).
- **Workflow automation** triggers: alerts, recommendations or regulatory compliance. An alert-triggered Logic App never fires for compliance changes. Deploy at scale with the matching "Deploy Workflow Automation" DeployIfNotExists policy + remediation task.

**Workload protection plans**

| Plan                                | Single resource?                             |
| ----------------------------------- | -------------------------------------------- |
| Storage                             | Yes                                          |
| SQL / open-source databases         | Yes                                          |
| Servers Plan 1                      | Yes (enable and disable)                     |
| Servers Plan 2                      | No: subscription on, then disable per server |
| Key Vault, App Service, most others | No                                           |

- Onboard every current and future subscription → assign "Enable Microsoft Defender for Cloud on your subscription" at the management group, plus a remediation task for existing ones.

**AWS, GCP and hybrid**

|                    | AWS                                                 | GCP                                    |
| ------------------ | --------------------------------------------------- | -------------------------------------- |
| Org onboarding     | Management account (not delegated admin) + StackSet | Management project + gcloud script     |
| Auth               | IAM roles via federated trust                       | Workload identity federation (no keys) |
| After plan changes | Redeploy CloudFormation template                    | Rerun the script                       |

- StackSet error "You must enable organizations access..." → enable trusted access between StackSets and Organizations.
- EC2 servers: Contributor creates the connector, Owner needed for Arc auto-provisioning; SSM Agent with AmazonSSMManagedInstanceCore.
- GCP "missing permissions" after a plan change → regenerate and rerun the script.
- On-premises servers → Azure Arc, inheriting the subscription's plan.

**Defender Vulnerability Management for VMs**

- Agent-based: "Vulnerability assessment for machines" with MDVM selected; Servers Plan 1 or 2; Defender for Endpoint extension; continuous.
- Agentless: Servers Plan 2 or Defender CSPM; disk snapshots; fixed 24-hour cycle.
- CMK disks → Servers Scanner Resource Provider needs Key Vault Crypto Service Encryption User. Ultra / Premium SSD v2 / more than 14 disks / stopped VMs are not scanned. GCP CMK disks need the Compute Engine service agent with Cloud KMS CryptoKey Encrypter/Decrypter.

**Defender EASM**

- **CSPM integration**: included, finds internet-exposed cloud IPs for attack paths. **Standalone EASM resource**: separately billed; discovery groups, asset states, dashboards (OWASP Top 10, CWE Top 25, GDPR, CISA), data connections.
- Seeds: domains, IP blocks, hosts, email contacts, ASNs, Whois orgs (no private ranges). Weekly recurrence recommended.
- States: Approved Inventory (owned; the only state in data connections), Candidate, Dependency, Monitor Only, Requires Investigation.
- A "Potential" CVE insight you verified as not applicable → mark the observation non-applicable; don't change the asset state.

📖 Full lesson: [SC-500 Defender for Cloud Posture: Defender CSPM, Compliance, Workload Plans, AWS/GCP Connectors and EASM](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-defender-for-cloud-cspm-multicloud-easm/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

## 4.2 Implement activity and event collection in Microsoft Sentinel

**Workspaces**

- Enabling Sentinel needs **Contributor on the subscription**. Entra directory roles grant no Azure permissions.
- The Defender for Cloud default workspace is not eligible: create your own.
- A Sentinel workspace cannot be moved afterwards. Plan location first.
- In the Defender portal, one workspace is **primary**; the Defender XDR connector follows it. Change the primary to correlate XDR with another workspace.

**Roles**

| Role                                      | Grants                                                    |
| ----------------------------------------- | --------------------------------------------------------- |
| Microsoft Sentinel Reader                 | View                                                      |
| Microsoft Sentinel Responder              | Reader + manage incidents                                 |
| Microsoft Sentinel Contributor            | Responder + create content, install Content hub solutions |
| Workbook Contributor                      | Save workbooks only                                       |
| Microsoft Sentinel Playbook Operator      | Run playbooks manually                                    |
| Logic App Contributor                     | Build/edit playbooks                                      |
| Microsoft Sentinel Automation Contributor | For Sentinel's service account only                       |

- Assign on the workspace's resource group. Sentinel Contributor alone cannot run playbooks.
- Automation rules run playbooks as Sentinel's **service account**. Greyed-out playbooks → Settings > Manage playbook permissions for that resource group, done by someone with **Owner** there.

**Content hub**

- Install a vendor solution (connectors, parsers, rule templates, workbooks) as Sentinel Contributor. Use **Install with dependencies** for solutions that rely on CEF/Syslog/Custom Logs via AMA.
- Templates are not active rules. Solutions are updated by you; standalone items update automatically.

**Connectors**

- Azure Activity and resource-log connectors deploy **diagnostic settings through Azure Policy**. Existing resources need a remediation task.
- Entra ID connector: AuditLogs with any licence; **SigninLogs need P1 or P2**.

|         | Syslog via AMA               | CEF via AMA                    |
| ------- | ---------------------------- | ------------------------------ |
| Table   | Syslog                       | CommonSecurityLog              |
| Sources | Linux hosts, network devices | Firewalls, security appliances |

- Linux forwarder (rsyslog/syslog-ng on port 514 + AMA). Non-Azure forwarders must be **Arc-enabled** to appear in the DCR.
- Minimum log level in the portal is inclusive. Exact levels → create the DCR through the API.
- **Duplicates** when Syslog and CEF DCRs collect the same facility. Fix: separate facilities, or an ingestion-time transformation on the Syslog DCR that drops CEF messages.

**Windows events**

- **Windows Security Events via AMA** → SecurityEvent. Event sets: All, Common, Minimal, Custom (XPath for exact event IDs).
- **Windows Forwarded Events** from a WEF collector → **WindowsEvent**. Built-in rules that query SecurityEvent won't match. Only the collector needs Arc.

**Custom tables and plans**

- Custom tables end in **\_CL** (stream `Custom-<name>_CL`). `_CF` is a custom column on a built-in table.
- Schema changes don't flow into the DCR. Add new columns to the stream declaration and transformation, or they stay empty.
- Apps that write files only → Custom Logs via AMA. Apps that can send → Logs ingestion API.

| Plan      | Use                                                        |
| --------- | ---------------------------------------------------------- |
| Analytics | Data detections use                                        |
| Basic     | High-volume troubleshooting; 30 days interactive           |
| Auxiliary | Cheapest; queryable for whole retention, some query limits |

**Automation rules**

- Triggers: incident created, incident updated, alert created. Playbook trigger must match. In the Defender portal, use the alert trigger for Sentinel analytics alerts.
- "Changed to" fires on a transition; "Equals" also matches unchanged values. "Updated by" separates analyst changes from automation.
- Rules run in ascending order per trigger and see earlier rules' changes. Expiration dates disable temporary rules automatically.

**Retention**

- Analytics retention up to two years (90 days included with Sentinel). Total retention up to 12 years.
- Table settings override the workspace default. Reductions have a 30-day grace period.
- **Search job** → matching rows into a `_SRCH` table. **Restore** → whole period into a temporary `_RST` table for full KQL.

**Purview Audit in Defender**

- Same unified audit log as the Purview portal. **View-Only Audit Logs** = search only (least privilege); Audit Logs also manages settings.
- Audit (Standard): 180 days. Audit (Premium, E5): one year for Exchange, SharePoint, OneDrive and Entra ID; other workloads 180 days unless a policy changes it.

📖 Full lesson: [SC-500 Microsoft Sentinel: Workspaces, Roles, Data Connectors, Automation Rules and Retention](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/microsoft-sentinel-data-connectors-automation-retention/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

## 4.3 Implement Microsoft Security Copilot

**Workspaces and capacity**

- A workspace has its own storage location, capacity, roles and plugin settings. Its name is unique in the tenant and cannot be changed.
- **Data storage location** (ANZ, EU, CH, UK, US) is fixed at creation. New residency need → new workspace.
- **Prompt evaluation location**: same geography, or evaluate anywhere. "Stay in the EU at rest and during processing" needs both set to EU.
- One capacity serves one workspace; SCUs are not pooled.

| Units            | Billing                                            |
| ---------------- | -------------------------------------------------- |
| Provisioned SCUs | Every hour, used or not                            |
| Overage SCUs     | Only when consumed after provisioned units run out |

- Out of units → throttled until the next billing hour.
- Pause: **disassociate** the capacity (billing stops, data kept). **Deleting** it loses session history and feedback. Also remove roles to keep users out.

**Per-workspace vs tenant-wide**

- Per workspace: roles, plugins, data sharing, file uploads, capacity.
- Tenant-wide: audit logging to Purview (Security Administrator only) and **which workspace each product's embedded and agent traffic uses** (default: oldest workspace).
- Rerouting a product: users need a role in the target workspace; stop agents' triggers and set agents up again (memory and feedback don't move).

**Roles**

- **Copilot owner** and **contributor** are platform roles, not Entra roles, and grant no data.
- Data comes via **on-behalf-of**: each plugin needs the user's own service role (e.g. Microsoft Sentinel Reader).
- Shared sessions need only the contributor role to view; plugin access isn't re-checked.
- Default assignment: **Recommended Microsoft Security roles**. Remove **Everyone** first; it cannot be added back.
- Only **role-assignable groups** (assigned membership, no dynamic groups). Several privileged Entra roles inherit Copilot owner; use security groups instead of handing those out. At least two owners always remain.

**Owners only**: plugin availability, who can upload files, custom plugin permissions, data sharing, capacity, usage dashboard.

**Plugins**

- Preinstalled plugins: All users or Owners only. Restricting Defender XDR or Natural language to KQL degrades Copilot in the Defender portal. After any restriction, new preinstalled plugins arrive Owners only.
- Plugins with a Set up button (e.g. Sentinel) are configured per user.
- Custom plugins: user-scope setting first, then tenant-scope. Upload as "Just me" to vet.
- Manifest: Descriptor + SkillGroups with Format **GPT**, **KQL** or **API**. KQL target Defender needs no workspace values; Sentinel needs TenantId, SubscriptionId, ResourceGroupName, WorkspaceName. API skills need **OpenAPI 3.0 or 3.0.1** (convert Swagger 2.0).

**Agents**

- Prefer an **agent identity** (Entra Agent ID) over a user account; grant exactly what it reads (e.g. Defender for Endpoint permissions and device groups).
- Conditional Access Optimization Agent: Security Administrator activates; it suggests by default and creates new policies in report-only only if allowed.
- **Security Store** partner agents: buy and cancel there (removing in Copilot doesn't stop charges); a Global Administrator approves access to Microsoft data; finish dependent plugin settings.

📖 Full lesson: [SC-500 Microsoft Security Copilot: Workspaces, Roles, Plugins and Agents](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-security-copilot-workspaces-plugins-agents/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

[← Back to the study guide](../README.md)
