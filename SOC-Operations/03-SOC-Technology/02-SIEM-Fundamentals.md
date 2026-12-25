# SIEM Fundamentals

## 1. Understanding SIEM

A Security Information and Event Management (SIEM) system is a centralized security platform that collects, processes, analyzes, and correlates security logs from different devices across an organization's infrastructure.

In a corporate environment, hundreds or thousands of devices continuously generate events. These include user logins, process executions, file modifications, network connections, firewall activity, and application requests.

Investigating these events individually would be extremely inefficient. A SIEM brings these events together, organizes them into a consistent structure, and helps security analysts identify suspicious patterns.

For a SOC analyst, SIEM is one of the primary investigation platforms. It provides centralized visibility into an organization's environment and helps transform individual events into meaningful security alerts.

### Why Organizations Need SIEM

Consider a company with:
- Windows workstations used by employees.
- Linux servers hosting internal applications.
- Domain controllers managing authentication.
- Firewalls controlling network traffic.
- Web servers handling customer requests.
- VPN gateways providing remote access.

Every device records its own activities. If an attacker compromises an employee's workstation and later accesses an internal server, evidence of the attack may exist across several different devices.

A Windows endpoint might record suspicious process execution, the domain controller might record unusual authentication, and the firewall might record unexpected outbound communication.

Each event provides only part of the investigation.

A SIEM collects these separate events and allows analysts to connect them into a larger sequence of activity.

## 2. Understanding Log Sources

A log source is any device, application, operating system, or security solution that generates records of its activities.

Logs provide a historical record of what happened within an environment. They are useful for security monitoring, incident investigation, troubleshooting, and identifying abnormal behavior.

Log sources are generally divided into two main categories.

### Host-Centric Log Sources

Host-centric logs record activities occurring on individual systems or endpoints.

Common sources include Windows computers, Linux machines, servers, and other devices running operating systems.

Examples include:

- Authentication attempts and successful logins.
- User access to files and directories.
- Process creation and termination.
- Registry key or value modifications.
- PowerShell and command-line execution.
- Changes to system configurations.
- Application and operating system errors.

**Example:**

A Windows workstation records that a user logged in and subsequently launched PowerShell.

These events can help an analyst determine whether the user performed legitimate administrative work or whether an attacker executed commands after compromising the account.

### Network-Centric Log Sources

Network-centric logs record communication between devices, systems, and external networks.

Common sources include firewalls, routers, Intrusion Detection Systems (IDS), Intrusion Prevention Systems (IPS), and VPN gateways.

Examples include:

- SSH connections.
- FTP file transfers.
- Web traffic and HTTP requests.
- VPN authentication and connection activity.
- Network file-sharing communication.
- Allowed and blocked connections.
- Traffic between internal subnets.

**Example:**

A firewall records repeated outbound connections from an internal workstation to an unfamiliar external IP address.

An analyst can investigate the destination, connection frequency, ports, and associated endpoint activity to determine whether the communication is legitimate or potentially malicious.

### Why Both Categories Matter

Host-centric and network-centric logs provide different perspectives.

Host logs explain what happened inside a system, while network logs help explain how that system communicated with other devices.

Combining both perspectives improves investigation quality.

For example, a suspicious PowerShell execution becomes more concerning when firewall logs also show that the same endpoint contacted an unfamiliar external server.

## 3. Problems With Isolated Logs

Collecting logs is not enough. Analysts also need an efficient way to access, understand, and investigate them.

Without centralized log management, organizations face several challenges.

### Large Number of Log Sources

Enterprise networks contain many devices, each generating numerous events.

Analysts may have to investigate thousands or millions of records when responding to an incident.

Manually reviewing every source is time-consuming and increases the possibility of overlooking important evidence.

### Lack of Centralization

When logs remain on individual systems, analysts must access each device separately.

For example:
- Windows logs may require Event Viewer or remote event collection.
- Linux authentication logs may require SSH access.
- Firewall logs may require access to the firewall management interface.
- Application logs may require access to the application server.

