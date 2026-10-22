# Domain 1: Manage identity, access, and governance (24%)

Microsoft weights this domain at 20–25%. It covers who can sign in and with how much privilege (Entra ID), where secrets and keys live (Key Vault), and the guardrails that keep configuration secure (Azure Policy, Defender for Cloud standards, locks, RBAC, backup protection and IaC). Most questions give a requirement plus a constraint such as "least privilege", "no standing access" or "must not be reversible", then offer several real features that differ by one property.

## 1.1 Secure access to resources by using Microsoft Entra ID

**Privileged Identity Management (PIM)**

- PIM replaces standing admin access with just-in-time activation. It needs Microsoft Entra ID P2 or Entra ID Governance for the covered users.
- Every assignment answers two separate questions:

| Question                         | Option     | Meaning                                                                      |
| -------------------------------- | ---------- | ---------------------------------------------------------------------------- |
| Does the user hold the role now? | Eligible   | Nothing until activated (MFA, auth context, justification, ticket, approval) |
|                                  | Active     | Holds the role immediately: standing access, even if it later expires        |
| When does the assignment end?    | Permanent  | Never expires (if role settings allow it)                                    |
|                                  | Time-bound | Ends on a set date with no manual cleanup                                    |

- "No standing privilege" = eligible. "Access ends on a known date" = time-bound. A three-month contractor gets a time-bound eligible assignment.
- **Break-glass accounts** are the deliberate exception: at least two cloud-only, permanently active Global Administrators, excluded from policies that could lock them out, using a strong credential such as a FIDO2 passkey, and alerted on every sign-in.
- **Role settings** (per Entra role, per Azure resource role, per group):
  - Activation maximum duration (1–24 hours for Entra roles) caps each elevation. It does not touch eligibility.
  - Assignment expiration controls how long the _assignment_ lasts, not each activation.
  - "Require MFA on activation" may not prompt again if the user already did MFA, and it does not pick the method. "Require Conditional Access authentication context" can force a strength such as phishing-resistant MFA. Choose one of the two.
  - Approval goes to named approvers; with none named, Privileged Role Administrators and Global Administrators approve.
  - Ticket numbers are recorded, not validated.
- **PIM for Azure resources** makes Azure RBAC roles (Owner, Contributor, etc.) eligible at management group, subscription, resource group or resource scope.
- **PIM for Groups**: when one group carries the access, make group membership eligible instead of making every underlying role eligible per user.
- **Trap:** PIM is not just-in-time VM access. JIT VM access (Defender for Cloud) opens network ports; PIM controls role membership.

**Conditional Access**

- If-then rules evaluated after first-factor authentication. All matching policies combine, and every requirement must be met. Needs Entra ID P1.
- Testing: **report-only mode** measures a policy against real sign-ins over time (sign-in logs, insights workbook). The **What If** tool simulates one hypothetical sign-in. Neither enforces anything. A pilot group _does_ enforce on its members.
- For broad policies: exclude the emergency access accounts and run report-only first.
- Conditions to know:
  - **Client apps → legacy authentication**: Exchange ActiveSync and "Other clients" cannot do MFA. Select them and Block.
  - **Named locations**: IP ranges can be marked trusted (lowers ID Protection sign-in risk, matches "All trusted locations"). Countries locations cannot be trusted. "MFA except from the office" = create the trusted IP location, then exclude it.
  - Filter for devices matches device attributes. "Unknown platforms" catches unusual clients, not legacy protocols.
- **Authentication strengths**: built-in Multifactor, Passwordless MFA, Phishing-resistant MFA, plus custom. An exact list of methods ("passkeys or Windows Hello, nothing else") needs a **custom** strength.
- **Session controls**: sign-in frequency sets a reauthentication interval. Persistent browser session only decides whether a session survives closing the browser. Continuous access evaluation (CAE) revokes access in near real time after critical events. It is not a timer.

**Authentication methods**

- Methods are **enabled** for groups in the Authentication methods policy (legacy MFA/SSPR method management ended 30 September 2025). Conditional Access **requires** them through authentication strengths. A strength cannot enable a method.
- **Temporary Access Pass (TAP)**: time-limited admin-issued passcode for passwordless onboarding or recovery. Settings: minimum/maximum lifetime (the maximum is the real cap), default lifetime (just a pre-fill), one-time use, length. SSPR cannot bootstrap a first credential.

| Method                          | Passwordless | Phishing-resistant  | Bound to                         |
| ------------------------------- | ------------ | ------------------- | -------------------------------- |
| Windows Hello for Business      | Yes          | Yes                 | One PC's TPM                     |
| Passkey (FIDO2) on security key | Yes          | Yes                 | The key, carried between devices |
| Passkey in Authenticator        | Yes          | Yes                 | The user's phone                 |
| Multifactor CBA                 | Yes          | Yes                 | A certificate / smart card       |
| Authenticator phone sign-in     | Yes          | No (can be relayed) | The user's phone                 |
| SMS / voice                     | No           | No                  | A phone number                   |

