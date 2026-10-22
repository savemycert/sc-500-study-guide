# Domain 2: Secure storage, databases, and networking (28%)

The heaviest domain on SC-500 (Microsoft weights it 25–30%). Storage and Azure SQL questions ask which account or server setting, rule or role fits. The networking topic has nine skills in the official outline: NSGs, Virtual Network Manager, Virtual WAN, VPN, Entra Private Access, Private Link and Azure Firewall. Many items describe a symptom ("traffic still allowed", "clients still resolve the public IP") and ask for the fix.

## 2.1 Implement security for storage accounts

**Account-level hardening**

| Setting                          | Controls                                                | Does not                              |
| -------------------------------- | ------------------------------------------------------- | ------------------------------------- |
| Secure transfer required         | Refuses plain HTTP and unencrypted SMB (on by default)  | Encrypt at rest or pick a TLS version |
| Minimum TLS version              | Rejects older TLS (1.2 recommended; 1.0/1.1 retired)    | Stop plain HTTP on its own            |
| Allow Blob anonymous access      | Disabled = every container's anonymous level is ignored | Affect authorized callers             |
| Allow cross-tenant replication   | Object replication across Entra tenants                 | Govern copy operations in general     |
| Allow storage account key access | Shared Key (and key-signed SAS)                         | Stop Entra or user delegation SAS     |

- Close anonymous access once at the account, not container by container.
- Enforce at scale with Azure Policy at a management group: **Deny** fails the deployment, **Audit** reports, **Modify** silently fixes.
- Cross-tenant replication: off by default for accounts created on or after 15 December 2023. Delete any cross-tenant replication policy before setting it to false.

**Disallowing Shared Key**

- Breaks service SAS, account SAS, key-based connection strings and default portal access to Azure Files for users without Files data roles.
- Keeps working: Entra ID callers with data roles, and user delegation SAS.
- Measure first: Transactions metric split by Authentication (aggregate), then resource logs in Log Analytics (who exactly).
- **Conditional Access only protects a storage account once Shared Key is disallowed**, because key-signed requests carry no Entra token.
- Key expiration policy = rotation reminder for account keys (needs keyCreationTime; regenerate both keys once on older accounts).

**Encryption at rest**

- Default: 256-bit AES with Microsoft-managed keys.
- **Customer-managed keys**: vault needs soft delete **and** purge protection. The account's managed identity needs **Key Vault Crypto Service Encryption User** scoped to the key.
- **Versionless** key URI: storage adopts new versions daily; wait 24 hours before disabling the old one. **Versioned** URI stays pinned.
- Disabling the key fails every data operation with 403 for every caller, an emergency lock beneath all auth methods. Re-enable to restore with no data loss.
- **Infrastructure encryption** adds a second layer; only at account creation.
- **Encryption scopes** give different keys to different containers/blobs in one account. A container's default scope (can prohibit overrides) is set only at container creation.

**Protecting blob data**

| Policy                         | Use                            | Behaviour                                   |
| ------------------------------ | ------------------------------ | ------------------------------------------- |
| Time-based retention, unlocked | Testing                        | Can be shortened or deleted                 |
| Time-based retention, locked   | Regulation (e.g. SEC 17a-4(f)) | Can be extended, never shortened or deleted |
| Legal hold                     | Unknown period                 | Stays until cleared; needs a tag            |

- Append workloads under retention need `allowProtectedAppendWrites` (choose before locking).
- Resource locks protect the account resource, not blob data.
- **Point-in-time restore** needs blob soft delete, versioning and change feed; window shorter than soft-delete retention; block blobs in GPv2 without hierarchical namespace. It cannot restore a deleted container: use **container soft delete** for that. Incompatible with version-level immutability.

**Storage firewall**

| Rule                       | Identifies                                       | Key limits                                                               |
| -------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------ |
| Virtual network rule       | Subnet with `Microsoft.Storage` service endpoint | Tied to the subnet resource                                              |
| IP rule                    | Public IPv4                                      | No private ranges, no /31 or /32; no effect on same-region Azure traffic |
| Resource instance rule     | One Azure resource instance                      | Still needs a data role                                                  |
| Trusted services exception | Listed Azure services                            | Not your own workloads                                                   |