Moving between different systems slows down investigations, particularly during active security incidents.

### Limited Investigation Context

An individual event rarely explains an entire attack.

Consider this sequence:

1. An employee account successfully authenticates from an unfamiliar location.
2. The account accesses an internal file server.
3. PowerShell executes on the employee's workstation.
4. The workstation establishes an unusual outbound connection.

Each event might appear legitimate when examined independently.

However, when correlated, they may indicate compromised credentials followed by suspicious internal access and possible data exfiltration.

### Manual Analysis Limitations

The volume of events generated by enterprise infrastructure makes manual analysis impractical.

Analysts cannot continuously inspect every event from every device.

Important security events may remain unnoticed among thousands of ordinary activities.

### Inconsistent Log Formats

Different devices generate logs using different formats and field structures.

A Windows event may contain fields such as EventID, Computer, and AccountName, while a Linux authentication log may use different names and structures.

This makes direct comparison and correlation difficult.

A centralized platform needs to process these differences before analysts can efficiently investigate the data.

## 4. SIEM Architecture and Core Capabilities

A SIEM solves these problems by collecting logs from different sources, processing them into a usable structure, and analyzing them for suspicious activity.

Its main capabilities include centralized collection, parsing, normalization, correlation, detection, alerting, dashboards, and reporting.

### Centralized Log Collection

The SIEM receives logs from configured sources across the organization's infrastructure.

These sources may include:
- Endpoints and servers.
- Firewalls and routers.
- IDS and IPS solutions.
- Authentication systems.
- Web servers and applications.
- EDR platforms.
- Cloud services.

Depending on the integration, logs may arrive through agents, forwarders, APIs, or standard logging protocols.

Centralization allows analysts to investigate multiple systems from one platform rather than accessing every device separately.

### Log Parsing

Raw logs are not always organized into separate searchable fields.

Parsing is the process of extracting meaningful information from a raw log and identifying its individual fields.

For example, a log containing:

    Failed login for user admin from 192.168.1.50

May be parsed into:

- Event: Failed Login
- Username: admin
- Source IP: 192.168.1.50

These fields allow analysts and detection rules to search for specific values.

### Log Normalization

Normalization converts information from different log sources into a consistent structure.

For example, one source may identify an account using the field `username`, while another uses `AccountName`.

A SIEM can map both fields into a common representation.

This allows analysts to search and correlate authentication events across different systems more consistently.

**Remember the difference:**

- Parsing extracts individual fields from raw log data.
- Normalization maps extracted information into a common structure.

Both processes improve the usability of collected logs.

### Log Correlation

Correlation identifies relationships between events from different sources.

Instead of examining each event independently, the SIEM evaluates multiple events together using conditions, timeframes, and shared information.

**Example: Possible Account Compromise**

Imagine the following activities involving the same employee:

1. A successful VPN login occurs from an unfamiliar IP address.
2. The account accesses sensitive documents on a shared drive.
3. PowerShell executes on the employee's workstation.
4. The workstation establishes an unusual outbound connection.

The SIEM can correlate these events using information such as usernames, source IP addresses, hostnames, and timestamps.

Together, these activities may indicate that an attacker has compromised an employee's credentials and is attempting to access or transfer sensitive information.

Correlation provides the context needed to identify suspicious attack patterns.

### Real-Time Alerting

SIEM platforms use detection rules to identify activities that match predefined conditions.

When the required conditions are satisfied, the SIEM generates an alert.

Some platforms provide built-in detection rules, while security teams create custom rules based on their organization's infrastructure, threats, and security requirements.

Alerts allow SOC analysts to prioritize suspicious activity and begin investigations.

### Dashboards and Reporting

Dashboards provide a summarized view of security activity across the monitored environment.

They help analysts understand the current security situation without manually examining every individual event.

Common dashboard information includes:

