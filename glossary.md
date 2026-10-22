# SC-500 Glossary

213 SC-500 terms and services, each in one plain-English sentence.

[A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x)

## A

- **ABAC condition**: A condition on a role assignment that grants a data action only when attributes such as a blob index tag match.
- **Access package**: An entitlement management bundle of access with approval and expiry.
- **Access restrictions**: App Service rules that allow or deny inbound traffic by IP, subnet or service tag, with optional header filters.
- **Active assignment**: A PIM assignment that grants the role immediately, with no activation step.
- **Admin consent workflow**: A process that lets users request an app they cannot consent to and routes the request to designated reviewers.
- **Agent identity blueprint**: The template that agent identities are created from.
- **Agent registry**: The Microsoft 365 admin center view for managing agent availability, ownership and lifecycle.
- **Agent risk**: A Conditional Access condition based on ID Protection's risk score for agent identities.
- **Agentless scanning**: Analysing VM disk snapshots out of band for vulnerabilities, software, secrets and malware, with nothing installed.
- **AI Gateway**: Azure API Management placed in front of a Microsoft Foundry resource to meter, filter and authenticate model traffic.
- **Allow Blob anonymous access**: An account-level switch that, when disabled, overrides every container's anonymous access level.
- **AllowAllWindowsAzureIps**: The 0.0.0.0 rule created by "Allow Azure services", which admits any Azure resource in any tenant.
- **Analytics retention**: The period during which table data is fully queryable and used by detections.
- **App registration**: The application object that defines an app in its home tenant, including redirect URIs, credentials and requested permissions.
- **App Service Authentication (Easy Auth)**: Built-in platform authentication that validates tokens before requests reach the app.
- **Application permission**: An API permission an app uses as itself, with no user present, which always needs admin consent.
- **Application security group (ASG)**: A named group of network interfaces used as a source or destination in NSG rules.
- **Approved Inventory**: The EASM state for assets you own, and the only state exported by data connections.
- **Assignment required**: An enterprise application setting that issues tokens only to assigned users and groups.
- **Attack path analysis**: Precomputed chains showing how an attacker could move from an exposed entry point to a critical resource.
- **Audit specification**: The T-SQL object that defines which server or database actions an audit records.
- **Auditing of Microsoft support operations**: Auditing that records what Microsoft support engineers do on your server during a support request.
- **Authentication context**: A tag that links an action, such as PIM activation, to a Conditional Access policy requiring step-up authentication.
- **Authentication methods policy**: The single Entra policy where authentication methods are enabled for users and groups.
- **Authentication strength**: A Conditional Access grant control that lists which authentication method combinations are acceptable.
- **Automation rule**: A Sentinel rule triggered by incident or alert events that changes properties or runs playbooks.
- **Auxiliary plan**: The lowest-cost table plan, queryable for its whole retention with some query limits.
- **Azure Arc-enabled server**: A non-Azure machine projected into Azure through the Connected Machine agent.
- **Azure Bastion**: A managed service that provides RDP and SSH to VMs over TLS without public IPs on the VMs.
- **Azure Disk Encryption (ADE)**: In-guest volume encryption with BitLocker or DM-Crypt, scheduled for retirement.
- **Azure DNS Private Resolver**: A managed resolver whose inbound endpoint lets on-premises DNS resolve Azure private zones.
- **Azure Firewall**: A managed, stateful firewall with Basic, Standard and Premium SKUs, configured through a firewall policy.
- **Azure Key Vault**: A managed service that stores secrets, keys and certificates and controls access to them.
- **Azure Machine Configuration**: The Azure Policy capability that audits and applies settings inside a machine's operating system.
- **Azure Monitor Agent (AMA)**: The agent that collects logs from Azure VMs and Arc-enabled servers under data collection rules.
- **Azure Policy**: The Azure service that evaluates resources against rules and can deny, modify, audit or deploy to enforce them.
- **Azure Policy for Kubernetes**: An admission controller add-on that audits or denies pod specifications.
- **Azure Private Link service**: A provider-side resource that publishes a service behind a Standard Load Balancer to consumers' private endpoints.
- **Azure Virtual Network Manager**: A service that applies central connectivity and security admin configurations across many virtual networks.
- **AzureBastionSubnet**: The dedicated subnet, /26 or larger, that hosts Azure Bastion.

## B

- **Baseline (vulnerability assessment)**: A recorded acceptance that a failing result is intended, so the rule passes afterwards.
- **Blast radius**: Everything an identity could reach if it were compromised.

## C

