# Investigation Workflows and Security Context

## 1. Why Context Matters During Alert Investigation

A security alert rarely provides enough information to determine whether an activity is malicious or legitimate.

Consider an alert showing that an employee accessed a financial file server, downloaded a spreadsheet, and shared it with another employee.

The activity might be legitimate business work. However, it could also indicate unauthorized access or data exfiltration.

Before making a verdict, an analyst needs to understand:

- Who performed the activity?
- What is the user's job role and normal access?
- Which system was accessed?
- What is the system used for?
- Where is the system located?
- Is the communication between the involved systems expected?
- Does the observed activity match the organization's normal procedures?

This additional information is called **contextual enrichment**.

Enrichment means collecting relevant information about users, devices, IP addresses, applications, and network infrastructure to make security events easier to understand.

Without enrichment, an analyst sees isolated technical events. With enrichment, the analyst can understand the business and technical environment in which those events occurred.

## 2. Identity Inventory

An identity inventory is a centralized or distributed collection of information about identities within an organization.

An identity can represent a human user, a service account, or another account used by an application or system.

Identity information helps SOC analysts determine whether an account's activity is consistent with its assigned responsibilities and permissions.

### Information Stored in an Identity Inventory

A useful identity record may contain:

- Full name and username.
- Corporate email address.
- Department and job role.
- Office location or working region.
- Manager or responsible department.
- Account status.
- Assigned privileges and group memberships.
- Approved access to systems and applications.
- Whether the identity belongs to a person or a service.

For example, imagine an account named `G.Baker` accessing a financial file server.

An identity lookup reveals that the account belongs to the Chief Financial Officer and has authorized finance-related access.

This provides useful context, but it does not automatically prove that the activity is legitimate. An executive account can still be compromised.

The analyst must compare the identity information with the actual authentication events, device activity, access patterns, and surrounding evidence.

### Human Accounts and Service Accounts

Not every identity belongs to an employee.

**Human accounts** are assigned to people and are generally associated with departments, job responsibilities, and individual authentication activity.

**Service accounts** are used by applications, scheduled tasks, services, and automated processes.

For example, a backup application may use a service account to access file servers. An unexpected interactive login using that account could be suspicious because its normal purpose is automated activity.

Service accounts require special attention because they may have elevated permissions and are sometimes poorly monitored.

### Sources of Identity Information

Organizations commonly obtain identity information from several systems.

**Active Directory (AD):** An on-premises directory service that stores users, groups, computers, and other directory objects. SOC analysts may use it to investigate account status, group membership, and access-related information.

**Microsoft Entra ID:** Microsoft's cloud identity and access management service. It provides information about cloud identities, authentication, groups, applications, and sign-in activity.

**Single Sign-On (SSO) providers:** Services such as Okta and Google Workspace centralize authentication across multiple applications and can provide useful identity and sign-in context.

**Human Resources (HR) systems:** Platforms such as SAP or BambooHR may contain employee details, departments, job roles, managers, and employment status.

**Custom inventories:** Some organizations maintain internal databases, spreadsheets, or other records when automated integrations are unavailable.

A SOC analyst should use approved sources and understand that different systems may contain different versions of an identity record.

For example, an HR system may show an employee's new department while an older spreadsheet still contains their previous role.

Always consider data freshness and the system responsible for maintaining the record.

## 3. Asset Inventory

An asset inventory is a record of the organization's computing resources and their relevant properties.

In SOC investigations, the most useful assets commonly include workstations, servers, laptops, virtual machines, and network-connected devices.

Asset information helps analysts understand what a device does, who is responsible for it, and how important it is to the organization.

### Information Stored in an Asset Inventory

A useful asset record may contain:

- Hostname and asset identifier.
- IP address and network location.
- Operating system and version.
- Device owner or responsible department.
- System purpose and business function.
- Environment, such as production, testing, or development.
- Criticality and sensitivity.
- Installed security agents or management status.

Consider a server named `HQ-FINFS-02`.

An asset lookup might reveal that it is a Windows Server located in the corporate datacenter and used to store financial records.

This changes how an analyst should interpret suspicious access to that machine.

A connection to a public-facing web server may be expected from external networks. The same connection pattern to an internal financial file server may require much closer investigation.

### Asset Criticality

Not all devices have the same business importance.

A workstation used for general office tasks may have a different risk level from a domain controller, database server, or financial records server.

Asset criticality helps the SOC understand the potential impact of suspicious activity.

For example:

