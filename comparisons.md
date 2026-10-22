# SC-500 Commonly Confused Services and Concepts

Side-by-side comparisons of the SC-500 services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Manage identity, access, and governance](#domain-1-manage-identity-access-and-governance)
- [Domain 2: Secure storage, databases, and networking](#domain-2-secure-storage-databases-and-networking)
- [Domain 3: Secure compute](#domain-3-secure-compute)
- [Domain 4: Manage and monitor security posture](#domain-4-manage-and-monitor-security-posture)

## Domain 1: Manage identity, access, and governance

### PIM eligible vs active vs time-bound

|                 | Eligible                                | Active                          | Time-bound (either kind)                   |
| --------------- | --------------------------------------- | ------------------------------- | ------------------------------------------ |
| Access now      | None until the user activates           | Immediately                     | Depends on eligible or active              |
| Standing access | No                                      | Yes, until removed or expired   | Ends on a set date                         |
| Typical use     | Day-to-day administrators               | Break-glass accounts            | Contractors with a known end date          |
| Exam cue        | "no standing privilege", "just in time" | "must work even if MFA is down" | "end automatically without manual cleanup" |

**Remember:** eligible vs active is about access right now; permanent vs time-bound is about when the assignment itself ends.

### Report-only mode vs What If tool

|            | Report-only mode                                 | What If tool                                        |
| ---------- | ------------------------------------------------ | --------------------------------------------------- |
| What it is | A policy state                                   | A simulator in the Conditional Access blade         |
| Input      | Real sign-ins as they happen                     | One hypothetical sign-in you describe               |
| Output     | Sign-in logs and the insights workbook over time | Which policies would apply and what they require    |
| Exam cue   | "measure impact over the next weeks"             | "what would happen to this user from this location" |

**Remember:** both are safe; report-only measures many real sign-ins, What If predicts one.

### App registration vs enterprise application

|          | App registration (application object)                            | Enterprise application (service principal)                          |
| -------- | ---------------------------------------------------------------- | ------------------------------------------------------------------- |
| How many | One, in the home tenant                                          | One in every tenant that uses the app                               |
| Holds    | Redirect URIs, credentials, account types, requested permissions | Assignments, consented permissions, sign-in and visibility settings |
| Exam cue | "rotate the app's secret", "change redirect URI"                 | "restrict who can sign in", "stop the app in our tenant"            |

**Remember:** the registration is what the app is; the enterprise application is who may use it here.

### System-assigned vs user-assigned managed identity

|           | System-assigned                       | User-assigned                                                          |
| --------- | ------------------------------------- | ---------------------------------------------------------------------- |
| Lifecycle | Deleted with its resource             | Independent resource                                                   |
| Sharing   | One resource                          | Many resources                                                         |
| Exam cue  | "access should disappear with the VM" | "grant access before the resource exists", "resources recreated often" |

**Remember:** a token from either is authentication only; a role assignment still authorizes it.

### Key Vault Secrets User vs Reader vs Contributor

|                        | Key Vault Secrets User          | Key Vault Reader         | Key Vault Contributor                        |
| ---------------------- | ------------------------------- | ------------------------ | -------------------------------------------- |
| Plane                  | Data                            | Data (metadata)          | Control                                      |
| Can read secret values | Yes                             | No                       | No (on an RBAC vault)                        |
| Exam cue               | "app reads a connection string" | "list secret names only" | "manage tags and network rules of the vault" |

**Remember:** Contributor manages the vault resource; only a data role reads what is inside it.

### Soft delete vs purge protection (Key Vault)

|            | Soft delete                            | Purge protection                             |
| ---------- | -------------------------------------- | -------------------------------------------- |
| Protects   | Accidental deletion                    | Permanent deletion during retention          |
| Changeable | Always on; retention fixed at creation | Can be enabled later; never disabled         |
| Exam cue   | "recover a deleted secret"             | "nobody, not even an Owner, can purge early" |

**Remember:** CMK scenarios such as Azure Storage and Azure SQL TDE require both.

### Azure Policy deny vs modify vs denyAction

|          | deny                          | modify                                 | denyAction                  |
| -------- | ----------------------------- | -------------------------------------- | --------------------------- |
| Acts on  | Create and update             | Create and update (and remediation)    | Delete                      |
| Outcome  | Request fails                 | Request is corrected and succeeds      | Delete is blocked           |
| Exam cue | "engineers must see an error" | "existing templates must keep working" | "prevent deletion at scale" |

**Remember:** only modify and deployIfNotExists can remediate existing resources, through a remediation task.

### Policy exemption vs exclusion

|             | Exclusion (notScopes)       | Exemption                                                            |
| ----------- | --------------------------- | -------------------------------------------------------------------- |
| Evaluation  | None                        | Still evaluated, shown as Exempt                                     |
| Granularity | Whole assignment            | Whole assignment or named definitions                                |
| Expiry      | No                          | Optional                                                             |
| Exam cue    | "never evaluate this scope" | "temporary, accepted risk" (Waiver) or "met another way" (Mitigated) |

**Remember:** an exemption keeps the record and can expire; an exclusion just removes the scope.

### Resource lock vs deployment stack deny settings

|                | Resource lock                           | Deployment stack deny settings               |
| -------------- | --------------------------------------- | -------------------------------------------- |
| Who it stops   | Everyone until someone removes the lock | Everyone except excluded principals          |
| Owner override | An Owner can remove it                  | Owners cannot override                       |
| Exam cue       | "prevent accidental deletion"           | "the pipeline may change it, admins may not" |

**Remember:** CanNotDelete still allows changes; ReadOnly also blocks POST calls such as listing storage keys.

### User Access Administrator vs Role Based Access Control Administrator

|                             | User Access Administrator                 | Role Based Access Control Administrator                       |
| --------------------------- | ----------------------------------------- | ------------------------------------------------------------- |
| Assigns roles               | Yes, every Microsoft.Authorization action | Yes, with the fewest permissions                              |
| Create custom roles / locks | Yes                                       | No                                                            |
| Exam cue                    | "full access management"                  | "may only assign Storage Blob Data Reader" (plus a condition) |

**Remember:** to delegate one role, use RBAC Administrator with a condition.

## Domain 2: Secure storage, databases, and networking

### Secure transfer required vs minimum TLS version

|                   | Secure transfer required       | Minimum TLS version                        |
| ----------------- | ------------------------------ | ------------------------------------------ |
| Blocks            | Plain HTTP and unencrypted SMB | TLS connections older than the set version |
| Alone stops HTTP? | Yes                            | No                                         |
| Exam cue          | "reject HTTP requests"         | "reject TLS 1.0 and 1.1 clients"           |

**Remember:** neither is encryption at rest.

### User delegation SAS vs service SAS vs account SAS

|                              | User delegation SAS           | Service SAS                          | Account SAS    |
| ---------------------------- | ----------------------------- | ------------------------------------ | -------------- |
| Signed with                  | Key obtained through Entra ID | Account key                          | Account key    |
| Stored access policy         | No                            | Yes                                  | No             |
| Revoke                       | Revoke user delegation keys   | Delete/edit the policy or rotate key | Rotate the key |
| Survives Shared Key disabled | Yes                           | No                                   | No             |

**Remember:** rotating account keys does nothing to a user delegation SAS.

### Customer-managed keys vs infrastructure encryption vs encryption scopes

|              | Customer-managed key        | Infrastructure encryption | Encryption scope                                 |
| ------------ | --------------------------- | ------------------------- | ------------------------------------------------ |
| What it adds | You own the key             | A second encryption layer | Different keys inside one account                |
| When set     | Any time                    | Account creation only     | Per container default at creation, or per upload |
| Exam cue     | "revoke access to the data" | "double encryption"       | "each customer's container needs its own key"    |

**Remember:** disabling a CMK cuts off every caller; disabling a scope affects only data written with it.

### Locked retention vs unlocked retention vs legal hold

|                  | Unlocked time-based | Locked time-based                  | Legal hold                     |
| ---------------- | ------------------- | ---------------------------------- | ------------------------------ |
| Period           | Fixed, editable     | Can only be extended               | None, until cleared            |
| Deletable policy | Yes                 | No, even by an Owner               | Cleared explicitly             |
| Exam cue         | "testing"           | "SEC 17a-4(f)", "regulated period" | "litigation, unknown duration" |

**Remember:** container soft delete is the only feature that brings back a deleted container.

### Storage virtual network rule vs IP rule vs resource instance rule

|                           | Virtual network rule               | IP rule                    | Resource instance rule             |
| ------------------------- | ---------------------------------- | -------------------------- | ---------------------------------- |
| Matches                   | A subnet with the service endpoint | Public IPv4 addresses      | One Azure resource instance        |
| Same-region Azure traffic | Yes                                | No effect                  | Yes, for that instance             |
| Exam cue                  | "VMs in our VNet"                  | "branch office behind NAT" | "one PaaS instance with no subnet" |

**Remember:** passing the firewall is not authorization; a data role or SAS is still needed.

### Azure SQL server-level vs database-level firewall rule

|         | Server-level IP rule           | Database-level IP rule              |
| ------- | ------------------------------ | ----------------------------------- |
| Opens   | Every database on the server   | One database                        |
| Stored  | master                         | The database (follows geo-replicas) |
| Managed | Portal, CLI, PowerShell, T-SQL | T-SQL only                          |

**Remember:** any server-level rule opens all databases, however it was created.

### Public network access Disable vs Selected networks (Azure SQL)

|                   | Selected networks     | Disable                          |
| ----------------- | --------------------- | -------------------------------- |
| Public endpoint   | Open to matched rules | Refuses everything (error 47073) |
| Rule changes      | Allowed               | Blocked (error 42101)            |
| Private endpoints | Work                  | Work, the only path              |

**Remember:** Disable has no exception for Azure services, including AllowAllWindowsAzureIps.

### SQL Security Manager vs SQL Server Contributor

|                                | SQL Security Manager | SQL Server Contributor |
| ------------------------------ | -------------------- | ---------------------- |
| Toggle Entra-only auth         | Yes                  | No                     |
| Set the Entra admin            | No                   | Yes                    |
| Auditing, Defender for SQL, VA | Yes                  | No                     |

**Remember:** the two roles exist to split duties around Entra-only authentication.

### Vulnerability assessment express vs classic

|               | Express               | Classic                   |
| ------------- | --------------------- | ------------------------- |
| Storage       | None needed           | Your storage account      |
| Baselines     | Apply immediately     | Apply after rescan        |
| Email reports | Build with Logic Apps | Built-in recurring emails |

**Remember:** express is the default and recommended configuration.

### NSG vs Virtual Network Manager admin rule

|              | NSG rule          | AVNM security admin rule                             |
| ------------ | ----------------- | ---------------------------------------------------- |
| Owner        | Application team  | Central network team                                 |
| Order        | After admin rules | Before NSGs                                          |
| Override     | —                 | Deny and Always Allow can't be changed by NSGs       |
| Takes effect | When saved        | Only after deploying the configuration to the region |

**Remember:** Allow defers to NSGs; Always Allow skips them.

### Private endpoint vs service endpoint

|                  | Private endpoint                                | Service endpoint                     |
| ---------------- | ----------------------------------------------- | ------------------------------------ |
| Address          | Private IP in your VNet                         | Service's public IP                  |
| Scope            | One resource                                    | The whole service type               |
| From on-premises | Yes                                             | No                                   |
| Exam cue         | "disable public access", "prevent exfiltration" | "simple subnet allow, no private IP" |

**Remember:** private endpoints only work when DNS resolves the privatelink name to the private IP.

### Azure Firewall Standard vs Premium vs WAF

|          | Azure Firewall Standard          | Azure Firewall Premium              | WAF (App Gateway / Front Door)      |
| -------- | -------------------------------- | ----------------------------------- | ----------------------------------- |
| Focus    | Outbound and east-west L3–L7     | Adds TLS inspection, IDPS, URL path | Inbound HTTP attacks                |
| Exam cue | "threat intel deny", "DNS proxy" | "decrypt and inspect"               | "SQL injection against our web app" |

**Remember:** a matching network rule ends processing, so application rules never see that traffic.

### IP flow verify vs NSG diagnostics vs effective security rules

|        | IP flow verify    | NSG diagnostics                     | Effective security rules |
| ------ | ----------------- | ----------------------------------- | ------------------------ |
| Tests  | One TCP/UDP flow  | One flow, incl. ICMP and scale sets | Nothing: lists all rules |
| Output | Allow/deny + rule | Verdict + every NSG on the path     | Merged rule set on a NIC |

**Remember:** next hop answers routing questions, not filtering ones.

## Domain 3: Secure compute

### Restricted Content Discovery vs restricted access control vs site access review

|                   | Restricted Content Discovery    | Restricted access control      | Site access review               |
| ----------------- | ------------------------------- | ------------------------------ | -------------------------------- |
| Changes access?   | No                              | Yes, only chosen groups get in | Only when the owner acts         |
| Effect on Copilot | Site content stops appearing    | Denied users get nothing       | None until permissions change    |
| Exam cue          | "quick, no disruption to users" | "block the files themselves"   | "site owners know what to share" |

**Remember:** Copilot honours access, so hiding content and denying access are different controls.

### Snapshot report vs activity reports (data access governance)

|                  | Site permissions report (snapshot) | EEEU / sharing links reports (activity) |
| ---------------- | ---------------------------------- | --------------------------------------- |
| Window           | Current state                      | Last 28 days                            |
| Finds old grants | Yes                                | No                                      |
| Exam cue         | "baseline before Copilot rollout"  | "recent oversharing"                    |

**Remember:** a grant made years ago never appears in an activity report.

### Agent identity vs user as the Conditional Access target

|               | App-only agent              | On-behalf-of agent                  |
| ------------- | --------------------------- | ----------------------------------- |
| Token subject | The agent identity          | The signed-in user                  |
| Target        | Agent identity or blueprint | The users or groups                 |
| Exam cue      | "scheduled agent, no user"  | "agent acts for the signed-in user" |

**Remember:** a policy on the agent identity does not cover on-behalf-of requests.

### Agent ID owner vs sponsor

|                     | Owner                    | Sponsor                                 |
| ------------------- | ------------------------ | --------------------------------------- |
| Role                | Technical administration | Business accountability                 |
| Hard-delete         | Yes                      | No (soft-delete only)                   |
| Re-enable / restore | Yes                      | No                                      |
| Can be a group      | No                       | Yes (dynamic or assigned Microsoft 365) |

**Remember:** a sponsor can take an agent out of service; bringing it back is an owner's decision.

### AI Gateway 429 vs 403

|        | 429 Too Many Requests               | 403 Forbidden                             |
| ------ | ----------------------------------- | ----------------------------------------- |
| Cause  | Per-project tokens-per-minute limit | Per-project token quota used up           |
| Clears | Within the minute                   | When the quota period resets or is raised |

**Remember:** a deployment's own TPM quota is one pool; AI Gateway meters per project in front of it.

### Agent guardrail vs model deployment guardrail (Foundry)

|              | Agent guardrail assigned      | No agent guardrail         |
| ------------ | ----------------------------- | -------------------------- |
| What applies | Only the agent's guardrail    | The deployment's guardrail |
| Merge        | No merge, no "strictest wins" | —                          |

**Remember:** catch indirect prompt injection at tool response, not output.

### Block vs stop vs delete (Microsoft 365 admin center agents)

|            | Block                                                            | Stop (Foundry only)                    | Delete             |
| ---------- | ---------------------------------------------------------------- | -------------------------------------- | ------------------ |
| Reach      | Tenant availability (Copilot Chat for Foundry/SharePoint agents) | Deallocates Azure compute, all callers | Removes the agent  |
| Reversible | Yes                                                              | Yes (start)                            | 30-day soft delete |

**Remember:** only stop reaches apps that call a Foundry agent directly.

### SSE vs encryption at host vs Azure Disk Encryption

|                   | Server-side encryption | Encryption at host      | Azure Disk Encryption           |
| ----------------- | ---------------------- | ----------------------- | ------------------------------- |
| Temp disk, caches | No                     | Yes                     | In-guest volumes                |
| Runs              | Storage service        | VM host, no guest CPU   | Guest OS (BitLocker / DM-Crypt) |
| Status            | Always on              | Recommended for new VMs | Retires 15 September 2028       |

**Remember:** protecting data in use from the host needs a confidential VM.

### Bastion Basic vs Standard vs Premium

|          | Basic                    | Standard                                               | Premium                           |
| -------- | ------------------------ | ------------------------------------------------------ | --------------------------------- |
| Adds     | Browser RDP/SSH, peering | Native client, file transfer, scaling, shareable links | Session recording, private-only   |
| Exam cue | "lowest cost dedicated"  | "connect with az network bastion ssh"                  | "record sessions", "no public IP" |

**Remember:** SKUs upgrade but never downgrade.

### Defender for Servers Plan 1 vs Plan 2

|                                           | Plan 1 | Plan 2                                       |
| ----------------------------------------- | ------ | -------------------------------------------- |
| EDR, agent-based MDVM                     | Yes    | Yes                                          |
| JIT, FIM, OS baselines, agentless malware | No     | Yes                                          |
| Enable per resource                       | Yes    | No: subscription on, then disable per server |

**Remember:** agentless vulnerability scanning without malware also comes with Defender CSPM.

### ApplyAndMonitor vs ApplyAndAutoCorrect

|                     | Audit         | ApplyAndMonitor | ApplyAndAutoCorrect            |
| ------------------- | ------------- | --------------- | ------------------------------ |
| Changes the machine | No            | Once            | Every time it drifts           |
| Exam cue            | "report only" | "set it once"   | "keep it compliant if changed" |

**Remember:** apply modes are DeployIfNotExists, so existing machines need a remediation task.

### Azure Policy for Kubernetes vs gated deployment

|            | Azure Policy for Kubernetes   | Gated deployment                    |
| ---------- | ----------------------------- | ----------------------------------- |
| Decides on | The pod specification         | The image's vulnerability findings  |
| Needs      | The add-on (Gatekeeper)       | Registry findings + Defender sensor |
| Exam cue   | "block privileged containers" | "block images with critical CVEs"   |

**Remember:** runtime process alerts also need the Defender sensor.

### AKS private cluster vs authorized IP ranges

|                  | Private cluster          | Authorized IP ranges           |
| ---------------- | ------------------------ | ------------------------------ |
| Public endpoint  | None                     | Kept, filtered to listed CIDRs |
| Existing cluster | Normally set at creation | Settable with `az aks update`  |

**Remember:** disabling local accounts is an identity control, not a network one.

### validate-jwt vs validate-azure-ad-token

|          | validate-jwt                | validate-azure-ad-token         |
| -------- | --------------------------- | ------------------------------- |
| Issuers  | Any OpenID Connect provider | Microsoft Entra ID only         |
| Exam cue | "tokens from Okta"          | "Entra tokens, simplest config" |

**Remember:** authentication-managed-identity is for APIM calling the back end, not for checking callers.

### WAF Detection vs Prevention

|         | Detection               | Prevention                     |
| ------- | ----------------------- | ------------------------------ |
| Matches | Logged, request allowed | Rule action taken (e.g. block) |
| Use     | Tuning false positives  | Enforcement                    |

**Remember:** logs full of matches while attacks reach the app means Detection mode.

## Domain 4: Manage and monitor security posture

### Foundational CSPM vs Defender CSPM

|                                                       | Foundational CSPM (free) | Defender CSPM (paid) |
| ----------------------------------------------------- | ------------------------ | -------------------- |
| Secure score, MCSB, export, workflow automation       | Yes                      | Yes                  |
| Other compliance standards, custom recommendations    | No                       | Yes                  |
| Attack paths, explorer, governance rules              | No                       | Yes                  |
| Agentless scanning, data/AI posture, EASM integration | No                       | Yes                  |

**Remember:** workload protection plans do not add posture features such as attack paths.

### Attack path analysis vs cloud security explorer

|          | Attack path analysis                   | Cloud security explorer               |
| -------- | -------------------------------------- | ------------------------------------- |
| Source   | Precomputed by Defender for Cloud      | Your own graph queries                |
| Prereqs  | Defender CSPM + agentless scanning     | Defender CSPM for full queries        |
| Exam cue | "how an attacker reaches the database" | "find all exposed VMs with high CVEs" |

**Remember:** no attack paths usually means agentless scanning is off.

### Governance rules vs workflow automation vs email notifications

|      | Governance rules            | Workflow automation          | Email notifications             |
| ---- | --------------------------- | ---------------------------- | ------------------------------- |
| Does | Owner + due date + tracking | Runs a Logic App on an event | Sends alerts to roles/addresses |

**Remember:** only governance rules track remediation against a deadline, and they need Defender CSPM; workflow automation is part of free Foundational CSPM.

### Download report vs Audit reports

|          | Download report                      | Audit reports                            |
| -------- | ------------------------------------ | ---------------------------------------- |
| Shows    | Your subscription vs a standard      | Microsoft's own certifications for Azure |
| Exam cue | "our current status for the auditor" | "prove Azure is ISO 27001 certified"     |

**Remember:** process controls are evidenced by manual attestation.

### Continuous export streaming vs snapshots

|       | Streaming                | Snapshots                            |
| ----- | ------------------------ | ------------------------------------ |
| Sends | Each health-state change | Full current state, weekly           |
| Use   | Near real time           | Trend reports (filter on IsSnapshot) |

**Remember:** Event Hubs feeds third-party SIEMs; Log Analytics feeds Sentinel and workbooks.

### Defender EASM in CSPM vs standalone EASM

|                          | CSPM integration                  | Standalone EASM resource                                     |
| ------------------------ | --------------------------------- | ------------------------------------------------------------ |
| Cost                     | Included                          | Billed separately                                            |
| Gives                    | Exposed cloud IPs in attack paths | Discovery groups, asset states, dashboards, data connections |
| Third-party-hosted sites | No                                | Yes                                                          |

**Remember:** data connections export Approved Inventory only.

### Sentinel Reader vs Responder vs Contributor

|                                   | Reader | Responder | Contributor |
| --------------------------------- | ------ | --------- | ----------- |
| View                              | Yes    | Yes       | Yes         |
| Manage incidents                  | No     | Yes       | Yes         |
| Create content, install solutions | No     | No        | Yes         |

**Remember:** saving workbooks is Workbook Contributor; running playbooks is Playbook Operator.

### Syslog via AMA vs CEF via AMA

|         | Syslog via AMA | CEF via AMA              |
| ------- | -------------- | ------------------------ |
| Table   | Syslog         | CommonSecurityLog        |
| Message | Plain Syslog   | Syslog with a CEF header |

**Remember:** both collecting the same facility duplicates CEF events.

### SecurityEvent vs WindowsEvent

|                | SecurityEvent                   | WindowsEvent                             |
| -------------- | ------------------------------- | ---------------------------------------- |
| Connector      | Windows Security Events via AMA | Windows Forwarded Events (WEF collector) |
| Built-in rules | Match                           | Rules querying SecurityEvent don't       |

**Remember:** the connector, not WEF configuration, decides the table.

### Analytics vs Basic vs Auxiliary table plans

|          | Analytics                           | Basic                       | Auxiliary                                |
| -------- | ----------------------------------- | --------------------------- | ---------------------------------------- |
| Use      | Data detections rely on             | High-volume troubleshooting | High-volume, rarely queried, lowest cost |
| Querying | Full KQL during analytics retention | 30 days interactive         | Whole retention, some limits             |

**Remember:** if an analytics rule uses the data, it belongs in Analytics.

### Search job vs restore

|          | Search job                       | Restore                                |
| -------- | -------------------------------- | -------------------------------------- |
| Returns  | Matching rows in a _SRCH table   | Whole period in a temporary _RST table |
| Exam cue | "find every record with this IP" | "run many queries across last March"   |

**Remember:** hunting, workbooks and Livestream can't reach long-term retention.

### Data storage location vs prompt evaluation location (Security Copilot)

|          | Data storage location     | Prompt evaluation location  |
| -------- | ------------------------- | --------------------------- |
| Controls | Where data rests          | Where prompts are processed |
| Change   | Never (fixed at creation) | Set with capacity           |

**Remember:** "evaluate anywhere" can process outside the storage geography.

### Provisioned vs overage SCUs

|         | Provisioned             | Overage            |
| ------- | ----------------------- | ------------------ |
| Billing | Every hour, used or not | Only when consumed |
| Use     | Steady baseline         | Spikes             |

**Remember:** disassociating a capacity stops billing and keeps data; deleting it loses session history.

### Copilot roles vs service roles

|          | Copilot owner / contributor   | Service roles (Sentinel Reader, Intune, Defender XDR) |
| -------- | ----------------------------- | ----------------------------------------------------- |
| Grants   | Platform use and settings     | The data Copilot can return                           |
| Exam cue | "can't open Security Copilot" | "prompts return nothing from Sentinel"                |

**Remember:** Copilot uses on-behalf-of authentication and never exceeds the user's own access.

[← Back to the study guide](README.md)
