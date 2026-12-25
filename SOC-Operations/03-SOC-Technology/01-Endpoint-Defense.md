# Endpoint Detection and Response (EDR)

## 1. Understanding Endpoint Security

An endpoint is a device that connects to an organization's network or accesses its resources.

Common endpoints include:

- Windows workstations and laptops.
- Linux servers.
- macOS devices.
- Virtual machines.
- Corporate-managed mobile devices.

Organizations depend on these devices to perform business operations. They also make attractive targets for attackers because a compromised endpoint can provide access to credentials, sensitive files, internal applications, and other systems.

Traditional network security controls, such as perimeter firewalls, help protect organizational networks. However, employees increasingly work remotely, use cloud services, and connect from networks outside the organization's direct control.

This creates a security challenge: an endpoint must remain protected even when it is not connected to the corporate network.

Endpoint Detection and Response (EDR) addresses this challenge by continuously monitoring endpoint activity, identifying suspicious behavior, and providing investigation and response capabilities.

An EDR solution gives security teams visibility into what happens on individual endpoints and allows them to investigate and respond through a centralized platform.

## 2. What Is EDR?

Endpoint Detection and Response is an endpoint security technology designed to monitor device activity, detect suspicious behavior, investigate threats, and support response actions.

Unlike basic antivirus protection, which traditionally focuses heavily on identifying and blocking known malicious files, EDR collects detailed endpoint telemetry and analyzes activity over time.

For example, consider a Windows workstation where an employee opens a Word document.

The document launches PowerShell, which executes an unusual command and attempts to download another file.

Individually, Word and PowerShell are legitimate applications. However, the relationship between them and the subsequent activity may indicate malicious behavior.

An EDR can record the process relationship, command-line arguments, file activity, and network connections. It can correlate these events and generate a detection for the analyst.

This allows the SOC to investigate the complete activity rather than looking only for a known malicious file.

## 3. The Three Core Capabilities of EDR

EDR solutions are commonly understood through three major capabilities: visibility, detection, and response.

### Visibility

Visibility means collecting and presenting detailed information about endpoint activity.

An EDR can provide information about:

- Process creation and termination.
- Parent-child process relationships.
- Command-line execution.
- File creation, modification, and deletion.
- Registry changes.
- User activity and authentication context.
- Network connections initiated by the endpoint.
- Security-related system activity.

This information helps an analyst understand what happened on a device.

For example, an analyst investigating suspicious PowerShell activity may discover that:

1. An email attachment was downloaded.
2. Microsoft Word opened the document.
3. Word launched PowerShell.
4. PowerShell executed an encoded command.
5. A new executable was written to disk.
6. The executable attempted an external network connection.

Without detailed endpoint visibility, these events might appear as unrelated activities.

With EDR telemetry, the analyst can connect them into a sequence.

### Detection

Detection means identifying activity that may represent a security threat.

EDR solutions use different detection methods, including:

- Known threat signatures and file indicators.
- Behavioral detection.
- Anomaly detection.
- Threat intelligence matching.
- Machine-learning-assisted analysis.
- Correlation of multiple endpoint events.

For example, a Word document launching PowerShell with an unusual command line may trigger a behavioral detection.

The EDR can then associate the activity with the process tree and related events, giving the analyst more context.

### Response

Response means taking action to contain or investigate suspicious activity.

Depending on the EDR product, permissions, and organizational policies, an analyst may be able to:

- Isolate an endpoint from the network.
- Terminate a suspicious process.
- Quarantine a malicious file.
- Collect forensic artifacts.
- Remotely investigate the endpoint.
- Execute approved response commands.
- Initiate automated response actions.

For example, if an endpoint is actively communicating with a command-and-control server, an authorized analyst may isolate the endpoint to limit further communication and potential lateral movement.

Response actions must be selected carefully because they can affect business operations.

## 4. EDR Architecture

Most EDR platforms use endpoint software connected to a centralized management and analysis platform.

Two important components are the endpoint agent and the central console.

### Endpoint Agent

An EDR agent is software installed on a monitored endpoint.

It is also commonly called a sensor.

The agent acts as the endpoint's monitoring component. It collects security-related activity and communicates relevant telemetry to the EDR platform.

Depending on the product, it may also perform local detection, prevention, and response operations.

Its responsibilities can include:

- Monitoring process activity.
- Recording command-line execution.
- Collecting file and registry events.
- Observing endpoint network connections.
- Detecting suspicious local behavior.
- Sending telemetry to the central platform.
- Receiving approved policy or response instructions.

