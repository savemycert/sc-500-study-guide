# SC-500 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Cloud and AI Security Engineer Associate (SC-500)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [SC-500 practice questions](https://www.savemycert.com/practice/cloud-ai-security-engineer-associate/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide) on SaveMyCert.

## Question 1

*Manage identity, access, and governance*

**Contoso has five administrators who hold the User Administrator role permanently. The security team wants them to have no standing privilege: each administrator should obtain the role when a task needs it, for a limited time, and each elevation should be recorded for audit. What should you configure?** Choose one.

- **a.** Active time-bound assignments for the role in Microsoft Entra ID
- **b.** Eligible assignments for the role in Privileged Identity Management
- **c.** A Conditional Access policy that requires MFA for the role holders
- **d.** An access review of the role that recurs each quarter

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ An active assignment with an end date still gives the role continuously until it expires. The administrators would hold it whether or not a task needs it.
- **b** ✅ An eligible assignment grants nothing until the user activates it. Activation is time-limited and logged in the PIM audit history, which removes standing privilege.
- **c** ❌ MFA strengthens sign-in, but the administrators would still hold the role permanently. It does nothing about standing privilege.
- **d** ❌ An access review checks periodically whether people still need the role. Between reviews the assignment remains permanent and active.

**The concept.** Privileged Identity Management turns permanent role assignments into eligible ones that users activate just in time.

**Why this is correct.** The requirement is no standing privilege plus a time-limited, recorded elevation. That is exactly what an eligible PIM assignment provides: the user holds nothing until they activate, activation expires, and each activation is audited. A time-bound active assignment is the tempting near-twin, but it is still active for its whole lifetime. MFA and access reviews are useful controls that leave the permanent assignment in place.

**How to reason it out**

1. Spot the deciding words: no standing privilege, on demand, time-limited, audited.
2. Recall that only an eligible assignment grants nothing until it is activated.
3. Rule out controls that leave an active assignment in place, however well protected or reviewed.

> **Exam tip:** No standing privilege means eligible assignments in PIM, activated just in time.

</details>