- A compromised employee workstation may expose one user's information.
- A compromised file server may expose sensitive organizational records.
- A compromised domain controller may allow an attacker to affect identities and systems across a domain.

This is why alert severity should be considered alongside the importance of the affected asset.

### Sources of Asset Information

**Active Directory:** Stores computer objects and directory-related information about domain-joined devices.

**SIEM platforms:** May contain hostnames, IP addresses, operating systems, and other information collected from log sources.

**EDR platforms:** Collect endpoint information such as device identifiers, operating systems, running processes, security-agent status, and endpoint activity.

**Mobile Device Management (MDM):** Platforms such as Microsoft Intune and Jamf manage organizational devices and provide inventory information.

**Configuration Management Databases (CMDBs):** Maintain structured information about IT assets, ownership, dependencies, and relationships between systems.

**Custom inventories:** Internal spreadsheets or databases may provide additional details when dedicated asset-management integrations are unavailable.

A SOC analyst should not assume that every inventory is complete or current. Devices may change IP addresses, ownership, operating systems, or network locations.

Validate important details against recent telemetry whenever possible.

## 4. Network Diagrams and Infrastructure Context

A network diagram is a visual representation of an organization's network infrastructure and the relationships between its components.

It can show:

- Network subnets and IP address ranges.
- Routers, switches, and firewalls.
- VPN gateways and remote-access connections.
- Servers and important network services.
- Office locations and datacenters.
- Connections between internal and external networks.
- Network segmentation and security boundaries.

Network diagrams help SOC analysts understand where an IP address belongs and why one system might communicate with another.

### Understanding Subnets

A subnet is a logical division of an IP network.

For example:

`172.16.15.0/24`

This represents a network containing IPv4 addresses within the `172.16.15.x` range, with the network and broadcast addresses reserved in the traditional subnet model.

Another example:

`172.16.23.0/24`

This is a different subnet.

The distinction matters because systems in different subnets may be separated by routing rules, firewall policies, or other security controls.

When an internal host scans multiple subnets, the analyst should identify which network the host belongs to and whether it is authorized to communicate with the destination networks.

### Understanding Network Segmentation

Network segmentation separates an organization's infrastructure into different network areas.

For example, an organization might separate:

- Office workstations.
- Financial databases.
- Production servers.
- VPN-connected devices.
- Public-facing services.
- Management infrastructure.

Segmentation limits unnecessary communication between systems and can reduce the impact of a compromised device.

A firewall may allow office workstations to access a particular business application while blocking direct access to sensitive database systems.

If a compromised workstation attempts to scan the database subnet, firewall logs may show blocked connections.

The blocked attempts are still important evidence. They may indicate attempted lateral movement even when the attacker cannot reach the target systems.

## 5. Investigating Network Activity Using a Diagram

Consider this example investigation:

An external IP address repeatedly connects to a corporate firewall over TCP port `10443`.

The firewall records a translation from the external connection to an internal VPN address. The internal address then scans two corporate subnets.

The analyst must understand what the IP addresses represent and how the network is organized.

### Step 1: Identify the External Connection

Start by examining the firewall logs.

Identify:

- Source IP address.
- Destination IP address.
- Destination port.
- Protocol.
- Connection timestamps.
- Connection result.
- Any associated authentication events.

TCP port `10443` is not automatically a VPN service. Port numbers alone do not prove which application is running.

Use the network documentation, firewall configuration, and service inventory to determine what is listening on that port.

### Step 2: Understand Address Translation

Firewalls frequently perform Network Address Translation (NAT).

NAT changes IP address information as network traffic passes through a device.

For example, a VPN gateway may receive an external connection and assign an internal VPN address to the authenticated client.

The analyst may therefore see different IP addresses representing different stages of the same connection.

Correlate firewall records using timestamps, connection identifiers, translation details, and relevant session information.

Do not assume that two different IP addresses represent two different devices.

### Step 3: Identify the Internal Subnet

Once the internal address is identified, compare it with the organization's network diagram and IP address plan.

Determine:

- Which subnet contains the address?
- Is it part of a VPN address pool?
- Is it assigned to a workstation or another device?
- Which firewall rules apply to that network?
- Which other subnets can it normally access?

This helps establish whether the observed connections are consistent with the expected network design.

### Step 4: Investigate the Scanning Activity

Suppose the internal address scans the financial database subnet and later scans the office subnet.

This pattern may indicate reconnaissance or attempted lateral movement.

The analyst should investigate:

