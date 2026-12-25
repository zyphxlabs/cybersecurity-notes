# Systems as Attack Vectors

## 1. Understanding Systems as Attack Surfaces

A system is any computing environment that processes, stores, or provides access to digital information and services.

Examples include:
- Workstations and laptops.
- Physical and virtual servers.
- Databases and mail servers.
- Cloud platforms and services.
- Network devices and industrial control systems.
- Web applications and their supporting infrastructure.

Every system represents a potential attack surface. Its software, hardware, network connections, user accounts, and configurations can introduce security weaknesses.

The value of compromising a system depends on what it contains and what it can access. Compromising an ordinary workstation might expose one employee's information, while compromising a central identity server could provide access to a large part of an organization.

**The attacker's objective:** Gain unauthorized access to a system and use that access to achieve a goal, such as data theft, financial fraud, espionage, disruption, or ransomware deployment.

## 2. How Systems Become Compromised

Attackers do not always need sophisticated exploits to compromise infrastructure. Sometimes an employee introduces malware, an administrator leaves a database exposed, or an attacker exploits an unpatched software vulnerability.

### Human-Initiated System Compromise

A system can become compromised through actions performed by its legitimate users.

Consider an employee who downloads pirated software from an untrusted website. The installer contains a malicious payload. Once executed, the malware runs under the employee's account and may attempt to steal credentials, establish persistence, or communicate with an attacker-controlled server.

Other examples include:
- Reusing passwords exposed in previous data breaches.
- Connecting unknown USB devices.
- Installing unauthorized applications.
- Running malicious scripts or attachments.
- Using compromised credentials to access corporate systems.

From a SOC perspective, the important distinction is that the initial activity may look like normal user behavior. Endpoint telemetry, authentication logs, and network connections help establish whether the activity is malicious.

### Software Vulnerabilities

Software vulnerabilities are weaknesses in an application's code or design that can be exploited to compromise its security.

For example, imagine a company operating an outdated web server. A vulnerability in its software allows an unauthenticated attacker to execute commands remotely. If successfully exploited, the attacker may gain control of the server without needing an employee to interact with anything.

Common vulnerability impacts include:

- **Remote Code Execution (RCE):** An attacker executes commands or code on a remote system.
- **Privilege Escalation:** An attacker obtains permissions beyond their existing access.
- **Information Disclosure:** Sensitive information becomes accessible to unauthorized parties.
- **Denial of Service (DoS):** A system becomes unavailable or unreliable.
- **Authentication Bypass:** An attacker accesses resources without completing the required authentication process.

### Understanding CVEs

A Common Vulnerabilities and Exposures (CVE) identifier is a standardized reference assigned to a publicly identified cybersecurity vulnerability.

For example, security teams use CVE identifiers to discuss, track, and investigate specific vulnerabilities across products and vendors.

A CVE record helps analysts identify the affected software and understand the associated security issue.

Related concepts:

- **CVE:** Identifies a specific publicly documented vulnerability.
- **CVSS:** Provides a standardized severity score for assessing vulnerability characteristics and potential impact.
- **CISA KEV:** A catalog of vulnerabilities known to have been exploited in real-world attacks.
- **CWE:** Classifies common categories of software weaknesses.

A high CVSS score does not automatically mean an organization is under attack. Analysts must consider whether the affected software is present, exposed, exploitable, and relevant to the organization's environment.

### Zero-Day Vulnerabilities

A zero-day vulnerability is a software weakness for which a security fix is not yet available at the time it is being exploited or disclosed.

The problem is that defenders may have no official patch available when exploitation begins.

For example, an attacker discovers a vulnerability in a widely deployed application and starts exploiting it before the vendor releases a security update.

During this period, defenders must rely on other protective measures, monitor for exploitation indicators, and prepare to apply the vendor's fix when available.

A zero-day vulnerability is not necessarily an unknown CVE forever. Once publicly documented, it may receive a CVE identifier.

## 3. Supply Chain Attacks

Modern organizations depend on software created by many different vendors and developers. Applications also rely on external libraries, frameworks, plugins, and update services.

This creates a supply chain: the network of third parties and components involved in developing and delivering software.

A supply chain attack occurs when an attacker compromises a trusted supplier, software component, development environment, or distribution mechanism to reach downstream victims.

**Example:**

Imagine an organization installs a legitimate software update from a trusted vendor. However, the vendor's software distribution process has been compromised, and the update contains malicious code.

The organization installs the update because it trusts the vendor. The malicious code then executes inside its environment.

This makes supply chain attacks particularly dangerous: the initial software may appear legitimate, and traditional trust relationships can help malicious components bypass normal security expectations.

Important examples include:
- SolarWinds software supply chain compromise.
- 3CX software supply chain compromise.

As a SOC analyst, investigate unexpected software behavior, suspicious update activity, unusual child processes, and unexpected outbound connections associated with trusted applications.

## 4. Misconfigurations

Not every security weakness comes from a software bug. Sometimes the software works exactly as designed, but administrators configure it insecurely.

