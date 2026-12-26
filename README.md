# SC-500 Study Guide: Microsoft Certified: Cloud and AI Security Engineer Associate

A free, open study guide for the **Microsoft Certified: Cloud and AI Security Engineer Associate (SC-500)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Manage identity, access, and governance](#domain-1-manage-identity-access-and-governance)
  - [Domain 2: Secure storage, databases, and networking](#domain-2-secure-storage-databases-and-networking)
  - [Domain 3: Secure compute](#domain-3-secure-compute)
  - [Domain 4: Manage and monitor security posture](#domain-4-manage-and-monitor-security-posture)
- [How to study for SC-500](#how-to-study-for-sc-500)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | SC-500 |
| Level | Associate |
| Questions | 40–60 |
| Time limit | 120 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $165 (US; varies by country) |
| Valid for | 1 year (free renewal) |

Exam details change. Always confirm them in the official [Microsoft SC-500 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-500) from Microsoft Learn.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Manage identity, access, and governance](#domain-1-manage-identity-access-and-governance) | 24% | 3 |
| 2 | [Secure storage, databases, and networking](#domain-2-secure-storage-databases-and-networking) | 28% | 3 |
| 3 | [Secure compute](#domain-3-secure-compute) | 24% | 3 |
| 4 | [Manage and monitor security posture](#domain-4-manage-and-monitor-security-posture) | 24% | 3 |

That is 4 domains and 12 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-manage-identity-access-and-governance.md) | Manage identity, access, and governance: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-secure-storage-databases-and-networking.md) | Secure storage, databases, and networking: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-secure-compute.md) | Secure compute: condensed revision notes per topic |
| [Domain 4 notes](notes/domain-4-manage-and-monitor-security-posture.md) | Manage and monitor security posture: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Manage identity, access, and governance

**Weight: 24%.** Microsoft Entra ID access controls (PIM, Conditional Access, authentication methods, app identities, managed identities), Azure Key Vault, and governance with Azure Policy, Defender for Cloud, RBAC and locks.

📝 Revision notes: [Domain 1: Manage identity, access, and governance](notes/domain-1-manage-identity-access-and-governance.md)

- [ ] **Secure access to resources by using Microsoft Entra ID**
  <br>Implement and configure Privileged Identity Management (PIM); Implement conditional access policies; Implement and configure authentication methods, including multifactor authentication (MFA) and passwordless; Implement and configure identity for applications, including enterprise applications and app registrations; Manage OAuth permission grants and consent settings; Implement and configure managed identities for Azure resources.
  - 📖 Lesson: [SC-500 Microsoft Entra ID Access: PIM, Conditional Access, MFA, App Identity and Managed Identities](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-entra-id-pim-conditional-access-mfa/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Eligible vs active decides standing access; permanent vs time-bound decides when the assignment ends. Break-glass accounts are the one deliberate permanent-active exception.
  - Must know: PIM activation maximum duration caps each elevation; an authentication context on activation (not the plain MFA checkbox) forces a specific strength such as phishing-resistant MFA.
- [ ] **Secure secrets and keys by using Azure Key Vault**
  <br>Deploy Key Vault; Configure Key Vault settings; Configure access to Key Vault; Configure firewall settings on Key Vault; Manage keys, secrets, and certificates; Scan for secrets by using Defender Cloud Security Posture Management (Defender CSPM); Implement Defender for Key Vault.
  - 📖 Lesson: [Secure Secrets and Keys with Azure Key Vault (SC-500)](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-azure-key-vault-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Standard vaults protect keys in software; Premium adds multitenant HSM-protected keys and BYOK; Managed HSM is single-tenant with a customer-held security domain but stores keys only; Azure Cloud HSM is an IaaS HSM cluster that does not serve Azure service CMKs.
  - Must know: Soft delete retention (7–90 days) is fixed at vault creation; purge protection is irreversible and blocks purging, not recovery; CMK integrations such as Azure Storage require both.
- [ ] **Implement governance to enforce security and regulatory compliance**
  <br>Implement and configure security controls by using Azure Policy, including built-in and custom policy definitions; Evaluate regulatory compliance by using Microsoft Defender for Cloud; Implement and configure security controls in Defender for Cloud, including security standards and recommendations; Implement resource locks; Manage Azure built-in role assignments; Manage custom roles, including Azure roles and Microsoft Entra roles; Evaluate and remediate overprivileged access assignments by using Azure role-based access control (RBAC); Configure security controls for backup protection by using Azure Backup security features; Implement and configure security controls by using infrastructure as code.
  - 📖 Lesson: [SC-500 Azure Governance: Policy, Defender for Cloud Compliance, Locks, RBAC and Backup Security](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-azure-governance-policy-rbac/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Deny fails a non-compliant create or update; modify fixes it so the deployment succeeds; audit only reports; denyAction is the effect that blocks deletes.
  - Must know: Existing resources are only reported until a remediation task runs; only modify and deployIfNotExists support remediation, and the task runs as the assignment's managed identity, which needs the definition's roleDefinitionIds roles (granted automatically only in the portal).

### Domain 2: Secure storage, databases, and networking

**Weight: 28%.** Storage account and Azure SQL security with Defender protections, and network security: NSGs/ASGs, Virtual Network Manager, Virtual WAN, VPN, Entra Private Access, Private Link and Azure Firewall.

📝 Revision notes: [Domain 2: Secure storage, databases, and networking](notes/domain-2-secure-storage-databases-and-networking.md)

- [ ] **Implement security for storage accounts**
  <br>Implement and configure security for storage accounts; Configure Azure Storage firewall rules; Implement Defender for Storage threat protection configurations; Manage access to storage, including access policies.
  - 📖 Lesson: [SC-500 Azure Storage Account Security: Firewall, Defender for Storage, Encryption, SAS and Access](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-storage-account-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Secure transfer required refuses HTTP and unencrypted SMB; minimum TLS only constrains connections that already use TLS; neither is encryption at rest.
  - Must know: Disabling Allow Blob anonymous access at the account overrides every container's access level; enforce it at scale with Azure Policy Deny (fail the deployment), Audit (report) or Modify (silently fix).
- [ ] **Implement security for databases**
  <br>Implement platform-level security configurations in Azure SQL; Configure database auditing for Azure SQL Database and Azure SQL Managed Instance; Configure Defender for Databases protection across Azure database services.
  - 📖 Lesson: [SC-500 Database Security: Azure SQL Hardening, Auditing and Defender for Databases](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-sql-security-auditing-defender-for-databases/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: A database-level IP rule (T-SQL only, stored in the database) opens one database; any server-level rule opens every database on the server; virtual network rules match Azure subnets, not internet IPs.
  - Must know: Allow Azure services (AllowAllWindowsAzureIps, 0.0.0.0) admits every Azure resource in every tenant; replace it with a virtual network rule or private endpoint and turn it off.
- [ ] **Implement security for Azure network services**
  <br>Implement and manage network security groups (NSGs) and application security groups (ASGs); Implement and configure network access policies by using Azure Virtual Network Manager; Configure security for an Azure Virtual WAN; Implement and configure security for virtual private network (VPN) connections; Implement and configure Microsoft Entra Private Access; Configure Azure private endpoints to secure access to Azure platform as a service (PaaS) resources; Configure Azure Private Link services to secure access to network resources; Implement and configure Azure Firewall; Evaluate effective security rules by using Azure Network Watcher diagnostics.
  - 📖 Lesson: [SC-500 Network Security: NSGs, Virtual Network Manager, VPN, Private Link and Azure Firewall](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-network-security-nsg-firewall-private-link/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: NSGs stop at the first matching rule by priority; specificity and action don't matter, and subnet and NIC NSGs must both allow a flow.
  - Must know: AllowVnetInBound admits peered and gateway-connected networks; a custom deny-all also hides the AzureLoadBalancer probe allowance.

### Domain 3: Secure compute

**Weight: 24%.** Securing AI workloads and agents (Purview DSPM, Entra Agent ID, Foundry guardrails, Defender for AI), servers and VMs (encryption, Bastion, JIT, Arc, Defender for Servers) and application platforms (containers, AKS, Functions, App Service, WAF, API Management).

📝 Revision notes: [Domain 3: Secure compute](notes/domain-3-secure-compute.md)

- [ ] **Implement security for AI**
  <br>Identify overexposure of data in SharePoint; Identify risks related to Microsoft Copilot and AI apps by using Microsoft Purview Data Security Posture Management (DSPM); Enable and configure real-time protection for Microsoft Copilot Studio agents; Implement conditional access for Microsoft Entra Agent ID; Analyze blast radius for security risks related to Entra Agent ID by using Defender XDR; Manage Entra Agent ID access; Configure and deploy AI Gateway in Azure API Management for Microsoft Foundry; Enable Defender for AI Service in Cloud Workload Protection in Defender for Cloud; Configure guardrails for agent security in Foundry; Monitor AI security by using the Data and AI security dashboard in Defender for Cloud; Manage agents in Microsoft 365 admin center.
  - 📖 Lesson: [SC-500 Security for AI: Copilot Oversharing, Purview DSPM, Entra Agent ID, Foundry Guardrails and Defender for AI](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-security-for-ai-agents-copilot-foundry/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Copilot only shows what users can already open, so oversharing is the AI risk: the site permissions snapshot report finds old exposure, while activity reports only look back 28 days.
  - Must know: Restricted Content Discovery hides a site from Copilot and org-wide search without changing access; restricted access control denies entry outside chosen groups; a site access review hands the fix to site owners.
- [ ] **Implement security for servers and virtual machines (VMs)**
  <br>Implement and configure disk encryption; Plan and implement Azure Bastion; Enable and enforce use of just-in-time (JIT) VM access; Extend security controls to hybrid and multicloud servers by using Azure Arc; Onboard servers to Defender for Servers in Defender for Cloud, including hybrid and multicloud scenarios; Configure Defender for Servers settings, including vulnerability scanning, and endpoint detection and response (EDR); Implement and manage agentless scanning for VMs in Defender for Servers; Configure security features on a VM, including secure boot, virtual Trusted Platform Module (vTPM), integrity monitoring, and security type; Enforce security configuration of Azure-managed servers by using Azure Machine Configuration.
  - 📖 Lesson: [SC-500 Server and VM Security: Disk Encryption, Bastion, JIT, Arc and Defender for Servers](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-vm-security-bastion-jit-defender-for-servers/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: SSE never encrypts temp disks or caches; encryption at host does, on the host with no guest CPU. Azure Disk Encryption retires on 15 September 2028, and moving off it means new upload disks and a new VM, not snapshots.
  - Must know: A disk encryption set reaches Key Vault as its managed identity: Key Vault Crypto Service Encryption User on RBAC vaults; turn on DES automatic key rotation; disabling the key shuts the VMs down.
- [ ] **Implement security for application platform services**
  <br>Detect misconfigurations and runtime risks in container workloads by using Defender for Containers; Implement and configure security controls for Azure Kubernetes Service (AKS); Implement and configure security controls for Azure Container Registry; Implement and configure security controls for Azure Container Instances and Azure Container Apps; Implement and configure security controls for Azure Functions, including authentication and network access; Implement and configure security controls for Azure Logic Apps; Implement and configure security controls for Azure App Service; Implement and configure Azure Web Application Firewall; Implement security policies for back-end API protection by using API Management.
  - 📖 Lesson: [SC-500 Application Platform Security: AKS, Containers, Functions, App Service, WAF and API Management](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-aks-containers-app-service-waf-api-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Defender for Containers: registry scanning, discovery and audit-log alerts are agentless; process-level runtime detection, drift blocking and gated deployment need the Defender sensor.
  - Must know: Azure Policy for Kubernetes blocks pod specs (privileged, host access) at admission; gated deployment blocks images on their existing vulnerability findings.

### Domain 4: Manage and monitor security posture

**Weight: 24%.** Defender for Cloud posture management (CSPM, compliance, workload protection, multicloud connectors, EASM), Microsoft Sentinel data collection and automation, and Microsoft Security Copilot.

📝 Revision notes: [Domain 4: Manage and monitor security posture](notes/domain-4-manage-and-monitor-security-posture.md)

- [ ] **Manage security posture by using Defender for Cloud**
  <br>Identify security risks by using Defender CSPM; Evaluate compliance against security frameworks by using Defender for Cloud; Enable and configure Defender for Cloud workload protection plans; Connect hybrid cloud and multicloud environments to Defender for Cloud, including Amazon Web Services (AWS) and Google Cloud Platform (GCP); Configure Microsoft Defender Vulnerability Management settings for Azure VMs; Discover unprotected assets and vulnerabilities by using Microsoft Defender External Attack Surface Management (EASM).
  - 📖 Lesson: [SC-500 Defender for Cloud Posture: Defender CSPM, Compliance, Workload Plans, AWS/GCP Connectors and EASM](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-defender-for-cloud-cspm-multicloud-easm/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Secure score, the compliance dashboard with MCSB, workflow automation and continuous export are free; assessments against other standards (PCI DSS, ISO, CIS), custom recommendations, attack paths, cloud security explorer, governance rules, agentless scanning, data posture and the EASM integration need Defender CSPM.
  - Must know: Classic secure score counts only GA built-in MCSB recommendations, and a resource earns a control's points only when every recommendation in that control is resolved.
- [ ] **Implement activity and event collection in Microsoft Sentinel**
  <br>Create and connect workspaces in Microsoft Sentinel; Assign roles in Microsoft Sentinel; Implement and use content hub solutions; Configure and use Microsoft data connectors for Azure resources; Implement and configure syslog and Common Event Format (CEF) event collections; Implement and configure collection of Windows Security events by using data collection rules, including Windows Event Forwarding (WEF); Create custom log tables in the workspace to store ingested data; Implement automation rules and playbooks in Microsoft Sentinel; Implement data retention in Microsoft Sentinel data stores; Query Microsoft Purview Audit in Defender XDR.
  - 📖 Lesson: [SC-500 Microsoft Sentinel: Workspaces, Roles, Data Connectors, Automation Rules and Retention](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/microsoft-sentinel-data-connectors-automation-retention/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Enabling Microsoft Sentinel needs Contributor on the subscription; Defender for Cloud default workspaces aren't eligible, and a Sentinel workspace can't be moved afterwards.
  - Must know: In the Defender portal one workspace is primary, and the Defender XDR connector follows it; the other workspaces stay connected as secondary.
- [ ] **Implement Microsoft Security Copilot**
  <br>Configure workspaces for Security Copilot; Manage permissions and roles in Security Copilot; Enable and configure plugins; Enable and configure Microsoft agents and Security Store agents.
  - 📖 Lesson: [SC-500 Microsoft Security Copilot: Workspaces, Roles, Plugins and Agents](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-security-copilot-workspaces-plugins-agents/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
  - Must know: Data storage location is fixed when a workspace is created; new residency needs mean a new workspace, and in-region processing also needs prompt evaluation set to that geography instead of evaluate anywhere.
  - Must know: One capacity serves one workspace and SCUs are never shared; provisioned units bill every hour, overage units bill only when used, and exhausted units throttle users until the next billing hour.

## How to study for SC-500

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [SC-500 revision notes](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide), free with an account.
2. **Practice straight after reading.** Answer [SC-500 practice questions](https://www.savemycert.com/practice/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [SC-500 mock exam](https://www.savemycert.com/mocks/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [SC-500 cheat sheet](https://www.savemycert.com/cheat-sheet/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked SC-500 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Microsoft SC-500 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-500): the official source (Microsoft Learn)
- [SC-500 certification overview](https://www.savemycert.com/certifications/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)
- [SC-500 revision notes](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide): every lesson, free with an account
- [SC-500 practice questions](https://www.savemycert.com/practice/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide): with an explanation on every option
- [SC-500 mock exams](https://www.savemycert.com/mocks/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [SC-500 cheat sheet](https://www.savemycert.com/cheat-sheet/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft Learn. Microsoft Certified: Cloud and AI Security Engineer Associate and SC-500 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