- Shared or roaming workstations → a passkey that travels with the user. Smart cards without AD FS → Entra certificate-based authentication. Only multifactor CBA meets the phishing-resistant strength.

**App identities and consent**

- **App registration** = application object, one in the home tenant: redirect URIs, credentials, supported account types, requested permissions. **Enterprise application** = service principal, one per tenant that uses the app: assignments, consented permissions, sign-in settings.
- A partner's users signing in with their own accounts → make the app multitenant. B2B guests would create accounts in your tenant.
- Enterprise app properties: **Assignment required = Yes** restricts sign-in to assigned users/groups. **Enabled for users to sign in = No** stops all new tokens. **Visible to users = No** only hides the tile.
- Group assignment is not transitive: nested group members are not assigned.
- App credentials: client secret (avoid), certificate (workloads outside Azure with no managed identity or IdP), **federated identity credential** (trusts an external OIDC issuer such as GitHub Actions; no secret to rotate).
- **Delegated** permissions act for a signed-in user. **Application** permissions act as the app, tenant-wide, and always need admin consent.
- User consent settings: Do not allow / allow for verified publishers and selected (low-impact classified) permissions / allow for all apps (legacy, least safe). If a verified app asking only for basic permissions still needs admin approval, **classify** those permissions.
- **Admin consent workflow** lets users request an app from the prompt; designated reviewers approve or deny, with a record.
- **Trap:** changing consent settings never revokes existing grants. For an illicit consent grant: set Enabled for users to sign in = No, delete the grant (oauth2PermissionGrant or app role assignment), then investigate logs.

**Managed identities**

|           | System-assigned                               | User-assigned                                                  |
| --------- | --------------------------------------------- | -------------------------------------------------------------- |
| Created   | As part of one resource                       | As a standalone resource                                       |
| Lifecycle | Deleted with the resource                     | Survives any resource using it                                 |
| Sharing   | One resource                                  | Many resources                                                 |
| Fits      | Per-resource audit, access that should vanish | Identical access for many resources, access granted in advance |

- Pre-authorize a user-assigned identity when the pipeline must not create role assignments: it then needs only Managed Identity Operator to attach it.
- A token is authentication only. The identity still needs an RBAC role (for example Storage Blob Data Reader) or a data-plane user. "Token then 403" = missing role assignment.
- Azure SQL: set a Microsoft Entra admin on the server, then `CREATE USER [name] FROM EXTERNAL PROVIDER` with a role such as db_datareader.
- Non-Arc on-premises servers use a certificate credential. GitHub Actions uses a federated credential.