- Security alert highlights.
- Failed authentication attempts.
- Events ingested over time.
- Triggered detection rules.
- System health notifications.
- Frequently accessed domains.
- Suspicious network activity.
- Alert severity distribution.

SIEM platforms also support reporting and historical analysis, helping security teams understand trends and communicate security findings.

### Additional SIEM Capabilities

Depending on the platform and configuration, SIEM solutions may also provide:

- Threat intelligence integration.
- Long-term log retention.
- Advanced search capabilities.
- Historical threat hunting.
- Custom detection development.
- Integration with EDR and SOAR platforms.

## 5. Common Log Sources and Their Events

Understanding where logs originate is essential for SOC investigations.

Different operating systems, servers, and network devices record different types of information.

### Windows Systems

Windows records system, application, and security events through its event logging infrastructure.

Analysts commonly use Event Viewer to inspect these records.

Event Viewer organizes information into different log categories, including:

- Application: Events generated by applications.
- System: Operating system and system component events.
- Security: Authentication, account activity, and audited security events.

Windows assigns Event IDs to different types of recorded activities.

These IDs help analysts identify specific events during investigations.

For example:

- Event ID 4624: Successful logon.
- Event ID 4625: Failed logon.
- Event ID 4688: Process creation.
- Event ID 1102: Security audit log cleared.

The events available depend on the configured audit policies and logging settings.

**SOC Example:**

An analyst notices several Event ID 4625 records followed by an Event ID 4624 for the same account.

This may indicate a successful login after repeated failed attempts and could require investigation for password guessing or credential compromise.

### Linux Systems

Linux systems store operating system, authentication, application, and service logs in different locations.

Common locations include:

- `/var/log/auth.log`: Authentication-related events, commonly on Debian and Ubuntu.
- `/var/log/secure`: Authentication-related events on many RHEL-family systems.
- `/var/log/cron`: Cron job activity.
- `/var/log/kern`: Kernel-related messages.
- `/var/log/apache2/`: Apache web server logs on Debian and Ubuntu.
- `/var/log/httpd/`: Apache web server logs on RHEL-family systems.

Some distributions and applications use systemd-journald or other logging configurations instead of writing directly to traditional log files.

**Example cron log:**

    May 28 13:04:20 ebr crond[2843]: /usr/sbin/crond started with loglevel notice
    May 28 13:04:20 ebr crond[2843]: no timestamp found (user root job sys-hourly)
    May 28 13:04:20 ebr crond[2843]: no timestamp found (user root job sys-daily)
    Jun 13 07:46:22 ebr crond[3592]: unable to exec /usr/sbin/sendmail

These records help administrators and security analysts investigate scheduled task execution, service failures, and unusual system behavior.

### Web Server Logs

Web servers record incoming requests and other application-related activity.

These logs are particularly useful when investigating web attacks, suspicious requests, unauthorized access, and unusual application behavior.

For Apache, common log locations include:

- Debian/Ubuntu: `/var/log/apache2/`
- RHEL-family: `/var/log/httpd/`

The actual locations depend on the active virtual host configuration and its `CustomLog` and `ErrorLog` directives.

A typical Apache access log contains information such as:

- Client IP address.
- Request timestamp.
- HTTP request method.
- Requested URL.
- HTTP response status.
- Response size.
- Referrer.
- User-Agent.

**Example Apache access logs:**

    192.168.21.200 - - [21/Mar/2022:10:17:10 -0300] "GET /cgi-bin/try/ HTTP/1.0" 200 3395 "-" "Mozilla/5.0 Chrome/98.0"
    127.0.0.1 - - [21/Mar/2022:10:22:04 -0300] "GET / HTTP/1.0" 200 2216 "-" "curl/7.68.0"

**SOC Example:**

An analyst notices repeated requests targeting sensitive application paths or unusual URLs.

By examining the source IP, requested resources, response codes, and request frequency, the analyst can investigate possible directory enumeration, vulnerability scanning, or exploitation attempts.

## 6. Log Ingestion Methods