📖 Learn this topic: [SC-500 Microsoft Entra ID Access: PIM, Conditional Access, MFA, App Identity and Managed Identities](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-entra-id-pim-conditional-access-mfa/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 2

*Manage identity, access, and governance*

**Members of the Fabrikam help desk are eligible for the Helpdesk Administrator role in Privileged Identity Management. Auditors report that some members activate the role for a full working day when they need it for a few minutes. You must cap how long an activated role stays active without removing anyone's eligibility. What should you change?** Choose one.

- **a.** The activation maximum duration in the role's PIM settings
- **b.** The access review recurrence for the role's assignments
- **c.** The eligible assignment expiration in the role settings
- **d.** The sign-in frequency session control in Conditional Access

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Activation maximum duration sets how long an activation lasts before it expires, from 1 to 24 hours. Lowering it caps every activation of this role.
- **b** ❌ Access reviews decide whether people keep the eligible assignment. They do not limit how long a single activation lasts.
- **c** ❌ This controls when the eligibility itself ends. Shortening it would eventually remove members' eligibility and does not limit each activation.
- **d** ❌ Sign-in frequency forces reauthentication. The activated role stays active until the PIM activation expires, whatever the session lifetime.

**The concept.** PIM role settings: activation maximum duration vs assignment duration.

**Why this is correct.** PIM has two separate clocks. The activation maximum duration (1 to 24 hours) limits each activation; the eligible assignment expiration limits how long a user stays eligible at all. The auditors' problem is long activations, so the activation maximum duration is the setting to lower. Changing eligibility expiration would remove eligibility, which the stem forbids.

**How to reason it out**

1. Separate the two durations in PIM: per activation and per assignment.
2. Match the symptom (activations last too long) to the per-activation setting.
3. Discard session and review controls, which do not end an active role.

> **Exam tip:** Activation maximum duration caps each elevation; assignment duration caps eligibility.

</details>

📖 Learn this topic: [SC-500 Microsoft Entra ID Access: PIM, Conditional Access, MFA, App Identity and Managed Identities](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-entra-id-pim-conditional-access-mfa/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 3

*Manage identity, access, and governance*

**A company manages the Global Administrator role with Privileged Identity Management. Two new requirements apply: activation must be completed with a phishing-resistant method even when the user signed in earlier in the session with a password and an Authenticator push, and a second person must confirm every activation. Which two role settings should you configure? (Select TWO.)** Choose 2.

- **a.** Require multifactor authentication on active assignment
- **b.** Require approval to activate
- **c.** On activation, require Microsoft Entra Conditional Access authentication context
- **d.** On activation, require multifactor authentication
- **e.** Require ticket information on activation

<details>
<summary>Show answer and explanation</summary>

**Answer: b, c**

- **a** ❌ This applies when an administrator creates an active assignment, not when an eligible user activates the role.
- **b** ✅ Approval sends each activation request to the selected approvers, so a second person must confirm it before the role becomes active.
- **c** ✅ This links activation to a Conditional Access policy for an authentication context. That policy can require the Phishing-resistant MFA authentication strength, so earlier push MFA does not satisfy it.
- **d** ❌ This accepts any MFA method, and Microsoft notes the user might not be prompted if they already completed MFA earlier in the session. The push MFA would satisfy it.
- **e** ❌ A ticket number is an information-only field; PIM does not verify it against a ticketing system, so no second person confirms the activation.

**The concept.** PIM activation requirements: authentication context for method strength, approval for a second person.

**Why this is correct.** Plain 'require MFA on activation' is satisfied by any MFA method and may not prompt at all if the session already contains MFA, so it cannot guarantee a phishing-resistant method. Requiring a Conditional Access authentication context lets a Conditional Access policy demand the Phishing-resistant MFA authentication strength at activation time. Approval is the only setting that puts a second person in the loop; ticket information is never validated.

**How to reason it out**

1. Split the requirements: method strength at activation, and a second person.
2. Recall that the MFA-on-activation setting accepts any MFA already in the token.
3. Use authentication context plus an authentication strength for the method requirement.
4. Use Require approval to activate for the second person.

> **Exam tip:** To control how strongly users authenticate at PIM activation, use an authentication context, not the plain MFA checkbox.

</details>

📖 Learn this topic: [SC-500 Microsoft Entra ID Access: PIM, Conditional Access, MFA, App Identity and Managed Identities](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-entra-id-pim-conditional-access-mfa/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 4

*Manage identity, access, and governance*

**A company runs a web app in Azure App Service. The app uses its system-assigned managed identity to read a database connection string from a key vault that uses the Azure RBAC permission model. The app never creates or changes secrets. You must follow the principle of least privilege. Which role should you assign to the managed identity at the vault scope?** Choose one.

- **a.** Key Vault Secrets User
- **b.** Key Vault Secrets Officer
- **c.** Key Vault Reader
- **d.** Key Vault Contributor

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Secrets User can read secret contents and nothing else, which is exactly what an app that consumes a connection string needs.
- **b** ❌ Secrets Officer can create, update, delete and purge secrets as well as read them. The app only reads, so this grants far more than it needs.
- **c** ❌ Key Vault Reader reads metadata of the vault and its objects but cannot read secret values, so the app could list the secret but not use it.
- **d** ❌ Key Vault Contributor is a control-plane role for managing vaults. It gives no access to secret values on a vault that uses Azure RBAC.

**The concept.** Key Vault data-plane roles split reading secret values (Secrets User) from managing secrets (Secrets Officer) and reading metadata only (Reader).

**Why this is correct.** The app needs the secret's value and nothing more. Key Vault Secrets User is the built-in role that reads secret contents without any write or delete rights. Key Vault Reader is the tempting near-twin, but it stops at metadata: names, attributes and tags, never the value. Secrets Officer works but breaks least privilege, and Key Vault Contributor manages the vault resource without touching its data.

**How to reason it out**

1. Identify what the identity must do: read a secret value only.
2. Rule out roles that only see metadata (Reader) or only manage the vault resource (Contributor).
3. Of the roles that can read values, pick the one without write, delete or purge rights.

> **Exam tip:** Read a secret's value: Key Vault Secrets User. See names only: Key Vault Reader.

</details>

📖 Learn this topic: [Secure Secrets and Keys with Azure Key Vault (SC-500)](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-azure-key-vault-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 5

*Manage identity, access, and governance*

**Contoso's developers deploy storage accounts from dozens of templates, and some templates leave anonymous blob access allowed. Security requires every new storage account in the subscription to end up with anonymous blob access disallowed, and deployments from the existing templates must keep succeeding without edits. Which Azure Policy configuration should you assign?** Choose one.

- **a.** A definition with the append effect that adds a tag recording allowBlobPublicAccess
- **b.** A definition with the audit effect that reports allowBlobPublicAccess set to true
- **c.** A definition with the modify effect that sets allowBlobPublicAccess to false
- **d.** A definition with the deny effect that rejects allowBlobPublicAccess set to true

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Append adds fields such as tags or array entries to a request; adding a tag does not change the anonymous access setting itself.
- **b** ❌ Audit only records non-compliance in the compliance report; the storage accounts would still be created with anonymous access allowed.
- **c** ✅ Modify alters the create or update request before it reaches the resource provider, so the property is corrected in flight and the deployment still succeeds.
- **d** ❌ Deny enforces the setting but fails every deployment from a template that leaves anonymous access allowed, which breaks the requirement that existing templates keep working.

**The concept.** Azure Policy's modify effect changes properties or tags on a create or update request before the resource provider processes it.

**Why this is correct.** The deciding constraint is that deployments must not fail while the setting must still end up correct. Modify is evaluated before deny and audit and rewrites the request, so the storage account is created with anonymous blob access disallowed. Deny would enforce the same outcome but by rejecting the deployment, which the stem rules out. Audit only reports, and append is for adding fields such as tags, not for flipping a security property.

**How to reason it out**

1. Identify the outcome: the property must be set correctly on every new account.
2. Identify the constraint: existing templates must keep deploying successfully.
3. Eliminate effects that only report (audit) or that reject requests (deny).
4. Choose the effect that rewrites the request in flight: modify.

> **Exam tip:** Fix it silently at deploy time with modify; block it with deny; just report it with audit.

</details>

📖 Learn this topic: [SC-500 Azure Governance: Policy, Defender for Cloud Compliance, Locks, RBAC and Backup Security](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-azure-governance-policy-rbac/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 6

*Manage identity, access, and governance*

**Developers need the Owner role on a production subscription a few times a month. The security team wants the same just-in-time activation, approval and audit trail it already uses for Microsoft Entra roles, applied to this Azure access. What should you do?** Choose one.

- **a.** Create eligible Owner assignments for the subscription in PIM
- **b.** Assign Owner through Azure RBAC with a condition on the assignment
- **c.** Create a custom Microsoft Entra role with Owner-equivalent permissions
- **d.** Enable just-in-time VM access on the subscription in Defender for Cloud

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ PIM manages Azure resource roles as well as Microsoft Entra roles. Eligible Owner assignments on the subscription give just-in-time activation with approval and auditing.
- **b** ❌ Role assignment conditions narrow what an assignment allows for certain actions. The assignment stays permanently active, with no activation or approval.
- **c** ❌ Microsoft Entra roles govern the directory, not Azure resources. Subscription Owner is an Azure RBAC role and cannot be reproduced as an Entra role.
- **d** ❌ Just-in-time VM access opens management ports on VMs for a limited time. It does not grant or time-limit Azure roles.

**The concept.** PIM for Azure resources gives just-in-time access to Azure RBAC roles.

**Why this is correct.** PIM covers three kinds of access: Microsoft Entra roles, Azure resource roles and group membership or ownership. Subscription Owner is an Azure RBAC role, so the answer is an eligible assignment on the subscription in PIM, with the same activation settings (approval, MFA, maximum duration). Just-in-time VM access sounds similar but only governs network ports to VMs.

**How to reason it out**

1. Identify the access type: an Azure RBAC role on a subscription.
2. Recall that PIM supports Azure resource roles, not only Entra roles.
3. Reject look-alikes: Entra custom roles (directory only) and JIT VM access (ports only).

> **Exam tip:** Owner on a subscription is managed just in time with PIM for Azure resources.

</details>

📖 Learn this topic: [SC-500 Microsoft Entra ID Access: PIM, Conditional Access, MFA, App Identity and Managed Identities](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-entra-id-pim-conditional-access-mfa/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 7

*Secure storage, databases, and networking*

**Fabrikam's compliance team finds that a legacy line-of-business app still uploads files to a storage account over plain HTTP, and a branch server maps an Azure file share over SMB without encryption. Both connections must be refused from now on. Which storage account setting should you enable?** Choose one.

- **a.** Minimum TLS version
- **b.** Infrastructure encryption
- **c.** Customer-managed keys
- **d.** Secure transfer required

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The minimum TLS version applies to connections that already use TLS; it doesn't refuse plain HTTP requests or unencrypted SMB sessions.
- **b** ❌ Infrastructure encryption adds a second layer of encryption at rest; it does nothing to unencrypted traffic in transit.
- **c** ❌ Customer-managed keys control the key used to encrypt data at rest, not whether clients connect over an encrypted channel.
- **d** ✅ This setting makes the account reject REST requests made over HTTP and SMB connections that don't use encryption, which covers both findings.

**The concept.** Secure transfer required forces encryption in transit for REST (HTTPS only) and SMB (encrypted sessions only).

**Why this is correct.** The two findings are both about data in transit: an HTTP upload and an SMB mapping without encryption. Secure transfer required is the account setting that refuses exactly those requests. Infrastructure encryption and customer-managed keys are encryption-at-rest controls, and the minimum TLS version only constrains connections that are already using TLS, so neither stops plain HTTP.

**How to reason it out**

1. Classify the problem: traffic is unencrypted in transit, not at rest.
2. Recall which setting rejects HTTP and unencrypted SMB.
3. Discard the at-rest options (infrastructure encryption, customer-managed keys).
4. Note that a TLS floor doesn't apply to requests that never use TLS.

> **Exam tip:** In transit: Secure transfer required. At rest: Microsoft-managed keys, CMK, infrastructure encryption.

</details>

📖 Learn this topic: [SC-500 Azure Storage Account Security: Firewall, Defender for Storage, Encryption, SAS and Access](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-storage-account-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 8

*Secure storage, databases, and networking*

**A storage account hosts 40 containers, and a review finds several set to allow anonymous read access to blobs. Partner applications that sign in with Microsoft Entra ID over the internet must keep working. You need to stop anonymous reads in every container, including containers created later, with the least administrative effort. What should you do?** Choose one.

- **a.** Set Allow storage account key access to Disabled to stop anonymous blob reads
- **b.** Set Allow Blob anonymous access to Disabled on the storage account
- **c.** Change the anonymous access level of each affected blob container to Private
- **d.** Set Public network access to Disabled on the storage account

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Disallowing Shared Key stops key-signed requests; anonymous requests carry no authorization at all and still succeed on containers that allow them.
- **b** ✅ The account-level setting overrides every container's access level, so no container, existing or future, can serve anonymous reads, and Entra-authorized requests are unaffected.
- **c** ❌ That fixes today's containers but needs repeating for every new container, so it isn't the least-effort way to cover future ones.
- **d** ❌ This would block the partners' internet requests as well, breaking the requirement that they keep working.

**The concept.** Anonymous blob access is controlled at two levels; disallowing it on the account overrides every container's setting.

**Why this is correct.** Allow Blob anonymous access is the account-level switch: when it's disabled, container access levels are ignored and no anonymous request succeeds, now or for containers created later. Changing containers one by one works but must be repeated. Disabling Shared Key doesn't touch anonymous requests, and disabling public network access would also cut off the partners.

**How to reason it out**

1. Spot the scope: every container, including future ones.
2. Recall the account-level anonymous access setting overrides container access levels.
3. Check the partner constraint: Entra-authorized internet access must survive.
4. Reject options that are per-container or block all public traffic.

> **Exam tip:** Account-level 'Allow Blob anonymous access = Disabled' beats any container's access level.

</details>

📖 Learn this topic: [SC-500 Azure Storage Account Security: Firewall, Defender for Storage, Encryption, SAS and Access](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-storage-account-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 9

*Secure storage, databases, and networking*

**A logical server in Azure SQL Database hosts 20 databases. A partner's analysts connect from a fixed public IP range and must reach only the Reporting database; the other 19 databases must stay unreachable from that range. Public network access is set to Selected networks. What should you configure?** Choose one.

- **a.** A database-level IP firewall rule in Reporting, created with sp_set_database_firewall_rule
- **b.** A server-level IP firewall rule, created from Set server firewall on the Reporting database
- **c.** A server-level IP firewall rule for the range, created with sp_set_firewall_rule in master
- **d.** A virtual network rule for the partner range, added on the server's Networking page

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Database-level IP rules are stored in the individual database and grant access only to that database, which is exactly the isolation required.
- **b** ❌ Set server firewall on a database's overview page still creates a server-level rule, which opens every database on the logical server to the range.
- **c** ❌ Creating the rule with T-SQL in master still makes it a server-level rule, so it applies to all databases on the server.
- **d** ❌ Virtual network rules admit traffic from subnets in Azure virtual networks with a service endpoint, not public IP ranges, and they also apply server-wide.

**The concept.** Azure SQL Database has two IP firewall scopes: server-level rules (stored in master, apply to every database) and database-level rules (stored in one database, apply only there).

**Why this is correct.** The requirement is per-database isolation for a public IP range. A database-level IP firewall rule is stored inside Reporting and lets the range reach that database only. Any server-level rule, whether created from a database's Set server firewall button or with sp_set_firewall_rule in master, opens all 20 databases. Virtual network rules match Azure subnets, not internet IP ranges.

**How to reason it out**

1. Identify the source: a public IP range, so an IP firewall rule is needed.
2. Identify the scope: one database, not the whole server.
3. Server-level rules (portal or master) apply to every database, so they over-grant.
4. Create the rule inside the target database with sp_set_database_firewall_rule.

> **Exam tip:** Need one database only? Use a database-level IP rule (T-SQL in that database); server-level rules open every database.

</details>

📖 Learn this topic: [SC-500 Database Security: Azure SQL Hardening, Auditing and Defender for Databases](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-sql-security-auditing-defender-for-databases/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 10

*Secure storage, databases, and networking*

**Fabrikam runs a web VM in subnet Web. An NSG on the Web subnet has an inbound rule at priority 200 that allows TCP 443 from the Internet service tag. The VM's network interface has its own NSG that contains only the default rules. Internet users still can't reach the site. The network team wants the fix to stay within the existing NSGs. What should you do?** Choose one.

- **a.** Add an outbound rule that allows TCP 443 to Internet in the NSG on the network interface
- **b.** Add an inbound rule that allows TCP 443 from Internet to the NSG on the network interface
- **c.** Change the priority of the TCP 443 rule in the subnet NSG from 200 to 100
- **d.** Replace the subnet rule with a Virtual Network Manager security admin rule set to Allow

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ NSGs are stateful, so replies to an allowed inbound flow return automatically; the block is on the inbound side of the NIC NSG.
- **b** ✅ Inbound traffic must be allowed by the subnet NSG and then by the NIC NSG. The NIC NSG's default DenyAllInBound drops the traffic, so it needs its own allow rule.
- **c** ❌ The subnet rule already matches and allows the traffic; a lower number changes nothing because the drop happens in the NIC NSG.
- **d** ❌ An Allow admin rule hands the flow on to the NSGs, so the NIC NSG's default deny still drops it, and the fix also leaves the NSGs.

**The concept.** When a subnet and a network interface both have an NSG, a flow must be allowed by both: inbound traffic is evaluated by the subnet NSG first and then by the NIC NSG.

**Why this is correct.** The subnet NSG allows the flow, but the NIC NSG only has default rules. Internet traffic doesn't match AllowVnetInBound or AllowAzureLoadBalancerInBound, so DenyAllInBound (priority 65500) drops it. Adding an allow rule to the NIC NSG fixes it. Changing the subnet rule's priority doesn't touch the NIC NSG, an outbound rule is unnecessary because NSGs are stateful, and an Allow security admin rule still passes the flow to both NSGs.

**How to reason it out**

1. Trace inbound traffic: subnet NSG first, then the NIC NSG.
2. The subnet NSG allows TCP 443, so the drop must happen at the NIC.
3. A NIC NSG with only default rules denies inbound Internet traffic.
4. Add the allow rule to the NIC NSG; return traffic is handled statefully.

> **Exam tip:** Two NSGs on one path means two gates: subnet and NIC must both allow the flow.

</details>

📖 Learn this topic: [SC-500 Network Security: NSGs, Virtual Network Manager, VPN, Private Link and Azure Firewall](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-network-security-nsg-firewall-private-link/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 11

*Secure storage, databases, and networking*

**Developers at Contoso create their own storage accounts in several subscriptions under one management group. The security team requires that any deployment creating or updating a storage account so that it allows anonymous blob access fails with an error the developer sees, while existing compliant accounts are left alone. What should you do?** Choose one.

- **a.** Enable Microsoft Defender for Storage on the subscriptions under the management group
- **b.** Assign the built-in policy that disallows storage account public access, with the Audit effect, at the management group
- **c.** Assign the built-in policy that disallows storage account public access, with the Deny effect, at the management group
- **d.** Assign the built-in policy that configures storage account public access to be disallowed, with the Modify effect

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Defender for Storage detects threats and suspicious access; it doesn't block a deployment that changes a configuration setting.
- **b** ❌ Audit only marks non-compliant accounts in the compliance report; the deployment still succeeds.
- **c** ✅ A Deny assignment evaluates every create and update request in scope and rejects any that would permit anonymous blob access.
- **d** ❌ The Modify policy quietly rewrites the setting to disallowed during the request, so the deployment succeeds instead of failing with an error the developer sees.

**The concept.** Azure Policy effects: Deny rejects a non-compliant request, Modify alters it to be compliant, Audit only reports it.

**Why this is correct.** The requirement is preventive and visible: the non-compliant deployment itself must fail. Assigning the built-in public-access policy with Deny at the management group covers every subscription below it and refuses non-compliant creates and updates with a policy error. The same policy with Audit only reports. The separate built-in 'Configure your Storage account public access to be disallowed' policy uses Modify: it alters the request so the account ends up compliant, which is a valid hardening choice but doesn't make the deployment fail. Defender for Storage is a detection plan and blocks nothing.

**How to reason it out**

1. Identify the requirement: the deployment must fail with an error.
2. Choose Azure Policy for configuration rules across subscriptions.
3. Separate the effects: Audit reports, Modify rewrites, Deny rejects.
4. Scope it at the management group so every subscription inherits it.

> **Exam tip:** Report it: Audit. Silently fix it: Modify. Make the deployment fail: Deny.

</details>

📖 Learn this topic: [SC-500 Azure Storage Account Security: Firewall, Defender for Storage, Encryption, SAS and Access](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-storage-account-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 12

*Secure compute*

**Before rolling out Microsoft 365 Copilot, a SharePoint administrator at Contoso must list every SharePoint and OneDrive site whose content is broadly exposed today, including sites opened to 'Everyone except external users' years ago. Contoso has SharePoint Advanced Management. Which data access governance report should the administrator run first?** Choose one.

- **a.** The sensitivity labels applied to files report
- **b.** The 'Everyone except external users' activity report
- **c.** The sharing links activity report for the tenant
- **d.** The site permissions report for your organization

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ This snapshot shows which sites hold files with chosen labels; it does not show how broadly each site is shared.
- **b** ❌ Activity reports cover only sharing that happened in the last 28 days, so access granted years ago is missed.
- **c** ❌ This activity report finds sites where many new sharing links were created recently; it is not a baseline of existing permissions.
- **d** ✅ It is a snapshot of the current permission structure across all SharePoint and OneDrive sites, so it finds broad access regardless of when it was granted.

**The concept.** SharePoint data access governance reports come in two kinds: snapshot reports (current state) and activity reports (the last 28 days).

**Why this is correct.** The requirement is a baseline of existing exposure, including old grants. The site permissions snapshot report analyses the permission structure of every SharePoint and OneDrive site and highlights sites with broad access such as 'Everyone except external users'. The EEEU and sharing-links reports are activity reports that only look back 28 days, so they catch new oversharing but not the backlog. The sensitivity-label report addresses a different question: where labelled files live.

**How to reason it out**

1. Decide whether you need current state or recent activity.
2. Old grants mean current state, so a snapshot report is required.
3. Of the snapshot reports, only the site permissions report shows how broadly sites are shared.
4. Use activity reports afterwards to monitor new oversharing.

> **Exam tip:** Baseline exposure: snapshot (site permissions) report. Recent oversharing: activity reports, which look back only 28 days.

</details>

📖 Learn this topic: [SC-500 Security for AI: Copilot Oversharing, Purview DSPM, Entra Agent ID, Foundry Guardrails and Defender for AI](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-security-for-ai-agents-copilot-foundry/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 13

*Secure compute*

**An assessment shows that an HR site is shared with 'Everyone except external users'. Until the site owner fixes permissions, legal requires that Microsoft 365 Copilot stop using the site's content in answers for everyone. Employees who already work in the site must keep opening it directly during the cleanup. What should you configure?** Choose one.

- **a.** The site's external sharing turned off for guests and anonymous links
- **b.** A site access review sent to the HR site owner
- **c.** Restricted Content Discovery on the HR site
- **d.** Restricted access control that limits the site to an HR security group

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ The exposure is internal (EEEU), so tightening external sharing changes nothing for Copilot answers to employees.
- **b** ❌ A review asks the owner to fix permissions later; it doesn't stop Copilot from using the content in the meantime.
- **c** ✅ It stops the site's content from appearing in Copilot and organization-wide search while leaving permissions, and direct access, unchanged.
- **d** ❌ This removes access for every current user outside the HR group, which breaks the requirement that existing users keep working in the site.

**The concept.** Restricted Content Discovery hides a site from Copilot and organization-wide search without changing who can open it.

**Why this is correct.** Copilot only returns content the user can already access, so the quick fix for an overshared site is to stop it being discovered while permissions are cleaned up. Restricted Content Discovery does exactly that and leaves permissions alone, so people who use the site can still open it directly. Restricted access control is a real fix for oversharing, but it cuts off current users outside the chosen group. A site access review is the slower, collaborative fix. External sharing settings don't affect internal EEEU exposure.

**How to reason it out**

1. Identify the immediate need: Copilot must stop surfacing the content.
2. Identify the constraint: current users keep direct access.
3. Restricted access control changes access, so it breaks the constraint.
4. Restricted Content Discovery changes discoverability only, so it fits.

> **Exam tip:** Hide from Copilot but keep access: Restricted Content Discovery. Change who can enter the site: restricted access control.

</details>

📖 Learn this topic: [SC-500 Security for AI: Copilot Oversharing, Purview DSPM, Entra Agent ID, Foundry Guardrails and Defender for AI](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-security-for-ai-agents-copilot-foundry/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 14

*Secure compute*

**A company is deploying new Windows Server VMs for a payments workload. Auditors require that the temporary disk and the OS and data disk caches are encrypted at rest, and the operations team does not want encryption work to consume the VMs' CPU. What should you enable on the new VMs?** Choose one.

- **a.** Server-side encryption through a disk encryption set and a customer-managed key
- **b.** Azure Disk Encryption with BitLocker and a key encryption key held in Key Vault
- **c.** Encryption at host on each VM, with platform-managed or customer-managed keys
- **d.** Double encryption at rest through a disk encryption set on each managed disk

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Server-side encryption protects persisted OS and data disks only; it doesn't encrypt temp disks or disk caches.
- **b** ❌ ADE encrypts inside the guest, so it uses the VM's CPU, and it is scheduled for retirement; Microsoft points new VMs to encryption at host.
- **c** ✅ Encryption at host encrypts temp disks and disk caches on the VM host and doesn't use the VM's CPU, which meets both requirements.
- **d** ❌ Double encryption adds a second infrastructure layer to persisted disks, snapshots and images, not to temp disks or caches.

**The concept.** Azure offers server-side encryption (SSE), encryption at host, Azure Disk Encryption (ADE) and confidential disk encryption; they differ in what they cover and where the encryption runs.

**Why this is correct.** The requirement covers temp disks and caches, which SSE (with or without a customer-managed key or double encryption) never encrypts. ADE covers them, but it runs BitLocker inside the guest and so uses the VM's CPU, and ADE is scheduled for retirement on 15 September 2028. Encryption at host encrypts temp disks, caches and the data flow to storage on the host itself, with no guest CPU cost.

**How to reason it out**

1. List what must be encrypted: temp disk and caches, not just persisted disks.
2. Rule out SSE options: they protect persisted disks only.
3. Rule out ADE: it runs in the guest and is being retired.
4. Choose encryption at host for new VMs.

> **Exam tip:** Temp disks and caches encrypted with no guest CPU cost means encryption at host; SSE alone never covers them.

</details>

📖 Learn this topic: [SC-500 Server and VM Security: Disk Encryption, Bastion, JIT, Arc and Defender for Servers](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-vm-security-bastion-jit-defender-for-servers/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 15

*Secure compute*

**Contoso enabled Defender for Containers on a subscription that hosts three AKS clusters. Registry image findings and Kubernetes audit-log alerts appear, but a red-team test that runs a cryptocurrency miner binary inside a pod produces no alert. What should the security team deploy to the clusters?** Choose one.

- **a.** The Azure Policy add-on for Kubernetes, deployed to each of the clusters
- **b.** Defender agentless discovery for Kubernetes, enabled in the plan settings
- **c.** Container insights, with the Azure Monitor agent deployed to each cluster
- **d.** The Defender sensor, deployed as a DaemonSet on each cluster's nodes

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The Azure Policy add-on audits and enforces workload configuration at admission; it doesn't watch running processes or raise threat alerts.
- **b** ❌ Agentless discovery inventories clusters and configurations through APIs; it has no view of processes inside running containers.
- **c** ❌ Container insights collects performance data and logs for monitoring; it isn't a Defender threat-detection component.
- **d** ✅ Process-level runtime detections such as a miner starting inside a container come from the sensor running on the nodes; audit-log analysis can't see processes.

**The concept.** Defender for Containers mixes agentless capabilities (discovery, registry vulnerability assessment, audit-log detections) with sensor-based runtime protection on the nodes.

**Why this is correct.** The symptoms show the agentless parts working: registry findings and audit-log alerts arrive. A miner launched inside a pod is a node/workload runtime event, which only the Defender sensor (a DaemonSet on every node) observes. The Azure Policy add-on governs admission, Container insights is monitoring, and agentless discovery reads APIs, so none of them would alert on the process.

**How to reason it out**

1. List what is already working: agentless registry scanning and audit-log alerts.
2. Classify the missing signal: a process inside a container, which is runtime telemetry.
3. Map runtime telemetry to the component that collects it: the Defender sensor on the nodes.
4. Discard admission (Policy add-on), monitoring (Container insights) and API-only (agentless) components.

> **Exam tip:** Process-level container threats need the Defender sensor; agentless Defender for Containers features can't see inside running pods.

</details>

📖 Learn this topic: [SC-500 Application Platform Security: AKS, Containers, Functions, App Service, WAF and API Management](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-aks-containers-app-service-waf-api-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 16

*Secure compute*

**In Microsoft Purview DSPM, the default data risk assessment flags a finance SharePoint site. It holds files labelled Highly Confidential and many unlabelled files that contain credit card numbers. Copilot and agents must stop summarizing Highly Confidential items, the unlabelled sensitive files must get a label automatically, and the rest of the site must stay available to Copilot. Which two Protect-tab actions should you take? (Select TWO.)** Choose 2.

- **a.** Hide the finance site's Highly Confidential content with Restricted Content Discovery
- **b.** Restrict access by label for the Highly Confidential label
- **c.** Start a site access review of who can open files with that label
- **d.** Create an auto-labeling policy for the credit card numbers
- **e.** Create a retention policy for unlabelled credit card files not opened in three years

<details>
<summary>Show answer and explanation</summary>

**Answer: b, d**

- **a** ❌ Restricted Content Discovery works at site level, so it exempts the whole site from Copilot, which breaks the requirement that the rest of the site stays available.
- **b** ✅ This creates a DLP policy that prevents Microsoft 365 Copilot and agents from summarizing items with the selected label, leaving other content usable.
- **c** ❌ A site access review asks the owner to check permissions; it neither applies labels nor blocks Copilot processing.
- **d** ✅ An auto-labeling policy applies a sensitivity label automatically to unlabelled files that contain the sensitive information type.
- **e** ❌ This deletes stale content; it doesn't label sensitive files or stop Copilot from summarizing labelled ones.

**The concept.** The Protect tab of a data risk assessment offers four remediations: restrict access by label (DLP for Copilot), restrict all items (Restricted Content Discovery), auto-labeling, and retention.

**Why this is correct.** Two separate problems need two controls. For labelled items, 'Restrict access by label' creates a DLP policy for the Microsoft 365 Copilot location that stops Copilot and agents summarizing items with that label, so it targets only the Highly Confidential files. For unlabelled sensitive files, an auto-labeling policy applies a label based on the detected credit card numbers. 'Restrict all items' would also stop Copilot summarizing the labelled files, but it removes the whole site from Copilot, which the requirement forbids. Retention and access reviews address stale content and permissions, not labels or Copilot processing.

**How to reason it out**

1. Split the requirement: block Copilot on one label, and label unlabelled sensitive files.
2. Copilot block by label is the DLP-based 'Restrict access by label'.
3. Automatic labelling is an auto-labeling policy.
4. Reject 'Restrict all items' because it hides the whole site.

> **Exam tip:** Data risk assessment remediations: label-scoped DLP for Copilot, site-wide Restricted Content Discovery, auto-labeling, retention. Pick by scope.

</details>

📖 Learn this topic: [SC-500 Security for AI: Copilot Oversharing, Purview DSPM, Entra Agent ID, Foundry Guardrails and Defender for AI](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-security-for-ai-agents-copilot-foundry/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 17

*Manage and monitor security posture*

**A company turned on Microsoft Defender for Cloud for its Azure subscriptions and uses only the free posture features. The security lead now wants to see how an attacker on the internet could chain an exposed, vulnerable virtual machine to a storage account that holds sensitive data. What should you enable first?** Choose one.

- **a.** Defender for Servers Plan 1 on the subscriptions
- **b.** The Defender for Resource Manager plan on the subscriptions
- **c.** The Defender for Storage plan on the subscriptions
- **d.** The Defender CSPM plan on the subscriptions

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Plan 1 brings Defender for Endpoint EDR and agent-based vulnerability scanning, but it does not provide attack path analysis.
- **b** ❌ Defender for Resource Manager detects suspicious management-plane operations; it does not model attack paths.
- **c** ❌ Defender for Storage adds threat detection and malware scanning for storage accounts; it does not map chains of risk across resources.
- **d** ✅ Attack path analysis, which maps exploitable chains from internet entry points to critical targets, is a Defender CSPM capability that Foundational CSPM does not include.

**The concept.** Foundational CSPM is free and gives recommendations, the secure score and the Microsoft cloud security benchmark. The paid Defender CSPM plan adds contextual risk tools such as attack path analysis, cloud security explorer and risk prioritization.

**Why this is correct.** The requirement is to see how an internet attacker could move from an exposed VM to sensitive data: that is an attack path. Attack path analysis is listed only under Defender CSPM. Workload plans such as Defender for Storage, Defender for Servers or Defender for Resource Manager detect threats on their own resource types but don't build the cross-resource graph that attack paths come from.

**How to reason it out**

1. Recognise the need: a chain from an internet entry point to a sensitive target.
2. That chain is an attack path.
3. Check which plan includes attack path analysis: Defender CSPM, not Foundational CSPM.
4. Workload protection plans protect single resource types and don't model paths.

> **Exam tip:** Attack paths, cloud security explorer and risk prioritization all need the paid Defender CSPM plan.

</details>

📖 Learn this topic: [SC-500 Defender for Cloud Posture: Defender CSPM, Compliance, Workload Plans, AWS/GCP Connectors and EASM](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-defender-for-cloud-cspm-multicloud-easm/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 18

*Manage and monitor security posture*

**You enabled Defender CSPM on a subscription three days ago. Several internet-facing VMs run software with known critical CVEs, yet Attack path analysis shows no paths. During a cost review, a colleague changed the Defender CSPM plan's settings from their defaults. You hold the Security Reader role. What should you do?** Choose one.

- **a.** Run the internet-exposed machines template in cloud security explorer first
- **b.** Turn Agentless scanning for machines back on for the subscription
- **c.** Assign the CIS Azure Foundations standard in the subscription's security policies
- **d.** Ask for Security Admin in place of your Security Reader role assignment

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Cloud security explorer queries the security graph; running a query does not add the missing vulnerability data or create attack paths.
- **b** ✅ Attack path analysis lists agentless scanning as a prerequisite: without it, Defender CSPM has no software and vulnerability data from the VM disks to build paths from.
- **c** ❌ Adding a compliance standard changes the regulatory compliance dashboard, not the data that attack path analysis uses.
- **d** ❌ Security Reader is one of the roles that can view attack paths, so a role change would not make missing paths appear.

**The concept.** Attack path analysis needs Defender CSPM plus agentless scanning, and any of Security Reader, Security Admin, Reader, Contributor or Owner to view the results.

**Why this is correct.** The plan is on and the role is sufficient, so the missing piece is the data source: the plan's agentless scanning component, which the cost review turned off. Agentless scanning reads VM disk snapshots to find software and vulnerabilities, which the attack path engine needs to identify an exploitable entry point. A compliance standard or a cloud security explorer query does not add that data.

**How to reason it out**

1. Confirm the plan: Defender CSPM is enabled.
2. Confirm the role: Security Reader can view attack paths.
3. Check the plan's components: agentless scanning for machines must be on.
4. Turn on agentless scanning and allow the next scan cycle.

> **Exam tip:** Defender CSPM alone isn't enough for attack paths: agentless scanning must be on too.

</details>

📖 Learn this topic: [SC-500 Defender for Cloud Posture: Defender CSPM, Compliance, Workload Plans, AWS/GCP Connectors and EASM](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-defender-for-cloud-cspm-multicloud-easm/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 19

*Manage and monitor security posture*

**A company is deploying Microsoft Sentinel in a subscription whose only Log Analytics workspace was created automatically by Microsoft Defender for Cloud. When an administrator opens the page to add Microsoft Sentinel to a workspace, that workspace isn't offered. What should the administrator do?** Choose one.

- **a.** Turn on the Defender CSPM plan for the subscription, then retry
- **b.** Assign Microsoft Sentinel Contributor on the default workspace first
- **c.** Create a new Log Analytics workspace and add Microsoft Sentinel to it
- **d.** Move the default workspace to a different resource group, then try again

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Defender CSPM is a posture plan; enabling it doesn't change which workspaces can host Microsoft Sentinel.
- **b** ❌ No role assignment makes a Defender for Cloud default workspace eligible; those workspaces are excluded from the list by design.
- **c** ✅ Microsoft Sentinel can't be installed on the default workspaces that Defender for Cloud creates, so a workspace of your own is needed.
- **d** ❌ Moving the workspace doesn't change the fact that it's a Defender for Cloud default workspace, which Microsoft Sentinel doesn't support.

**The concept.** Microsoft Sentinel is enabled on top of a Log Analytics workspace you choose. The default workspaces that Microsoft Defender for Cloud creates aren't listed and can't host Microsoft Sentinel.

**Why this is correct.** The workspace is missing because it's a Defender for Cloud default workspace, and Microsoft Sentinel can't be installed on those. The fix is to create a Log Analytics workspace (in the region you want) and add Microsoft Sentinel to it. Role assignments, Defender plans and moving the workspace don't make a default workspace eligible.

**How to reason it out**

1. Notice where the only workspace came from: Defender for Cloud created it automatically.
2. Recall that default Defender for Cloud workspaces aren't shown when you add Microsoft Sentinel.
3. Plan a dedicated workspace for Microsoft Sentinel instead.
4. Create it, then add Microsoft Sentinel and connect data sources.

> **Exam tip:** Microsoft Sentinel needs a workspace you create; Defender for Cloud's default workspaces can't host it.

</details>

📖 Learn this topic: [SC-500 Microsoft Sentinel: Workspaces, Roles, Data Connectors, Automation Rules and Retention](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/microsoft-sentinel-data-connectors-automation-retention/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

## Question 20

*Manage and monitor security posture*

**Contoso runs one Security Copilot workspace whose session data is stored in the United States. A new EU compliance team must have its prompts and responses stored at rest in Europe, and the SOC team's existing sessions must stay where they are. What should you do?** Choose one.

- **a.** Create a second workspace and set its data storage location to Europe (EU)
- **b.** Change the data storage location of the existing workspace to Europe (EU)
- **c.** Set the prompt evaluation location of the existing workspace to Europe (EU)
- **d.** Attach a new capacity created in an EU resource group to the existing workspace

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Data storage location is chosen when a workspace is created, so a separate EU workspace gives the compliance team EU storage while the SOC workspace is untouched.
- **b** ❌ A workspace's data storage location is immutable after creation; it can't be switched, and switching would also move the SOC team's data.
- **c** ❌ Prompt evaluation location controls where prompts are processed on GPUs, not where session data is stored at rest.
- **d** ❌ Capacity supplies Security Compute Units; it doesn't decide where the workspace stores session data.

**The concept.** Each Security Copilot workspace has its own data storage location (for example US, EU, UK, ANZ or CH), set at creation and fixed afterwards.

**Why this is correct.** The requirement is data at rest in Europe for one team only. Data storage location is a workspace property chosen at creation and can't be changed, so the way to get EU storage is a new workspace for that team. Prompt evaluation location is about processing, and capacity only funds the workspace with SCUs.

**How to reason it out**

1. Identify the requirement: where data is stored at rest, for one team.
2. Recall that data storage location is set per workspace at creation and is immutable.
3. Rule out settings that govern processing (prompt evaluation) or compute (capacity).
4. Create a dedicated workspace with the EU storage location.

> **Exam tip:** To change where Security Copilot data rests, create a new workspace; the storage location never changes after creation.

</details>

📖 Learn this topic: [SC-500 Microsoft Security Copilot: Workspaces, Roles, Plugins and Agents](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-security-copilot-workspaces-plugins-agents/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

---

[← Back to the SC-500 study guide](README.md)