- Behind NAT → IP rule for the NAT public address. Same-region VMs/App Service → virtual network rule.
- Switching from selected networks to **Disabled** keeps resource instance rules and exceptions in effect until you remove them.

**Defender for Storage**

- Enable at **subscription** level (covers future accounts, with per-account exclusions) or per account. Resource groups are not a scope.
- At scale: "Configure Microsoft Defender for Storage to be enabled" (DeployIfNotExists, full plan) + remediation task for existing subscriptions. The "basic" variant is activity monitoring only.
- Activity monitoring needs no diagnostic settings. Sensitive data threat detection is included. Malware scanning is billed per GB with a monthly cap.
- **Malware scanning**: on upload or on demand. Block blobs up to 50 GB. No append or page blobs; on-upload does not cover Azure Files. Server-side encryption is fine; client-side encrypted content cannot be meaningfully scanned.

| Result channel  | Gives                                      |
| --------------- | ------------------------------------------ |
| Blob index tags | Verdict on the blob (not tamper-resistant) |
| Security alerts | Malicious results only                     |
| Event Grid      | Every result, for automation               |
| Log Analytics   | Audit and reporting                        |

- Built-in automated remediation **soft-deletes** malicious blobs.

**Access**

- Data access = Storage * Data roles. Control-plane roles with `listKeys` (Contributor, Owner, Storage Account Contributor, Reader and Data Access, Key Operator) lead to keys and therefore data while Shared Key is allowed.
- **ABAC conditions** on a data role (blob index tag, container, path) narrow access below container scope.

| SAS             | Signed with       | Revoke by                                           |
| --------------- | ----------------- | --------------------------------------------------- |
| User delegation | Key from Entra ID | Revoke user delegation keys or remove the role      |
| Service         | Account key       | Edit/delete stored access policy, or regenerate key |
| Account         | Account key       | Regenerate key                                      |

- **Stored access policies**: service SAS only, up to five per container/queue/table/share, about 30 seconds to apply. Don't reuse a deleted policy's identifier.
- **SAS expiration policy**: action is Log by default, set Block to reject. Block is not supported for service SAS tied to a stored access policy.
- **Azure Files**: share-level RBAC (SMB Share Reader / Contributor / **Elevated Contributor** to change ACLs) then Windows ACLs; the more restrictive wins.