Log ingestion is the process of transferring logs from their original sources into the SIEM for processing and analysis.

Different SIEM platforms support different ingestion methods depending on their architecture and integrations.

### Agents and Forwarders

An agent or forwarder is a lightweight software component installed on a monitored endpoint or server.

Its responsibility is to collect configured logs and forward them to the centralized SIEM platform.

For example, Splunk Universal Forwarder collects configured data from systems and forwards it to Splunk infrastructure.

Agents and forwarders are useful when organizations need continuous collection from multiple endpoints.

### Syslog

Syslog is a widely used logging protocol for transmitting log messages from network devices, servers, and applications to a centralized logging destination.

Many firewalls, routers, Linux systems, and network appliances support Syslog.

It allows organizations to centralize logs without necessarily installing a dedicated agent on every device.

### Manual Upload

Some SIEM platforms allow analysts to upload log files manually.

This is particularly useful when investigating offline datasets, historical logs, or exported records.

For example, an analyst may upload a previously collected authentication log file into Splunk or an ELK-based environment for investigation.

Manual ingestion is useful for analysis but is not a replacement for continuous log forwarding.

### Network-Based Forwarding

SIEM platforms can also receive logs through configured network listeners.

The SIEM listens on a designated port, while configured devices send their log data to that destination.

The communication protocol and port depend on the SIEM configuration and integration.

This method allows multiple devices to forward logs to a centralized collection point.

### Understanding the Ingestion Process

A typical log ingestion flow looks like this:

1. An endpoint or network device generates an event.
2. An agent, forwarder, Syslog service, or integration collects the event.
3. The log is transmitted to the SIEM.
4. The SIEM parses the raw data.
5. Relevant fields are extracted and normalized.
6. The processed event becomes searchable.
7. Detection rules evaluate the event and its relationship with other events.
8. Matching conditions can generate security alerts.

## 7. SIEM Detection Rules

A SIEM does not automatically understand that every event represents a threat.

It relies on detection logic to identify activities that may indicate malicious behavior.

A detection rule is a set of conditions that tells the SIEM what activity to monitor and when to generate an alert.

Rules may examine individual events or combinations of events within a defined timeframe.

### Example 1: Multiple Failed Login Attempts

Attackers commonly attempt to guess passwords through repeated authentication attempts.

A detection rule can identify this behavior.

**Detection logic:**

    IF failed_login_count >= 5
    WITHIN 10 seconds
    THEN generate alert:
    "Multiple Failed Login Attempts"

The rule identifies repeated authentication failures that may indicate password guessing or brute-force activity.

The analyst should investigate the affected account, source IP, authentication history, and whether a successful login followed the failures.

### Example 2: Successful Login After Multiple Failures

A successful authentication following repeated failed attempts may indicate that an attacker eventually guessed or obtained the correct password.

**Detection logic:**

    IF multiple failed login attempts occur
    AND a successful login follows
    THEN generate alert:
    "Successful Login After Multiple Failed Attempts"

The analyst should examine the source IP, account, timestamps, and surrounding authentication activity.

### Example 3: Unauthorized USB Activity

Organizations may restrict removable storage devices because of data leakage and malware risks.

A detection rule can monitor USB connection events.

**Detection logic:**

    IF a USB device is connected
    THEN generate alert:
    "USB Device Connected"

The analyst can investigate the connected device, user identity, endpoint, and company policy.

### Example 4: Unusual Outbound Data Transfer

Large outbound data transfers may indicate possible data exfiltration.

**Detection logic:**

    IF outbound_traffic > 25 MB
    THEN generate alert:
    "Potential Data Exfiltration"

The threshold is an example, not a universal detection standard. Real detection logic should account for normal business activity, destination, protocol, user behavior, and the organization's policies.

## 8. Windows Event-Based Detection Examples

Windows Event Logs provide useful information for creating SIEM detection rules.

Two important examples involve detecting cleared event logs and suspicious command execution.