The agent must operate with appropriate system permissions to collect the required information.

If the agent is disabled, unhealthy, outdated, or unable to communicate with the platform, endpoint visibility may be reduced.

### Central EDR Console

The central console is the management and investigation interface used by security teams.

It receives telemetry from endpoint agents and provides tools to search, correlate, investigate, and respond to endpoint activity.

The console may provide:

- Endpoint inventory.
- Detection dashboards.
- Alert details.
- Process trees.
- Activity timelines.
- Threat intelligence information.
- Investigation history.
- Response controls.
- Endpoint isolation and remote response capabilities.

A SOC analyst usually interacts with the EDR through this centralized console rather than manually examining every endpoint.

### Cloud-Based and On-Premises Architecture

EDR products may use cloud-hosted, on-premises, or hybrid architectures.

In a cloud-managed architecture, endpoint agents communicate with a vendor-hosted platform.

In an on-premises architecture, the organization operates the central management infrastructure itself.

The architecture affects connectivity, data storage, administration, privacy, and operational responsibilities.

## 5. Antivirus vs EDR

Antivirus (AV) and EDR both protect endpoints, but they provide different levels of visibility and investigation capability.

### Traditional Antivirus

Traditional antivirus solutions primarily focus on identifying and blocking malicious files.

Historically, signature-based detection has been a major part of antivirus protection.

A signature is a known pattern associated with a malicious file or threat.

When a file is scanned, the antivirus compares it against known signatures and other detection rules.

If the file matches a known malicious signature, the antivirus may block, quarantine, or remove it.

Traditional antivirus can be effective against known threats, but signature matching alone may not identify new or heavily modified attacks.

### EDR

EDR focuses on understanding endpoint behavior over time.

Instead of examining only whether a file is known to be malicious, it can investigate how the file behaves and how it interacts with other processes and system resources.

For example:

- Which process created the file?
- Which user executed it?
- What command line was used?
- Did it modify registry keys?
- Did it create additional processes?
- Did it communicate with an unusual external IP?
- Did it attempt to access sensitive files?

This behavioral context can reveal malicious activity even when the file itself has no known malicious signature.

### Important Modern Security Distinction

Modern antivirus products can also include behavioral analysis, cloud reputation, exploit protection, and machine-learning-based detection.

Similarly, EDR platforms may include prevention capabilities that block threats before an analyst investigates them.

Therefore, the difference is not simply that antivirus detects signatures while EDR detects behavior.

The more useful distinction is that EDR provides deeper endpoint telemetry, investigation context, detection correlation, and centralized response capabilities.

## 6. Example: How EDR Can Detect an Advanced Attack

Consider a phishing attack targeting an employee.

The attacker sends an email containing a malicious document.

The employee downloads and opens the document.

The following activity occurs:

**Stage 1: Document Execution**

Microsoft Word starts and opens the downloaded document.

The Word process itself is legitimate, so its execution alone is not necessarily suspicious.

The EDR records the process creation event and its execution context.

**Stage 2: Suspicious Child Process**

The document causes Word to launch PowerShell.

The EDR records the parent-child relationship:

`WINWORD.EXE → powershell.exe`

This relationship may be suspicious because a document-processing application launching a command shell is unusual in many environments.

**Stage 3: Suspicious Command Execution**

PowerShell executes an encoded or obfuscated command.

The EDR records command-line information and may identify suspicious execution patterns.

**Stage 4: Payload Download**

PowerShell attempts to retrieve an additional executable from an external server.

The EDR can correlate the process with the network connection and file activity.

**Stage 5: Process Injection**

The downloaded payload attempts to execute code inside another process.

The EDR may detect suspicious process-access or memory-manipulation behavior, depending on its telemetry and detection capabilities.

**Stage 6: External Communication**

The suspicious process attempts to communicate with an external command-and-control infrastructure.

The EDR can record the endpoint's outbound connection and associate it with the responsible process.

### What the SOC Analyst Sees

Instead of seeing only a suspicious file, the analyst may have access to:

- The original document.
- The process that opened it.
- The PowerShell child process.
- The command-line arguments.
- The downloaded file.
- Related process activity.
- Network connections.
- Relevant timestamps.
- The affected user and endpoint.

This allows the analyst to reconstruct the attack chain and determine whether the activity represents a genuine compromise.

A traditional antivirus may detect and block some stages of this attack, especially if its signatures or behavioral protections recognize the activity. EDR adds deeper investigation context and the ability to correlate activity across the endpoint.