- **Certificate-based authentication (CBA)**: Entra sign-in with a user certificate, such as a smart card, validated against uploaded certificate authorities.
- **Cloud security explorer**: A query tool over the cloud security graph for finding risks you define.
- **Common Event Format (CEF)**: A Syslog-based log format with a CEF header, stored in CommonSecurityLog.
- **Conditional Access**: Microsoft Entra if-then policies that decide, after first-factor sign-in, whether to block access or which requirements to enforce.
- **Confidential VM**: A VM that protects data in use from the host and operator with hardware-based isolation.
- **Container soft delete**: A feature that keeps deleted containers recoverable for a retention period.
- **Content hub**: The Sentinel catalogue for installing solutions and standalone content.
- **Continuous access evaluation (CAE)**: A mechanism that lets supporting services revoke access in near real time after events such as account disablement.
- **Continuous export**: Streaming Defender for Cloud data to Log Analytics or Event Hubs.
- **Control plane**: Azure Resource Manager operations that manage a resource's configuration rather than its contents.
- **Copilot contributor**: The Security Copilot platform role that lets a user run sessions and promptbooks.
- **Copilot owner**: The Security Copilot platform role that administers a workspace's settings.
- **Custom IPsec/IKE policy**: Connection-level cryptographic settings for a site-to-site tunnel.
- **Custom log table**: A workspace table for data with no built-in table, named with the _CL suffix.
- **Custom security attribute**: An admin-defined attribute that Conditional Access can use to include or exclude objects such as agents.
- **Customer-managed key (CMK)**: An encryption key the customer controls in Key Vault or Managed HSM, used to wrap a service's data encryption key.

## D

- **Data access governance reports**: SharePoint Advanced Management reports that show broadly shared sites and recent sharing activity.
- **Data and AI security dashboard**: A Defender for Cloud view summarizing data and AI resources, their protection and top issues.
- **Data collection rule (DCR)**: An Azure Monitor rule that defines what an agent or API collects, how it is transformed and where it goes.
- **Data plane**: Operations on what a resource holds, such as reading a secret or a blob.
- **Data risk assessment**: A DSPM scan that finds SharePoint content Copilot and agents could overshare.
- **Database-level IP firewall rule**: An Azure SQL rule, created with T-SQL, that admits addresses to one database only.
- **Defender CSPM**: The paid posture plan that adds attack paths, cloud security explorer, governance rules, extra standards and agentless scanning.
- **Defender External Attack Surface Management (EASM)**: A service that discovers internet-facing assets from the outside in and flags exposures.
- **Defender for AI Services**: The Defender for Cloud plan that raises threat alerts for Foundry and Azure OpenAI workloads.
- **Defender for Containers**: The Defender for Cloud plan that protects container registries, clusters and running containers.
- **Defender for Key Vault**: The Defender for Cloud plan that alerts on unusual or harmful access to key vaults.
- **Defender for SQL**: The Defender for Cloud offering that raises threat alerts and runs vulnerability assessment for SQL databases.
- **Defender sensor**: The eBPF DaemonSet that gives Defender for Containers runtime detection and admission enforcement.
- **Delegated permission**: An API permission an app uses on behalf of a signed-in user.
- **Deployment stack**: A resource that manages resources from one template and can apply deny settings that even Owners cannot override.
- **Direct onboarding**: Adding servers that already run Defender for Endpoint to Defender for Cloud without Azure Arc.
- **Discovery group**: An EASM set of seeds with its own recurrence.
- **Disk encryption set (DES)**: The resource that links managed disks to a customer-managed key.
- **DNS proxy**: An Azure Firewall feature that forwards DNS queries so network rules can use FQDNs.

## E

- **Effective security rules**: The merged set of NSG and admin rules applied to a network interface.
- **Eligible assignment**: A PIM assignment that grants no access until the user activates the role.
- **Emergency access (break-glass) account**: A cloud-only, permanently active Global Administrator account kept for when normal sign-in controls fail.
- **Encryption at host**: Encryption performed on the VM host that also covers temp disks, caches and data in flight to storage.
- **Encryption scope**: A storage feature that encrypts specific containers or blobs with their own key.
- **Enterprise application**: The service principal that represents an app in each tenant that uses it, holding assignments and consented permissions.
- **Everyone except external users (EEEU)**: A built-in SharePoint group that includes every internal user in the tenant.
- **existenceCondition**: The part of an IfNotExists policy that defines which related resource makes the primary resource compliant.
- **External threat detection (Copilot Studio)**: A per-environment setting that sends agent tool invocations to a provider such as Microsoft Defender for runtime evaluation.

## F