### Detecting Event Log Clearing

Attackers may attempt to erase event logs to remove evidence of their activities.

Windows Security Event ID 1102 records when the Security audit log is cleared.

**Detection logic:**

    IF LogSource = WinEventLog
    AND EventID = 1102
    THEN generate alert:
    "Security Event Log Cleared"

This activity should be investigated because clearing the Security log can indicate an attempt to conceal malicious activity.

The analyst should examine the responsible account, host, timestamp, and surrounding events.

### Detecting WHOAMI Execution

After gaining access to a system, attackers often execute commands to understand their current identity and privileges.

The `whoami` command is commonly used for this purpose.

Windows Event ID 4688 records process creation when the appropriate auditing is enabled.

**Detection logic:**

    IF LogSource = WinEventLog
    AND EventID = 4688
    AND NewProcessName contains "whoami"
    THEN generate alert:
    "WHOAMI Command Execution Detected"

The analyst should examine:

- Executing username.
- Parent process.
- Process command line.
- Hostname.
- Execution timestamp.
- Related process activity.

The command itself is legitimate and commonly used by administrators. Its presence alone does not prove malicious activity.

Context and surrounding events determine whether further investigation is necessary.

### Why Normalized Logs Matter for Detection

Detection rules depend on identifying specific field-value pairs.

For example, a rule may need to evaluate:

- Event ID.
- Username.
- Source IP.
- Process name.
- Destination address.
- Timestamp.

If different log sources use inconsistent field names and structures, detection logic becomes more difficult to maintain.

Parsing and normalization help provide consistent fields that detection rules can use across different log sources.

## 9. SIEM Alert Investigation

Monitoring dashboards and investigating alerts are important parts of a SOC analyst's daily responsibilities.

Dashboards provide an overview of the environment, but alerts require detailed investigation before an analyst can make a verdict.

When an alert is triggered, the analyst should understand which detection rule generated it and which conditions were satisfied.

The investigation should establish what happened, which systems or accounts were involved, and whether the activity is legitimate or malicious.

### Investigation Process

**Step 1: Review the Alert**

Start by examining the alert details.

Identify its severity, detection name, affected host, user, timestamp, and available event information.

**Step 2: Examine the Triggered Events**

Open the events associated with the alert and identify which fields matched the detection rule.

Check relevant timestamps, usernames, source and destination IP addresses, process names, and other available information.

**Step 3: Correlate Related Activity**

Search for additional events involving the same account, endpoint, IP address, or process.

Check activity before and after the alert to establish a timeline.

For example, a suspicious process execution may become more concerning when followed by unusual network communication.

**Step 4: Determine the Verdict**

Based on the available evidence, classify the activity.

- False Positive: The alert was triggered by legitimate activity or an overly broad detection rule.
- True Positive: The investigation confirms that the detected activity represents a genuine security threat.

A suspicious alert should not automatically be classified as malicious without sufficient evidence.

**Step 5: Take Appropriate Action**

The next action depends on the investigation findings and the organization's incident response procedures.

Possible actions include:

- False Positive: Document the evidence and recommend detection rule tuning when necessary.
- Confirmed Threat: Continue investigation and follow the incident response process.
- Uncertain Activity: Contact the asset or account owner to verify whether the activity was authorized.
- Compromised Endpoint: Escalate or initiate endpoint isolation according to SOC authorization.
- Malicious Network Destination: Request or perform IP blocking through the approved response process.

L1 analysts should follow their organization's escalation procedures and must not perform disruptive response actions without the required authorization.

## 10. SIEM in the SOC Technology Stack

SIEM is an important part of a larger security ecosystem. It does not replace every other security solution.

Different technologies provide different types of security visibility.

For example:

- EDR monitors endpoint behavior and provides endpoint detection and response capabilities.
- Firewalls monitor and control network traffic.
- IDS and IPS solutions identify or block suspicious network activity.
- IAM solutions manage identities and access permissions.
- Email security solutions inspect incoming and outgoing email threats.
- SIEM centralizes and analyzes logs from these different systems.
- SOAR can automate investigation and response workflows by integrating with security tools.