## 7. Understanding Endpoint Telemetry

Telemetry is the information collected from a system to understand its behavior and operational state.

In EDR, endpoint telemetry is the data collected by the agent and made available for detection, investigation, and threat hunting.

Think of telemetry as the endpoint's activity record.

It helps answer questions about what happened, when it happened, which user or process was involved, and what other activity was connected to it.

### Process Execution and Termination

A process is an instance of a running program.

For example, opening Notepad creates a process associated with `notepad.exe`.

EDR records may contain:

- Process name.
- Process identifier (PID).
- Parent process identifier.
- Executable path.
- User account.
- Command-line arguments.
- Process creation time.
- Process termination information.

Parent-child relationships are particularly useful.

For example:

`explorer.exe → winword.exe → powershell.exe`

This represents a process chain in which Explorer launches Word and Word launches PowerShell.

An analyst can investigate whether this process relationship is expected.

### Network Connections

EDR can record network connections initiated by an endpoint.

Depending on the product, telemetry may include:

- Source and destination IP addresses.
- Source and destination ports.
- Network protocol.
- Connection timestamps.
- Associated process.
- Connection status or related network metadata.

This helps analysts identify unusual outbound connections, suspicious external communication, and possible lateral movement.

For example, an unknown process connecting to an unfamiliar external IP address may require investigation.

EDR network telemetry is endpoint-focused. It does not replace full network monitoring because it may not provide visibility into all traffic across the organization's network.

### Command-Line Activity

Command-line telemetry records commands executed through command interpreters and other applications.

On Windows, common examples include:

- `cmd.exe`
- `powershell.exe`
- `wscript.exe`
- `cscript.exe`

An analyst may discover a command such as:

```powershell
powershell.exe -EncodedCommand <encoded-data>
```

Encoded commands are not automatically malicious, but they may deserve investigation when combined with suspicious parent processes, unusual execution context, or unexpected network activity.

Command-line data is particularly useful when investigating living-off-the-land techniques, where attackers abuse legitimate system utilities.

### File and Folder Activity

EDR can monitor file-related events such as:

- File creation.
- File modification.
- File deletion.
- File execution.
- File movement.
- File quarantine.

This can help identify malware drops, suspicious scripts, data staging, and ransomware activity.

For example, an endpoint suddenly creating or modifying a large number of files may indicate ransomware behavior.

### Registry Modifications

The Windows Registry stores system and application configuration information.

EDR may monitor changes to registry keys and values.

Attackers sometimes modify registry locations to establish persistence, change security settings, or alter system behavior.

For example, an unexpected modification to an auto-start registry location may indicate that a program is attempting to execute automatically after a user logs in.

Registry activity should be investigated in context because legitimate applications also modify registry settings.

### User and Authentication Activity

Depending on the platform and telemetry configuration, EDR may collect information about user sessions, logons, account context, and related security events.

This helps analysts connect suspicious processes and activities to the user or session involved.

Identity information should still be correlated with directory services and authentication logs where necessary.

## 8. Process Trees and Attack Timelines

A process tree is a visual representation of process relationships.

Each process appears as a node, and the connections between nodes show which process created another process.

Example:

```text
explorer.exe
    |
    └── WINWORD.EXE
            |
            └── powershell.exe
                    |
                    └── rundll32.exe
```

This example shows a possible chain of execution.

The analyst should investigate why each process was launched and whether the relationships are expected.

A process tree can help identify:

- Suspicious parent-child relationships.
- Unusual execution chains.
- Malicious scripts.
- Unexpected system utilities.
- Processes associated with suspicious network activity.

An activity timeline adds chronological context.

For example:

1. A document is downloaded.
2. Word opens the document.
3. PowerShell starts.
4. A file is created.
5. An external connection is attempted.

The process tree explains relationships, while the timeline explains the order of events.

Together, they help reconstruct endpoint activity.

## 9. EDR Detection Techniques

EDR solutions use multiple techniques to identify suspicious endpoint activity.

### Signature-Based Detection

Signature-based detection compares files or activity against known malicious patterns.

For example, an executable whose hash matches a known malware indicator may be detected.

This approach is useful for identifying known threats, but it cannot guarantee detection of new or modified malware.

### Behavioral Detection

Behavioral detection focuses on what a program does rather than relying only on its file identity.

For example, an application may be legitimate, but its behavior may be suspicious.

A Word process launching PowerShell and downloading an executable is an example of a potentially suspicious behavior chain.