📖 Full lesson: [SC-500 Microsoft Entra ID Access: PIM, Conditional Access, MFA, App Identity and Managed Identities](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-entra-id-pim-conditional-access-mfa/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

## 1.2 Secure secrets and keys by using Azure Key Vault

**Choosing the service**

| Option             | Keys                           | Tenancy                                       | Objects                     |
| ------------------ | ------------------------------ | --------------------------------------------- | --------------------------- |
| Key Vault Standard | Software                       | Multitenant                                   | Secrets, keys, certificates |
| Key Vault Premium  | HSM (FIPS 140-3 Level 3), BYOK | Multitenant, no customer security domain      | Secrets, keys, certificates |
| Managed HSM        | HSM                            | Single-tenant, customer holds security domain | Keys only                   |
| Azure Cloud HSM    | HSM cluster you operate        | Single-tenant IaaS                            | Not an Azure CMK store      |

- Single-tenant HSM keys **plus** connection strings = Managed HSM for keys + a Standard vault for secrets.
- Microsoft guidance: one vault per application per environment.

**Recovery settings**

- **Soft delete**: always on for new vaults, retention 7–90 days (default 90), **fixed at creation**. A soft-deleted vault reserves its name; recover it to redeploy.
- Recovery restores objects, versions and properties but **not** Azure RBAC role assignments or Event Grid subscriptions. Recreate them.
- **Purge protection**: blocks permanent deletion during retention. Can be enabled later, **never disabled**. Uses the same retention interval.
- Customer-managed key integrations (for example Azure Storage) require soft delete **and** purge protection.
- Azure Backup does not back up a vault as a resource.

**Vault access configuration switches**

- `enabledForDeployment` (VMs fetch certificates), `enabledForTemplateDeployment` (ARM reads secrets from parameter files), `enabledForDiskEncryption` (Azure Disk Encryption).
- Template deployment also needs `Microsoft.KeyVault/vaults/deploy/action` on the caller. A custom role with only that action keeps release engineers at least privilege.
- These are permissions, not network rules.

**Access: control plane vs data plane**

- Control plane = Azure Resource Manager (vault properties, network, permission model). Data plane = `<name>.vault.azure.net` (keys, secrets, certificates, recover/purge objects).
- **Key Vault Contributor** is control plane only. On an RBAC vault it cannot read secrets and cannot grant itself a role.
- Data-plane reads (SecretGet) appear only in the **AuditEvent** resource log via a diagnostic setting, never in the Activity log. There is no Event Grid event for a read.
- **Azure RBAC vs access policies**: under access policies, anyone with Contributor can add a policy for themselves and read secrets. RBAC closes that path. Switching to RBAC invalidates all access policies (assign roles first). From API version 2026-02-01, new vaults default to RBAC.

| Role                                     | Allows                                                   |
| ---------------------------------------- | -------------------------------------------------------- |
| Key Vault Secrets User                   | Read secret values only                                  |
| Key Vault Secrets Officer                | Any action on secrets                                    |
| Key Vault Reader                         | Metadata only, never values                              |
| Key Vault Crypto Service Encryption User | Key metadata + wrap/unwrap (CMK for Storage, SQL, disks) |
| Key Vault Crypto User / Crypto Officer   | Crypto operations / any key action                       |
| Key Vault Administrator                  | All data-plane actions, but cannot assign roles          |
| Key Vault Data Access Administrator      | Assign Key Vault data roles only                         |
| Key Vault Purge Operator                 | Purge soft-deleted vaults (blocked by purge protection)  |

- Delegate access management for one team's vault → Key Vault Data Access Administrator, not User Access Administrator.
- Scope at the vault by default. Single-secret scope only for a secret shared between apps.

**Network access**

- Public access: all networks / selected networks / disabled. The firewall filters the data plane only.
- IP rules: public IPv4 addresses and CIDR only. No private ranges, no service tags. On-premises behind NAT → add the NAT's public address.
- Virtual network rules need the `Microsoft.KeyVault` service endpoint on the subnet.
- The portal's object lists are data-plane calls from the admin's own IP, so they fail from a home IP that is not allowed.
- **Private endpoint** + public access disabled keeps clients off the public endpoint. Trusted services still pass unless the bypass is turned off or a Network Security Perimeter is in Secure by perimeter mode.
- DNS: the private zone must be **privatelink.vaultcore.azure.net**, linked to the client VNet. On-premises needs conditional forwarders to a resolver such as Azure DNS Private Resolver.
- **Trusted Microsoft services bypass**: covers listed services (ARM template deployment, Storage and other CMK services, Azure Disk Encryption, Azure Backup). Not Azure DevOps hosted agents, not your own app code. Bypassing the firewall is not authorization.

**Rotation and renewal**

- **Keys**: rotation policy with Rotate and Notify actions. Consumers need a **versionless** key URI. Imported HSM keys use Notify → KeyNearExpiry event → automation.
- **Secrets**: no rotation policy. Set an expiration date, subscribe to **SecretNearExpiry** in Event Grid, and have a function change the value at its source and store a new version.
- **Certificates**: AutoRenew only for integrated CAs (DigiCert, GlobalSign) or self-signed. Other CAs: create in the vault with issuer Unknown, send the CSR, then **Merge Signed Request**. The private key never leaves the vault. Use EmailContacts lifetime actions for reminders.

**Defender for Key Vault and secrets scanning**

- **Defender for Key Vault** alerts on unusual access (Tor exit node, unusual volume of reads, unusual apps). Response: confirm with the identity's owner, restrict the firewall, restrict permissions, rotate what was accessed.
- **Agentless secrets scanning**:

| Location                               | Plan                                         |
| -------------------------------------- | -------------------------------------------- |
| VM disks (Azure, EC2, GCP)             | Defender CSPM or Defender for Servers Plan 2 |
| ARM deployments, CloudFormation stacks | Defender CSPM only                           |
| Code repositories                      | Defender CSPM + DevOps connector             |

- Remediate a found secret by rotating it, storing it in Key Vault, reading it through a managed identity and removing the plaintext.

📖 Full lesson: [Secure Secrets and Keys with Azure Key Vault (SC-500)](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-azure-key-vault-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

## 1.3 Implement governance to enforce security and regulatory compliance

**Azure Policy effects**

| Effect            | What happens                                               |
| ----------------- | ---------------------------------------------------------- |
| disabled          | Rule off for this assignment                               |
| append            | Adds fields during the request                             |
| modify            | Adds/replaces/removes tags or properties; runs before deny |
| deny              | Fails the create/update with 403                           |
| audit             | Allows, marks non-compliant                                |
| auditIfNotExists  | Flags a missing related resource                           |
| deployIfNotExists | Deploys the missing related resource                       |
| denyAction        | Blocks DELETE calls                                        |

- **Deny vs modify**: both guarantee the end state. Deny fails the deployment; modify fixes the request so it succeeds. Existing templates must keep working → modify.
- **Deny vs denyAction**: deny never sees a DELETE. Use denyAction with `actionNames: delete`. Its resourceGroup cascade (Indexed mode only) also blocks deleting the containing resource group.
- **Remediation**: existing resources are only reported until a remediation task runs. Only **modify** and **deployIfNotExists** can remediate. The task runs as the **assignment's managed identity**, which needs the definition's `roleDefinitionIds`. The portal grants them automatically; Bicep/ARM/CLI/PowerShell do not.
- **Custom definitions**: properties enter rules through **aliases**. Mode **Indexed** skips resource groups and subscriptions, so tag rules for resource groups need mode **All** (type `Microsoft.Resources/subscriptions/resourceGroups`). For the IfNotExists effects, **existenceCondition** decides which related resource counts. Without it, any diagnostic setting passes.
- **Exclusion vs exemption**: exclusions (notScopes) remove a scope from evaluation entirely. Exemptions keep evaluating, show Exempt, can target single definitions, can expire, and are **Waiver** (accepted risk) or **Mitigated** (met another way).

**Defender for Cloud standards and recommendations**

- Each standard is an Azure Policy initiative. The **Microsoft cloud security benchmark (MCSB)** is assigned by default and drives secure score.
- Adding another standard needs a paid Defender plan other than Servers Plan 1 or APIs Plan 1 (for example Defender CSPM), plus Owner or Policy Contributor.
- Greyed-out controls are procedural ones with no automated assessment.
- Custom recommendations: **KQL-based** (current, Azure/AWS/GCP, needs Defender CSPM) vs **Azure Policy-based** (legacy, Azure only).

**Resource locks**

|                               | CanNotDelete | ReadOnly |
| ----------------------------- | ------------ | -------- |
| Update config                 | Allowed      | Blocked  |
| Delete                        | Blocked      | Blocked  |
| POST (e.g. list storage keys) | Allowed      | Blocked  |

- Locks apply to everyone, including Owners, and beat roles. They are inherited and act on the **control plane only**, so blob data is not protected.
- Creating locks needs `Microsoft.Authorization/locks/*` (Owner, User Access Administrator). Contributor and RBAC Administrator lack it.

**RBAC and custom roles**

- Assignment = principal + role + scope, inherited downward only.
- Owner manages and assigns; Contributor manages, cannot assign; User Access Administrator assigns everything; **Role Based Access Control Administrator** assigns with the fewest permissions.
- Delegate "assign only this role" → RBAC Administrator **plus a condition** limiting assignable roles.
- Read everything in one subscription → Reader at that subscription.
- Overprivileged access → Defender CSPM **permissions management (CIEM)**, which uses activity data across Azure, AWS and GCP. Narrow scope, pick the narrowest role, split out role-assignment rights, remove and verify.
- Azure custom roles: Actions/NotActions, DataActions/NotDataActions, AssignableScopes. **NotActions is not a deny**: another role can still grant the action. Root scope `/` is not allowed. Roles with DataActions cannot be assigned at management group scope. Writing a role needs `roleDefinitions/write` (Owner, User Access Administrator), which RBAC Administrator lacks.
- Entra custom roles need P1 or P2 and can be scoped to a single app registration.

**Backup protection**

| Feature                  | Guarantee                                                                            |
| ------------------------ | ------------------------------------------------------------------------------------ |
| Soft delete              | Deleted backup data recoverable; 14 days free, configurable 14–180; can be always-on |
| Immutable vault          | Recovery points cannot be deleted early; "Enabled and locked" is irreversible        |
| Multi-user authorization | Critical operations need permission on a Resource Guard owned by another team        |

- "Never deleted early, even by an Owner, can't be turned off" = immutable vault **enabled and locked**.
- For MUA approvals, grant **Backup MUA Operator** temporarily (ideally via PIM). Backup admins should hold no role on the guard.

**Infrastructure as code**

- **Microsoft Security DevOps** runs analyzers in GitHub Actions or Azure DevOps. Template Analyzer = ARM/Bicep only. Checkov = Terraform, Bicep, ARM, CloudFormation, Kubernetes, Helm, Dockerfiles. Terrascan = Terraform and more. Trivy = IaC and images.
- **Deployment stacks** deny settings (denyDelete, denyWriteAndDelete) create a deny assignment that even Owners cannot override. Excluded principals (the pipeline) still work. Store the stack at a parent scope.

📖 Full lesson: [SC-500 Azure Governance: Policy, Defender for Cloud Compliance, Locks, RBAC and Backup Security](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/sc-500-azure-governance-policy-rbac/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

[← Back to the study guide](../README.md)