📖 Full lesson: [SC-500 Azure Storage Account Security: Firewall, Defender for Storage, Encryption, SAS and Access](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-storage-account-security/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

## 2.2 Implement security for databases

**Network access to the logical server**

| Rule                   | Scope                                           | Managed by                                      |
| ---------------------- | ----------------------------------------------- | ----------------------------------------------- |
| Server-level IP rule   | Every database on the server (stored in master) | Portal, CLI, PowerShell, `sp_set_firewall_rule` |
| Database-level IP rule | One database (travels with geo-replicas)        | T-SQL only: `sp_set_database_firewall_rule`     |
| Virtual network rule   | Every database; Azure subnets                   | Needs `Microsoft.Sql` service endpoint          |

- One external range to one database out of many → database-level rule.
- Changes can take about five minutes. `DBCC FLUSHAUTHCACHE` applies immediately, per database.
- **Allow Azure services** (`AllowAllWindowsAzureIps`, 0.0.0.0) admits any Azure resource in any tenant. Replace with a virtual network rule or private endpoint, **then turn it off**.

**Public network access and TLS**

- **Selected networks**: rules decide. **Disable**: only private endpoints work; public connections fail (error 47073) and firewall rules cannot be changed (error 42101).
- To add a temporary IP rule while disabled, switch back to Selected networks first.
- Connection policy (Default/Redirect/Proxy) only routes traffic; it grants nothing.
- Minimum TLS is server-wide, 1.2 or 1.3 in practice, and cannot return to "no minimum". Find affected clients with connection metrics split by TLS version or `client_tls_version_name` in audit records.

**Microsoft Entra-only authentication**

- Prerequisite: a **Microsoft Entra admin** on the server.
- SQL logins remain but cannot connect, private endpoint included.
- Enforce at scale with the built-in Azure Policy definitions at a management group.

| Role                   | Toggle Entra-only | Set Entra admin |
| ---------------------- | ----------------- | --------------- |
| SQL Security Manager   | Yes               | No              |
| SQL Server Contributor | No                | Yes             |

**TDE with a customer-managed key**

- Vault needs soft delete and purge protection. The server's managed identity needs get, wrapKey, unwrapKey (RBAC: Key Vault Crypto Service Encryption User). Firewalled vault → trusted services exception.
- Revoked key → databases inaccessible within minutes. Restored within about 30 minutes heals automatically; after that, **Revalidate key**.
- Rotation = Key Vault rotation policy **plus** automatic key rotation on the server (switches within about 24 hours). Only the DEK is re-wrapped.

**Auditing Azure SQL Database**

- Server-level policy covers all current and future databases (recommended). Database-level policy runs **alongside**, not instead; use it only for a different destination, retention or event set.
- Exception: busy OLTP estates auditing to storage may turn server auditing off and audit per database for separate folders.
- Destinations: Storage (.xel, retention days, 0 = unlimited), Log Analytics, Event Hubs. Retention changes are not retroactive.
- A deleted `SQLSecurityAuditEvents` diagnostic setting fails silently: alert on its deletion.
- Firewalled storage target: GPv2, trusted Microsoft services on, server managed identity, **Storage Blob Data Contributor**.
- Immutable target: protected append writes on, storage retention shorter than audit retention, audit retention not 0.

**Auditing SQL Managed Instance**

- T-SQL: `CREATE SERVER AUDIT ... TO URL` (SAS credential) or `TO EXTERNAL_MONITOR` (diagnostic setting), then audit specifications, then `ALTER SERVER AUDIT ... WITH (STATE = ON)`. The audit is created off.
- One table's reads → database audit specification with `SELECT ON dbo.Table BY public`.
- **Microsoft support operations**: SQL Database has a separate toggle with its own destination. Managed Instance needs a separate audit with `OPERATOR_AUDIT = ON` plus the DevOps operations Audit Logs diagnostic category.
- Customer Lockbox approves support access; it does not audit it.

**Defender for Databases**

| Offering                | Protects                                                    |
| ----------------------- | ----------------------------------------------------------- |
| Azure SQL Databases     | SQL Database, Managed Instance, Synapse dedicated SQL pools |
| SQL Servers on Machines | SQL Server on Azure VMs, Arc, on-premises                   |
| Open-Source Relational  | PostgreSQL / MySQL flexible server, Amazon RDS              |
| Azure Cosmos DB         | NoSQL API only                                              |

- Only some servers → enable Defender for SQL per server. Team scope → SQL Security Manager on those servers.
- Alerts: "possible vulnerability to SQL injection" (faulty statement, coding weakness) vs "potential SQL injection" (active exploitation).
- Failed Entra sign-ins are in Entra sign-in logs, not SQL audit.
- Email notifications: owners only, high severity by default. Add recipients and lower the minimum severity in environment settings.
- **Vulnerability assessment**: express (default, no storage account, baselines apply immediately, no built-in scheduled email) vs classic (your storage account, baselines after rescan, recurring scan emails). Security Reader is the read-only viewer.

📖 Full lesson: [SC-500 Database Security: Azure SQL Hardening, Auditing and Defender for Databases](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-sql-security-auditing-defender-for-databases/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

## 2.3 Implement security for Azure network services

**NSGs and ASGs**

- Stateful. Priority 100–4096, lowest first, **first match wins**. An exception must sit at a lower number than the broad rule.
- Default inbound: AllowVnetInBound (65000, includes peered and gateway-connected ranges), AllowAzureLoadBalancerInBound (65001), DenyAllInBound (65500).
- A custom deny-all also blocks load balancer probes. Re-allow the AzureLoadBalancer tag above it.
- Subnet NSG and NIC NSG must **both** allow a flow.
- **ASGs** group NICs as rule sources/destinations, but only within one VNet. Across a peering, use the remote prefix.

**Azure Virtual Network Manager**

| Admin rule   | Effect                | NSG can change it? |
| ------------ | --------------------- | ------------------ |
| Deny         | Dropped               | No                 |
| Allow        | Passed to NSGs        | Yes (NSG can deny) |
| Always Allow | Allowed, NSGs skipped | No                 |

- Admin rules run before NSGs, lowest priority number first.
- Network groups: static or dynamic (Azure Policy condition, so new VNets join automatically).
- **Nothing applies until you deploy** to the region. One security admin configuration per region per manager: put several teams' rules into one configuration as separate collections.

**Virtual WAN**

- Azure Firewall in the hub plus **routing intent**: Internet Traffic (advertises 0.0.0.0/0) and Private Traffic (VNet and branch flows).
- Inter-hub inspection needs routing intent on every hub; remove old custom route tables.
- Internet egress is hub-local. Per connection, turn off Propagate default route to exempt one VNet.

**VPN**

| P2S auth           | Notes                                                                |
| ------------------ | -------------------------------------------------------------------- |
| Microsoft Entra ID | Conditional Access + MFA; OpenVPN only; route-based; not Basic SKU   |
| Certificate        | Revoke one user by thumbprint; disabling the Entra user does nothing |
| RADIUS             | MFA via NPS extension; no Conditional Access                         |

- S2S compliance crypto → custom IPsec/IKE policy **on the connection**. Policy-based branch device → custom policy + policy-based traffic selectors.

**Microsoft Entra Private Access**

- Global Secure Access client + private network connector (outbound only, on Windows Server) + Private Access forwarding profile assigned to users.
- **Quick Access**: broad segments, one Conditional Access set. **Per-app** enterprise apps: Conditional Access per app. A more specific per-app segment wins for overlapping traffic.
- Private DNS on Quick Access resolves internal suffixes through the connectors.
- Application proxy is HTTP/HTTPS; Private Access handles any TCP/UDP (SMB, RDP, SSH).

**Private endpoints and Private Link**

|                                | Private endpoint            | Service endpoint          |
| ------------------------------ | --------------------------- | ------------------------- |
| Address                        | Private IP in your VNet     | Service's public endpoint |
| Scope                          | One resource / sub-resource | Whole service type        |
| On-premises / peered reachable | Yes                         | No                        |
| Public access disabled         | Works                       | Doesn't                   |

- One private endpoint per storage sub-resource (blob, file, queue, table, dfs, web).
- DNS: create the `privatelink.*` zone (e.g. privatelink.blob.core.windows.net) and link it. On-premises → Azure DNS Private Resolver **inbound** endpoint + conditional forwarder for the public zone.
- **Private endpoint network policies** are off by default: enable them for NSGs and/or route tables on the endpoint subnet. A UDR to force traffic via a firewall must be as specific as or more specific than the VNet space; 0.0.0.0/0 loses.
- **Private Link service**: behind an internal Standard Load Balancer; consumer traffic is SNATed. Visibility (who can request) is separate from auto-approval. **TCP Proxy v2** passes the consumer source IP and LinkID.

**Azure Firewall**

|                                | Basic      | Standard   | Premium    |
| ------------------------------ | ---------- | ---------- | ---------- |
| Threat intel                   | Alert only | Alert/deny | Alert/deny |
| DNS proxy, FQDN network rules  | No         | Yes        | Yes        |
| TLS inspection, IDPS, URL path | No         | No         | Yes        |

- Order: threat intel, then **DNAT → network → application**. A matching network rule is terminating, so a broad TCP 443 network rule bypasses application rules.
- Parent policy rule collection groups beat the child's.
- FQDNs in network rules need DNS proxy plus VNet DNS pointing at the firewall.
- TLS inspection: intermediate CA as password-less PFX in Key Vault, user-assigned identity with Get/List on secrets.
- Inbound web attacks → Application Gateway WAF, not firewall IDPS.

**Network Watcher**

| Tool                              | Answers                                                      |
| --------------------------------- | ------------------------------------------------------------ |
| IP flow verify                    | One TCP/UDP flow's verdict and rule (NSG + AVNM admin rules) |
| NSG diagnostics                   | Same, plus ICMP and scale sets                               |
| Effective security rules          | Whole merged rule set on a NIC                               |
| Next hop                          | Which route won                                              |
| Connection troubleshoot / monitor | Reachability now / over time                                 |

- Route selection: longest prefix; ties go UDR > BGP > system.

📖 Full lesson: [SC-500 Network Security: NSGs, Virtual Network Manager, VPN, Private Link and Azure Firewall](https://www.savemycert.com/revision/cloud-ai-security-engineer-associate/azure-network-security-nsg-firewall-private-link/?utm_source=github&utm_medium=readme&utm_campaign=sc-500-study-guide)

[← Back to the study guide](../README.md)