A misconfiguration is an incorrect or insecure system setting that introduces unnecessary exposure or weakens security controls.

Consider a database containing customer records. An administrator configures it with a weak password and allows unrestricted internet access.

An attacker discovers the exposed database, guesses or obtains the credentials, and accesses sensitive information.

The database software might contain no vulnerability at all. The compromise happens because the environment was configured insecurely.

Common examples include:

- Default or weak passwords.
- Internet-exposed databases and administrative interfaces.
- Excessive user permissions.
- Publicly accessible cloud storage.
- Unnecessary open network ports.
- Disabled logging or security monitoring.
- Insecure firewall rules.
- Unnecessary services running on servers.

### Misconfiguration vs. Vulnerability

These are related but different problems.

A vulnerability is a weakness in software or system design. A misconfiguration is an insecure setting introduced when deploying or managing a system.

For example:

- An outdated web server containing an exploitable RCE flaw represents a vulnerability.
- A database unintentionally exposed to the public internet represents a misconfiguration.
- An exposed database running vulnerable software can have both problems simultaneously.

## 5. Responding to System Weaknesses

The appropriate response depends on the type of weakness.

### Vulnerability Remediation

When a software vulnerability is identified, the normal long-term solution is to apply a security patch released by the vendor.

Patch management is the process of identifying affected systems, assessing update requirements, testing patches, deploying them, and verifying successful installation.

However, patching cannot always happen immediately. Critical production systems may require testing and scheduled maintenance.

When immediate patching is impossible, temporary protections can reduce exposure:

- Restrict access to trusted IP addresses.
- Disable vulnerable services or features where feasible.
- Apply vendor-recommended workarounds.
- Use firewall, IPS, or WAF rules to block known attack patterns.
- Increase monitoring for exploitation attempts.

A compensating control reduces risk while the permanent fix is unavailable.

### Misconfiguration Remediation

Misconfigurations generally require correcting the affected settings rather than updating the software.

For example, an exposed database should have unnecessary public access removed, appropriate authentication enforced, and permissions restricted.

Organizations can identify these weaknesses through:

**Vulnerability Scanning:** Automated tools identify known vulnerabilities, outdated software, and certain insecure configurations.

**Penetration Testing:** Authorized security professionals simulate attacks to determine whether weaknesses can be exploited and what impact they could have.

**Configuration Auditing:** Security teams compare system settings against established security requirements and recommended baselines.

**CIS Benchmarks:** Security configuration recommendations published by the Center for Internet Security for different operating systems, applications, and infrastructure technologies.

## 6. Defense in Depth

Protecting systems requires multiple security controls because no individual control can prevent every attack.

For example, an organization might maintain patched operating systems, restrict network access, deploy endpoint protection, enforce strong authentication, and monitor system activity through a SIEM.

These controls work together:

- Patch management reduces exposure to known vulnerabilities.
- Network security restricts unnecessary access.
- Antivirus and EDR identify or block malicious activity.
- Identity controls reduce unauthorized account access.
- Security monitoring identifies suspicious behavior that bypasses preventive controls.

This creates two important defensive functions:

**Mitigation:** Reduce the likelihood of an attack succeeding or limit its potential impact.

**Detection:** Identify suspicious or malicious activity occurring within the environment.

Prevention is important, but detection is necessary because attackers may bypass existing security controls.

## 7. SOC Analyst Investigation

When a system-related security alert appears, an L1 analyst needs to understand what happened, which asset is affected, and whether the activity indicates a real compromise.

Consider a practical scenario:

An endpoint detection tool generates an alert because a server launches an unusual process and establishes an unexpected external network connection.

The analyst begins by identifying the affected hostname, IP address, logged-in account, process name, and event timestamp.

Next, the analyst examines the process execution history. The parent process may reveal that an unusual application launched a command interpreter, which then executed suspicious commands.

The analyst correlates this information with authentication logs, network events, and available vulnerability or asset records.

The investigation should establish:

1. Which system generated the alert?
2. Which account and process were involved?
3. Was the process execution expected?
4. Did the activity exploit a vulnerability or result from a misconfiguration?
5. Was there communication with an external destination?
6. Is there evidence of persistence, privilege escalation, or data access?
7. Are other systems showing similar activity?

If compromise is suspected, the analyst follows the organization's incident response procedures and escalates the investigation.

Possible containment actions include isolating an endpoint, disabling a compromised account, blocking malicious network destinations, or restricting access to an exposed service.

These actions must follow the SOC's authorization and escalation procedures.

## Memory Summary

Think of a company's infrastructure as a collection of interconnected systems.

Attackers can compromise these systems through malicious user actions, software vulnerabilities, compromised software suppliers, or insecure configurations.

A vulnerability usually requires a software-level fix, while a misconfiguration requires correcting the affected settings. Zero-days create additional challenges because a vendor patch may not yet exist.

The SOC's responsibility is to monitor system activity, recognize signs of compromise, investigate affected assets, correlate evidence, and coordinate containment.

**Core principle: Secure the systems before an attack, monitor them continuously, and investigate when preventive controls fail.**