- Whether the source address belongs to an authenticated VPN session.
- Whether the scanning activity is associated with a known user or device.
- Whether the source is authorized to perform network scanning.
- Which destination addresses and ports were targeted.
- Whether firewall rules blocked or permitted the traffic.
- Whether successful connections occurred.
- Whether related authentication or endpoint alerts exist.

A failed scan is not proof that an attack was unsuccessful overall. The attacker may still have discovered useful information or found another route.

### Step 5: Reconstruct the Activity

Combine identity records, asset information, firewall logs, VPN authentication records, and the network diagram.

The goal is to reconstruct a timeline showing the external connection, the internal address assignment, and the subsequent network activity.

This provides a more meaningful investigation than examining individual firewall events without context.

## 6. SOC Investigation Workbooks

A SOC investigation workbook is a structured guide that defines the steps an analyst should follow when investigating a particular type of alert.

Workbooks help analysts perform investigations consistently and reduce the risk of skipping important checks.

They are especially useful for L1 analysts because they provide a repeatable process for common security scenarios.

A workbook may contain:

- The alert or detection it applies to.
- Investigation objectives.
- Required data sources.
- Enrichment steps.
- Investigation questions.
- Decision points.
- Escalation conditions.
- Recommended response actions.
- Links to internal documentation and tools.

For example, an unusual-login workbook may guide an analyst through identity verification, IP reputation checks, authentication history, and investigation of activity before and after the login.

### Workbook, Playbook, Runbook, and SOAR

These terms are related, but organizations may use them differently.

**Workbook:** A structured investigation guide that helps analysts understand what to check and how to reach a decision.

**Playbook:** A defined sequence of investigation or response activities. It may be followed manually or implemented through automation.

**Runbook:** Operational instructions for performing a specific task or procedure, often with detailed technical steps.

**SOAR playbook:** An automated workflow executed by a Security Orchestration, Automation, and Response platform. It can retrieve information, enrich alerts, create cases, and perform approved response actions.

The terminology is not completely standardized. Always understand how your organization uses these terms.

A human-readable workbook does not automatically execute actions. A SOAR playbook can automate parts of the same process.

## 7. Structuring an Investigation Workbook

A useful investigation workbook divides a complex investigation into smaller logical stages.

A common structure contains three major stages:

### Stage 1: Enrichment

Collect information that helps explain the alert.

For an unusual-login alert, enrichment may include:

- Looking up the affected user in identity inventory.
- Checking the user's department and normal working region.
- Checking whether the account is active.
- Identifying the source IP address.
- Reviewing IP reputation and threat intelligence.
- Identifying the device involved in the authentication.

The objective is to understand who and what is involved before drawing conclusions.

### Stage 2: Investigation

Use the enriched information and security telemetry to determine whether the activity is expected.

For example:

- Review recent authentication events.
- Compare the login with the user's historical behavior.
- Check for impossible travel or unusual location changes.
- Investigate failed logins before a successful authentication.
- Examine MFA results and authentication methods.
- Look for suspicious activity after the login.
- Check whether the device has generated related endpoint alerts.

The analyst should collect enough evidence to support a classification.

An unfamiliar login location alone does not prove compromise. A legitimate employee may be travelling or using a corporate VPN.

### Stage 3: Escalation and Communication

Once the investigation reaches a decision point, the analyst follows the appropriate procedure.

Possible outcomes include:

- Close the alert when evidence supports a legitimate explanation and policy allows closure.
- Request additional information from the user or relevant system owner through approved channels.
- Escalate suspicious or inconclusive activity to L2.
- Follow an approved response procedure when a confirmed incident requires action.

The workbook should clearly explain when an analyst can close an alert and when senior approval or further investigation is required.

## 8. Turning an Investigation Into a Repeatable Workflow

A good workbook is built around investigation decisions rather than simply presenting a long list of tools.

For example, an unusual-login workflow might look like this:

1. Receive an unusual-login alert.
2. Identify the account, source IP, destination application, and timestamp.
3. Look up the account in identity inventory.
4. Identify the device and its owner using asset inventory.
5. Check the source IP and authentication context.
6. Review previous and subsequent login events.
7. Investigate related endpoint or network activity.
8. Decide whether the evidence supports legitimate activity, suspicious activity, or an inconclusive result.
9. Close, request clarification, or escalate according to policy.
10. Document the findings and final decision.

Each stage should produce useful information for the next stage.

This makes the investigation easier to repeat and allows another analyst to understand exactly what was checked.

## 9. Practical Example: Unusual Login Investigation

Imagine a SIEM generates an alert because an employee account logs in from an unfamiliar geographic location.

The L1 analyst begins with the alert details.