- **Federated identity credential**: An app credential that trusts tokens from an external OIDC issuer for a specific subject, with no stored secret.
- **Foundational CSPM**: The free Defender for Cloud tier with MCSB recommendations, secure score, inventory and the compliance dashboard.
- **Foundry guardrail**: A set of risk controls applied at chosen intervention points for a model deployment or agent.

## G

- **Gated deployment**: Defender for Containers admission control that blocks images based on their vulnerability findings.
- **Generative orchestration**: The Copilot Studio mode in which the orchestrator plans tool calls, required for real-time protection.
- **Governance rule**: A Defender CSPM rule that assigns owners and due dates to recommendations and tracks them.

## I

- **Immutable storage**: A WORM state for blobs set by time-based retention or legal hold policies.
- **Immutable vault**: An Azure Backup setting that stops recovery points being deleted early; when locked it cannot be turned off.
- **Indirect attack**: A prompt injection hidden in data an agent reads, such as grounding results.
- **Infrastructure encryption**: A second layer of encryption at rest for a storage account, enabled only at creation.
- **Ingestion-time transformation**: A KQL transformation in a DCR that filters or reshapes data before it is stored.
- **IP flow verify**: A Network Watcher tool that reports whether one flow is allowed or denied and by which rule.

## J

- **Just-in-time (JIT) VM access**: A Defender for Servers Plan 2 feature that keeps management ports closed and opens them on approved request.

## K

- **Key rotation policy**: A Key Vault policy that creates new key versions on a schedule and can publish near-expiry events.
- **Key Vault Crypto Service Encryption User**: The least-privilege Key Vault role for a service identity that wraps and unwraps a customer-managed key.

## L

- **Legacy authentication**: Older protocols, such as Exchange ActiveSync and other basic-auth clients, that cannot perform MFA.
- **Legal hold**: An immutability policy with no fixed period that keeps blobs unchanged until it is cleared.
- **llm-content-safety**: The API Management policy that checks prompts or completions with Azure AI Content Safety.
- **llm-token-limit**: The API Management policy that enforces token rate limits and quotas for model traffic.
- **Log forwarder**: A Linux machine that receives Syslog or CEF from devices and passes it to AMA.
- **Logs ingestion API**: An API that applications use to send data to a workspace through a DCR.

## M

- **Malware scanning**: The Defender for Storage feature that scans blobs with Microsoft Defender Antivirus on upload or on demand.
- **Managed HSM**: A single-tenant, keys-only HSM service whose security domain the customer holds.
- **Managed identity**: An Entra identity that Azure creates and manages for a resource, so its code gets tokens without stored credentials.
- **Manual attestation**: Recording evidence in Defender for Cloud for a control that cannot be assessed automatically.
- **Microsoft cloud security benchmark (MCSB)**: The default Defender for Cloud standard whose recommendations drive the secure score.
- **Microsoft Defender for Cloud**: Microsoft's cloud security posture management and workload protection platform for Azure, AWS, GCP and on-premises.
- **Microsoft Defender for Storage**: The Defender for Cloud plan that detects threats, malware uploads and sensitive data exfiltration for storage accounts.
- **Microsoft Defender Vulnerability Management (MDVM)**: The built-in vulnerability scanner for machines in Defender for Cloud.
- **Microsoft Entra Agent ID**: The Entra capability that gives AI agents their own identities.
- **Microsoft Entra Private Access**: The Global Secure Access service that gives identity-checked access to private apps without a VPN.
- **Microsoft Entra Workload ID**: Federation that lets a Kubernetes pod get an Entra token for a managed identity without a secret.
- **Microsoft Entra-only authentication**: An Azure SQL setting that disables SQL authentication so only Entra identities can connect.
- **Microsoft Purview Audit**: The unified audit log of user and admin activity across Microsoft 365 services.
- **Microsoft Purview browser extension**: A Chrome extension that lets Purview detect visits to AI sites and enforce endpoint DLP.
- **Microsoft Purview Data Security Posture Management (DSPM)**: The Purview solution for finding and reducing data risk from Copilot, agents and other AI apps.
- **Microsoft Security Copilot**: Microsoft's generative AI security assistant with its own workspaces, roles, plugins and agents.
- **Microsoft Security DevOps**: A pipeline extension that runs security analyzers, including IaC scanners, and reports to Defender for Cloud.
- **Microsoft Security Store**: The marketplace where partner Security Copilot agents are bought and cancelled.
- **Microsoft Sentinel**: Microsoft's cloud SIEM, running on a Log Analytics workspace.
- **Monitor mode (Arc)**: A local agent setting that allows only monitoring and security extensions and disables machine configuration.
- **Multi-user authorization (MUA)**: An Azure Backup protection that requires permission on a separately owned Resource Guard for critical operations.
- **Multicloud connector**: A Defender for Cloud resource that connects an AWS account or organization or a GCP project or organization.