### Example: EDR and SIEM Working Together

Imagine an endpoint detects suspicious PowerShell execution.

1. The EDR agent records the process execution and its associated telemetry.
2. The EDR identifies suspicious behavior and generates a detection.
3. The EDR sends relevant events or alerts to the SIEM through an integration.
4. The SIEM correlates the endpoint activity with authentication, firewall, and other available logs.
5. A SOC analyst investigates the complete activity from the centralized platform.
6. The analyst determines the verdict and follows the organization's response and escalation procedures.

This integration provides broader investigation context than examining endpoint telemetry alone.

### Common SIEM Platforms

Some commonly used SIEM platforms include:

- Splunk Enterprise Security.
- Microsoft Sentinel.
- IBM QRadar.
- Elastic Security.
- Google Security Operations.

The underlying purpose remains similar: centralize security data, make it searchable, identify suspicious patterns, and support security investigations.

## 11. Practical SOC L1 Perspective

As a SOC L1 analyst, you will spend a significant amount of time working with SIEM dashboards, searches, alerts, and event records.

You should be able to:

- Identify the log source associated with an alert.
- Understand common Windows and Linux log fields.
- Recognize authentication and process execution events.
- Search for usernames, hostnames, IP addresses, and timestamps.
- Understand how parsing and normalization affect investigations.
- Identify the detection rule responsible for an alert.
- Review the events that triggered the rule.
- Correlate related events to establish an activity timeline.
- Distinguish False Positives from confirmed threats using evidence.
- Document findings and escalate confirmed or uncertain threats appropriately.

The main objective is not simply to find an alert. It is to understand the activity behind it and provide an evidence-based verdict.

## 12. End-to-End SIEM Investigation Flow

A typical SIEM investigation follows this sequence:

    Log Sources
         |
         v
    Log Collection
         |
         v
    Log Ingestion
         |
         v
    Parsing and Normalization
         |
         v
    Centralized Storage and Search
         |
         v
    Detection Rules and Correlation
         |
         v
    Security Alert
         |
         v
    SOC L1 Investigation
         |
         v
    Evidence Collection and Correlation
         |
         v
    Verdict
         |
         +----------------------+
         |                      |
         v                      v
    False Positive         True Positive
         |                      |
         v                      v
    Documentation         Escalation /
    Rule Tuning            Authorized Response

## 13. Key Concepts to Remember

- SIEM: Centralized platform for collecting, analyzing, and correlating security logs.
- Log Source: A device, system, or application that generates logs.
- Host-Centric Logs: Records of activities occurring on endpoints and servers.
- Network-Centric Logs: Records of communication and network activity.
- Log Ingestion: Transferring logs into the SIEM.
- Parsing: Extracting meaningful fields from raw log data.
- Normalization: Converting different log structures into a consistent format.
- Correlation: Identifying relationships between multiple events.
- Detection Rule: Logic used to identify suspicious activity.
- Alert: A notification generated when detection conditions are satisfied.
- False Positive: An alert that does not represent the suspected malicious activity.
- True Positive: An alert that correctly identifies malicious activity.
- Event ID: An identifier associated with a particular Windows event type.
- Syslog: A widely used protocol for transmitting log messages.
- Dashboard: A summarized view of security activity and monitoring information.

## Memory Summary

Think of a SIEM as the central investigation room of a SOC.

Every device in the organization produces evidence. Endpoints record user and process activity, servers record application events, and firewalls record network communication.

The SIEM collects this evidence, organizes it, and connects related activities.

Detection rules identify suspicious patterns and generate alerts. The SOC analyst then examines the evidence, reconstructs what happened, decides whether the alert is legitimate or malicious, and follows the appropriate response or escalation process.

**The core idea: Collect → Parse → Normalize → Correlate → Detect → Investigate → Respond.**