The EDR evaluates the activity and may generate a detection.

### Anomaly Detection

Anomaly detection identifies activity that deviates from an expected baseline.

For example, a workstation that normally runs office applications may suddenly execute an unusual administrative tool and modify sensitive system settings.

This deviation may indicate malicious activity.

Anomaly detection can also generate false positives because legitimate changes in user behavior or system configuration may look unusual.

### IOC Matching

An Indicator of Compromise (IOC) is an observable artifact associated with suspicious or malicious activity.

Examples include:

- Malicious file hashes.
- Suspicious IP addresses.
- Malicious domains.
- URLs associated with malware distribution.
- Known malicious filenames or other artifacts.

EDR solutions can compare collected telemetry against threat intelligence information and custom indicators.

For example, a file hash matching a known malware indicator may trigger an alert.

IOC matching is useful, but attackers can change infrastructure and file hashes. Analysts should not depend exclusively on known indicators.

### Machine-Learning-Assisted Detection

Some EDR products use machine-learning models to identify suspicious patterns in endpoint activity.

These models may analyze large amounts of telemetry and identify combinations of events that are difficult to detect using a single rule.

For example, several individually ordinary actions may form an unusual sequence when analyzed together.

Machine learning does not guarantee accurate detection. Results still require validation, and false positives and false negatives remain possible.

### MITRE ATT&CK Mapping

MITRE ATT&CK is a knowledge base that describes common adversary tactics and techniques.

EDR products may map detections to relevant ATT&CK tactics and techniques.

For example, suspicious scheduled-task creation may be associated with:

- Tactic: Persistence.
- Technique: Scheduled Task/Job.

This mapping helps analysts understand the possible purpose of the activity and identify related investigation steps.

A technique mapping is not proof that an attacker successfully performed the entire attack stage. It describes the behavior associated with the detection.

## 10. EDR Response Capabilities

After detecting suspicious activity, the SOC may need to take action.

EDR platforms provide response capabilities that allow authorized analysts to investigate and contain threats.

### Host Isolation

Host isolation restricts an endpoint's network communication to help contain a threat.

For example, if a workstation is actively communicating with malicious infrastructure, an authorized analyst may isolate it to reduce the risk of further communication or lateral movement.

The exact isolation behavior depends on the product. Some solutions preserve communication with their management service so that the endpoint can still receive security instructions.

Isolation can disrupt business operations, so analysts must follow organizational authorization procedures.

### Process Termination

Process termination stops a running process.

For example, if an analyst confirms that a suspicious process is executing malware, the process may be terminated.

However, terminating a process does not necessarily remove the malware or eliminate persistence.

An attacker may have additional processes, scheduled tasks, services, or other mechanisms that allow the activity to restart.

### File Quarantine

Quarantine moves a suspicious or malicious file into a restricted location where it cannot execute normally.

This helps prevent the file from causing further damage while allowing security teams to investigate it.

Quarantine is different from simply deleting a file because the organization may need to preserve it for analysis.

### Remote Response

Some EDR products provide remote response capabilities.

An authorized analyst can connect to an endpoint through the EDR platform and execute approved commands or scripts.

For example, CrowdStrike Falcon provides Real Time Response (RTR), which supports remote investigation and response activities.

Remote response may allow analysts to:

- Inspect running processes.
- Collect files.
- Review system information.
- Execute approved commands.
- Gather investigation artifacts.

Remote access is powerful and should be protected through strong authentication, role-based permissions, and activity auditing.

### Artifact Collection

During an investigation, analysts may need to collect evidence from an endpoint.

Common artifacts include:

- Windows Event Logs.
- Memory captures.
- Registry data.
- Suspicious files.
- Relevant directories.
- Process information.
- Other forensic evidence.

The exact artifacts available depend on the EDR platform and endpoint operating system.

Collected evidence should be handled according to organizational forensic and evidence-preservation procedures.

## 11. EDR Alerts and the L1 Investigation Process

An EDR detection does not automatically mean that an endpoint is compromised.

It means the platform has identified activity that requires evaluation.

A typical L1 investigation begins when an alert appears in the EDR console.

### Step 1: Acknowledge and Prioritize

Review the alert and acknowledge it according to the organization's workflow.

Examine its severity, detection name, affected endpoint, user, and timestamp.

Prioritize critical and high-risk alerts according to organizational procedures.

Severity is a prioritization indicator, not a final investigation verdict.

### Step 2: Understand the Detection

Read the detection description and identify the behavior that triggered it.