## N

- **Named location**: A reusable list of IP ranges or countries used in Conditional Access conditions; IP ranges can be marked trusted.
- **Network group**: A static or policy-based dynamic set of virtual networks that a Virtual Network Manager configuration targets.
- **Network security group (NSG)**: A stateful, priority-ordered list of allow and deny rules applied to a subnet or network interface.
- **NotActions**: The part of a custom role that subtracts permissions from that role's Actions, without denying them elsewhere.

## O

- **On-behalf-of authentication**: Copilot's model of calling each service with the signed-in user's own permissions.
- **Overage units**: SCUs billed only when used after the provisioned units for the hour run out.

## P

- **Passkey (FIDO2)**: A phishing-resistant credential stored on a security key or in Microsoft Authenticator.
- **Permission classification**: Marking specific delegated permissions as low impact so the user consent setting can allow them.
- **Permissions management (CIEM)**: The Defender CSPM capability that analyses identities' actual permission use to flag overprivileged access.
- **PIM for Groups**: A PIM feature that makes membership or ownership of a group eligible, so activating it grants everything the group holds.
- **Playbook**: A Logic App that Sentinel runs to automate response.
- **Plugin**: A source of data or skills that Security Copilot can use, either preinstalled or custom.
- **Point-in-time restore**: Rolling block blobs back to an earlier moment, which requires soft delete, versioning and change feed.
- **Point-to-site VPN**: A VPN connection from an individual client device to an Azure VPN gateway.
- **Policy alias**: A name that exposes a resource property so a policy rule can evaluate it.
- **Policy exemption**: A record that keeps a resource evaluated but marks it Exempt, as a Waiver or Mitigated, optionally with an expiry.
- **Prevention mode**: The WAF mode in which matching rules take their action, such as blocking.
- **Primary workspace**: The Sentinel workspace in the Defender portal that Defender XDR data is correlated with.
- **Private DNS zone**: An Azure DNS zone, such as privatelink.blob.core.windows.net, that resolves names to private endpoint IPs when linked to a VNet.
- **Private endpoint**: A network interface with a private IP in your VNet that connects to one specific Private Link resource.
- **Private endpoint network policies**: A subnet setting that makes NSGs and route tables apply to private endpoints, off by default.
- **Private network connector**: A lightweight agent on Windows Server that carries Private Access traffic to private apps over outbound connections.
- **Privileged Identity Management (PIM)**: The Microsoft Entra feature that makes privileged role assignments just-in-time, time-limited, approved and audited.
- **Purge protection**: An irreversible Key Vault setting that blocks permanent deletion until the retention period ends.

## Q

- **Quick Access**: A single Private Access app that publishes broad network segments under one set of Conditional Access policies.

## R

- **Regulatory compliance dashboard**: The Defender for Cloud view that maps assessment results to the controls of assigned standards.
- **Remediation task**: An Azure Policy task that applies modify or deployIfNotExists to resources that existed before the assignment.
- **Report-only mode**: A Conditional Access policy state that evaluates and logs real sign-ins without enforcing the policy.
- **Resource instance rule**: A storage firewall rule that admits one specific Azure resource instance.
- **Resource lock**: A CanNotDelete or ReadOnly setting that blocks control-plane deletes or changes for everyone until it is removed.
- **Restore**: Bringing a time period of long-term data back into a temporary _RST table for full queries.
- **Restricted access control**: A SharePoint setting that limits a site to members of chosen groups, whatever other permissions exist.
- **Restricted Content Discovery**: A SharePoint site setting that hides the site from Copilot and organization-wide search without changing permissions.
- **Role Based Access Control Administrator**: A built-in role that can assign Azure roles, usually narrowed with a condition.
- **Routing intent**: A Virtual WAN hub setting that sends internet and/or private traffic through a security solution in the hub.

## S