**Identity enrichment:** The analyst looks up the account and discovers that it belongs to an employee in the finance department. The identity record provides the employee's role, department, and approved access.

**Asset enrichment:** The analyst identifies the device involved in the authentication and checks whether it is a registered corporate endpoint.

**Network enrichment:** The source IP is investigated to understand whether it belongs to a known VPN provider, corporate network, hosting provider, or suspicious source.

**Authentication investigation:** The analyst reviews the authentication history, including failed attempts, successful logins, MFA results, and unusual sign-in patterns.

**Post-login investigation:** The analyst checks whether the account accessed unusual applications, downloaded sensitive files, or performed unexpected administrative actions.

The analyst then evaluates all the available evidence.

If the activity is supported by legitimate travel and expected device usage, the alert may be closed according to policy.

If the login is associated with suspicious authentication behavior or unexpected access to sensitive resources, the case should be escalated.

The important point is that no single lookup provides the final answer. The analyst combines multiple sources to build a reliable conclusion.

## 10. Data Quality and Lookup Limitations

Inventory systems and investigation tools are useful, but their information is not always accurate or complete.

Common limitations include:

**Outdated records:** An employee may have changed departments, but the identity inventory has not been updated.

**Dynamic IP addresses:** A device may receive a different IP address through DHCP or a VPN connection.

**Incomplete asset registration:** A device may exist on the network without appearing in the official inventory.

**Missing telemetry:** An endpoint agent may be offline or a log source may not be forwarding events.

**Incorrect ownership:** A server may still show an old owner after an organizational change.

**Conflicting information:** Different systems may contain different values for the same user or device.

When information conflicts, identify the source and timestamp of each record. Use the most authoritative and current source available, and document unresolved uncertainty.

An unsuccessful lookup does not prove that an account, device, or activity is malicious. It means the analyst needs additional evidence.

## 11. Practical Tools and Lookup Examples

The following examples demonstrate common ways administrators and SOC teams retrieve identity and asset information. Actual access depends on organizational permissions and available integrations.

### Active Directory PowerShell

Look up a user:

```powershell
Get-ADUser -Identity "gbaker" -Properties *
```

Look up a computer:

```powershell
Get-ADComputer -Identity "HQ-FINFS-02" -Properties *
```

Check group membership:

```powershell
Get-ADPrincipalGroupMembership -Identity "gbaker"
```

These commands require the Active Directory PowerShell module and appropriate permissions.

### Windows Device Information

Display hostname:

```cmd
hostname
```

Display network configuration:

```cmd
ipconfig /all
```

Display active network connections:

```cmd
netstat -ano
```

These commands provide local system and network context. They do not replace an organization's central asset inventory.

### SIEM Investigation

A SIEM can be used to correlate authentication, firewall, DNS, and endpoint events.

A simplified Splunk search for authentication activity might look like:

```spl
index=windows EventCode=4624 OR EventCode=4625
| table _time host user src_ip EventCode
| sort _time
```

This example searches for Windows successful and failed logon events. Field names and event collection depend on the organization's logging configuration.

### Network Lookup

Useful tools include:

- `nslookup` for DNS lookups.
- `dig` for DNS queries.
- `whois` for registration information where available.
- SIEM searches for firewall and VPN events.
- Approved threat intelligence services for IP and domain reputation.
- Network diagrams and IP address management (IPAM) systems for subnet context.

A reputation lookup is only one source of evidence. An IP address with no threat intelligence record is not automatically safe.

## 12. Core Principles for SOC Analysts

- Enrich alerts before making a final decision.
- Use identity inventory to understand accounts and their responsibilities.
- Use asset inventory to understand devices, ownership, and business importance.
- Use network diagrams to understand subnets, routing, and security boundaries.
- Correlate records using timestamps, identifiers, and relevant session information.
- Treat inventory information as supporting evidence, not absolute proof.
- Follow approved investigation workbooks and escalation procedures.
- Record missing information and uncertainty.
- Never assume that blocked network activity means there is no security risk.
- Use automation to improve consistency, but understand what the automated steps actually do.

## 13. Key Takeaway

Effective SOC investigation requires more than reading an alert.

Identity inventory explains who is involved. Asset inventory explains which systems are involved and why they matter. Network diagrams explain how systems communicate. Investigation workbooks organize these sources into a repeatable process.

Together, these resources help L1 analysts move from isolated security events to evidence-based investigation decisions.

The objective is not simply to complete a checklist. It is to understand the environment, gather relevant evidence, recognize uncertainty, and make a defensible decision.