Determine whether it concerns:

- Process execution.
- Suspicious command-line activity.
- File modification.
- Registry changes.
- Network communication.
- Possible malware.
- Credential or persistence activity.

Understand what the EDR actually observed rather than relying only on the alert title.

### Step 3: Identify the Affected Endpoint

Review the endpoint information.

Identify:

- Hostname.
- Operating system.
- Assigned user.
- Device status.
- Business purpose.
- Asset criticality.

Use the organization's asset inventory if the EDR does not provide enough context.

### Step 4: Examine the Process Tree

Identify the process responsible for the detection.

Review its parent process, child processes, executable path, command line, user context, and execution time.

Ask whether the process relationship is expected.

For example, PowerShell launched by a known administrative script may be legitimate, while PowerShell launched by an unexpected document may require closer investigation.

### Step 5: Review Related Telemetry

Examine associated events.

Look for:

- Files created or modified.
- Additional processes.
- Registry modifications.
- Network connections.
- Related user activity.
- Other detections on the same endpoint.

The objective is to establish whether the alert is an isolated event or part of a larger activity chain.

### Step 6: Check Threat Intelligence

Where appropriate, examine file hashes, IP addresses, domains, and other indicators using approved threat intelligence sources.

Consider the reputation and context of each indicator.

A clean reputation result does not prove that an activity is safe.

### Step 7: Determine the Verdict

Based on the available evidence, determine whether the activity is malicious, benign, or still uncertain.

Follow the organization's classification procedures.

Do not force a conclusion when the evidence is incomplete.

### Step 8: Escalate or Respond

If the activity is suspicious or requires authority beyond L1, document the findings and escalate to L2.

If a response action is necessary, follow the organization's approved procedures and authorization requirements.

Do not isolate systems, terminate processes, or delete files without the required approval.

### Step 9: Document the Investigation

Record:

- Alert identifier.
- Affected endpoint and user.
- Detection description.
- Relevant process relationships.
- Important timestamps.
- Supporting telemetry.
- Threat intelligence findings.
- Investigation verdict.
- Actions performed.
- Escalation reason and outstanding questions.

This gives the next analyst enough information to continue the investigation.

## 12. EDR in the Wider Security Environment

EDR is an important security solution, but it is not the entire SOC security architecture.

Organizations deploy multiple security technologies to monitor different parts of their environments.

Examples include:

**Firewall:** Controls network traffic according to security policies.

**IDS/IPS:** Identifies or blocks suspicious network activity.

**Email Security Gateway:** Detects phishing, malicious attachments, and suspicious email content.

**Identity and Access Management (IAM):** Manages identities, authentication, authorization, and access.

**Data Loss Prevention (DLP):** Helps identify and prevent unauthorized exposure or transfer of sensitive information.

**SIEM:** Collects and correlates security information from multiple systems to support centralized monitoring and investigation.

**SOAR:** Automates security workflows and coordinates actions across integrated tools.

EDR focuses on endpoint activity. A SIEM can combine EDR detections with firewall, identity, email, and other logs to provide a broader investigation view.

For example, an EDR alert may identify suspicious PowerShell execution on a workstation.

The SIEM can correlate that detection with:

- A suspicious email received by the user.
- An unusual authentication event.
- Firewall connections to an unfamiliar external IP.
- Additional alerts from other endpoints.

This broader context can help the SOC understand the full incident.

## 13. EDR and Network Visibility

EDR provides strong visibility into activity occurring on monitored endpoints.

It can record network connections initiated by those devices and associate them with processes.

However, EDR does not automatically provide complete visibility into all network traffic.

For example, it may not independently observe every communication between two network devices if neither endpoint is monitored or if the traffic is not visible to its sensors.

Network monitoring solutions provide additional visibility.

These may include:

- Network Detection and Response (NDR).
- Intrusion Detection Systems (IDS).
- Intrusion Prevention Systems (IPS).
- Firewall monitoring.
- Network traffic analysis.

Combining endpoint and network telemetry gives the SOC a stronger understanding of suspicious activity.

## 14. Common EDR Products

Several commercial platforms provide EDR capabilities.

Examples include:

**CrowdStrike Falcon:** A security platform that provides endpoint detection, investigation, prevention, and response capabilities.

**Microsoft Defender for Endpoint:** Microsoft's endpoint security platform, providing endpoint monitoring, detection, investigation, and response features.

**SentinelOne Singularity:** An endpoint security platform with prevention, detection, and response capabilities.