- **SAS expiration policy**: An account setting that logs or blocks SAS tokens valid for longer than a set interval.
- **Scope map**: An Azure Container Registry object that limits a token to specific repositories and actions.
- **Search job**: An asynchronous query over long-term data that writes matching rows to a _SRCH table.
- **Secure score**: A measure of how many built-in, generally available MCSB recommendations have been resolved, scored per security control.
- **Secure transfer required**: A storage account setting that refuses plain HTTP and unencrypted SMB requests.
- **Security admin rule**: A Virtual Network Manager rule (Deny, Allow or Always Allow) evaluated before NSGs.
- **Security Compute Unit (SCU)**: The unit of compute capacity that Security Copilot consumes and bills.
- **Security control**: A group of related recommendations whose points are earned only when all are resolved for a resource.
- **Security Copilot workspace**: A self-contained Copilot environment with its own storage location, capacity, roles and plugin settings.
- **Seed (EASM)**: A known asset, such as a domain or IP block, from which EASM discovery starts.
- **Server audit (Managed Instance)**: The T-SQL object that defines where SQL Managed Instance audit records go.
- **Server-level IP firewall rule**: An Azure SQL rule, stored in master, that admits addresses to every database on the logical server.
- **Server-side encryption (SSE)**: Default at-rest encryption of managed disks, snapshots and images in the storage service.
- **Service endpoint**: A subnet setting that extends the subnet's identity to an Azure service's public endpoint.
- **Service SAS**: A SAS signed with an account key that grants access to one storage service and can reference a stored access policy.
- **Service tag**: A Microsoft-managed name for a group of IP prefixes, such as VirtualNetwork or AzureLoadBalancer.
- **Shared Key authorization**: Storage authorization with an account key, which also signs service and account SAS tokens.
- **Sign-in frequency**: A Conditional Access session control that sets how often users must reauthenticate.
- **Site access review**: A request that asks a site owner to review and fix the site's permissions.
- **Skill group**: The part of a custom plugin manifest that defines skills of one format: GPT, KQL or API.
- **Soft delete (Key Vault)**: Recoverable deletion of a vault or object for a retention period of 7 to 90 days fixed at vault creation.
- **Solution (Sentinel)**: A package of connectors, parsers, rule templates, hunting queries and workbooks for one product or scenario.
- **Sponsor (Agent ID)**: The person or group accountable for an agent identity, able to disable it but not re-enable it.
- **SQL auditing**: Recording Azure SQL database events to storage, Log Analytics or Event Hubs.
- **SQL vulnerability assessment**: A scan that reports database misconfigurations, excessive permissions and unprotected sensitive data.
- **StackSet**: An AWS CloudFormation feature used to deploy the Defender for Cloud connector across an AWS Organization.
- **Storage Blob Data Reader**: A data-plane role that allows reading blob data.
- **Stored access policy**: A policy on a container, queue, table or share that defines the start, expiry and permissions of linked service SAS tokens.

## T

- **TDE protector**: The key that encrypts the database encryption key, either service-managed or customer-managed.
- **Temporary Access Pass (TAP)**: A time-limited, admin-issued passcode used to onboard or recover users so they can register a strong method.
- **Time-bound assignment**: A PIM assignment with a start and end date, after which it stops working without manual removal.
- **TLS inspection**: An Azure Firewall Premium feature that decrypts, inspects and re-encrypts traffic using an intermediate CA certificate.
- **Total retention**: The full period data is kept before deletion, including long-term retention.
- **Transparent data encryption (TDE)**: Azure SQL encryption of data files, logs and backups at rest with a database encryption key.
- **Trusted launch**: A VM security type that adds Secure Boot, vTPM and boot integrity monitoring.
- **Trusted Microsoft services bypass**: A firewall exception that lets listed Azure services reach a network-restricted vault or storage account.

## U

- **User delegation SAS**: A SAS signed with a key obtained through Microsoft Entra ID rather than an account key.
- **User prompt evidence**: A Defender for AI Services setting that includes suspicious prompt and response segments in alerts.
- **UserSecurityContext**: Request fields an app sends so AI alerts can name the end user and source IP.

## V

- **validate-jwt**: The API Management policy that validates JWTs from any OpenID Connect provider.
- **Vault access policy**: The legacy Key Vault permission model that stores grants as a property of the vault.
- **Versionless key URI**: A key reference without a version, so the consuming service moves to the newest key version automatically.
- **vTPM**: A virtual Trusted Platform Module that stores keys and boot measurements for a VM.

## W

- **Web Application Firewall (WAF)**: Inspection of HTTP requests against managed and custom rules on Application Gateway or Front Door.
- **What If tool**: A Conditional Access simulator that shows which policies would apply to one described sign-in.
- **Windows Event Forwarding (WEF)**: A Windows feature that forwards events from source machines to a collector.
- **Workflow automation**: A Defender for Cloud feature that runs a Logic App when an alert, recommendation or compliance change occurs.
- **Workload protection plan**: A Defender for Cloud plan, such as Defender for Servers or Storage, that adds threat protection for one resource type.

## X

- **X-Azure-FDID**: The header carrying a Front Door profile's ID, used to accept traffic only from your own profile.

[← Back to the study guide](README.md)