**Symantec Endpoint Detection and Response:** Broadcom's endpoint detection and response offering.

Although their interfaces and features differ, the main concepts remain similar:

- Endpoint agents or sensors collect telemetry.
- A central platform analyzes and presents information.
- Detections identify suspicious behavior.
- Analysts investigate the available evidence.
- Response capabilities help contain or remediate threats.

A SOC analyst should understand the underlying concepts rather than learning only one vendor's interface.

## 15. Security Considerations for EDR

EDR is a powerful security control, but it also introduces important operational and security considerations.

### Agent Health and Coverage

An endpoint without a functioning agent may have reduced monitoring coverage.

SOC teams should monitor:

- Agent installation status.
- Agent communication.
- Sensor health.
- Policy configuration.
- Update status.
- Missing or inactive endpoints.

An endpoint that stops sending telemetry may represent a monitoring gap.

### Tampering and Evasion

Attackers may attempt to disable, uninstall, or interfere with endpoint security agents.

They may also use techniques designed to evade detection, hide processes, or abuse trusted system utilities.

EDR tamper protection, access controls, and monitoring of security-service changes help reduce these risks.

### False Positives and False Negatives

A false positive occurs when a detection identifies harmless activity as suspicious.

A false negative occurs when malicious activity is not detected.

Both affect security operations.

Detection rules should be regularly tested and improved without creating unnecessary monitoring gaps.

### Privileged Response Access

EDR remote response capabilities may allow powerful actions on organizational endpoints.

If an attacker compromises an account with EDR administrative privileges, they may gain access to sensitive investigation data or powerful response functions.

Organizations should apply:

- Role-based access control.
- Multi-factor authentication.
- Least-privilege permissions.
- Audit logging.
- Approval procedures for sensitive actions.
- Strong protection of administrative accounts.

### Privacy and Data Collection

EDR may collect sensitive endpoint information, including usernames, command lines, file metadata, and activity records.

Organizations should define what information is collected, who can access it, where it is stored, and how long it is retained.

## 16. Practical Tools and Investigation References

A SOC analyst may use the following tools when working with endpoint activity.

**EDR console:** Used to review detections, endpoint details, process trees, telemetry, and response actions.

**Windows Event Viewer:** Used to examine local Windows event logs.

**Sysmon:** A Windows system monitoring service that records detailed system activity when configured appropriately.

**PowerShell:** Used by administrators and analysts to investigate system information and automate approved tasks.

**Process Explorer:** A Sysinternals utility for examining running processes and their relationships.

**Autoruns:** A Sysinternals utility for reviewing applications and components configured to start automatically.

**Windows Defender Firewall logs:** May provide additional information about endpoint network activity.

**SIEM:** Used to correlate EDR detections with events from other security systems.

Examples of useful Windows investigation commands:

Display running processes:

```powershell
Get-Process
```

Display process details:

```powershell
Get-CimInstance Win32_Process |
Select-Object ProcessId, ParentProcessId, Name, CommandLine
```

Display network connections:

```powershell
Get-NetTCPConnection
```

Display active network configuration:

```powershell
ipconfig /all
```

These commands provide local investigation information. They do not replace centralized EDR telemetry and should only be used on systems where the analyst is authorized to investigate.

## 17. Core Principles for SOC Analysts

- Understand that EDR monitors endpoint activity rather than providing complete network visibility.
- Learn how endpoint agents communicate with the central platform.
- Understand the difference between visibility, detection, and response.
- Use process trees to reconstruct suspicious execution chains.
- Examine command lines and parent-child process relationships.
- Correlate process, file, registry, user, and network telemetry.
- Treat detection severity as a prioritization signal, not a final verdict.
- Validate suspicious activity using multiple sources of evidence.
- Follow authorization procedures before performing response actions.
- Monitor endpoint agent health and coverage.
- Correlate EDR findings with SIEM, identity, firewall, and network telemetry.
- Document investigations clearly so other analysts can continue the work.

## 18. Key Takeaway

EDR provides deep visibility into endpoint activity, identifies suspicious behavior, and gives security teams tools to investigate and respond to threats.

The endpoint agent collects telemetry, while the central console presents detections and investigation information to analysts.

For an L1 SOC analyst, the most important skills are understanding process relationships, examining endpoint telemetry, recognizing suspicious behavior, validating detections, and escalating or responding according to organizational procedures.

EDR is one component of a wider security ecosystem. Its value increases when its findings are correlated with SIEM, identity, firewall, email, and network security data.
