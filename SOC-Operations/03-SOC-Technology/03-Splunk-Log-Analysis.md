## Centralized Log Analysis and Security Monitoring

### Overview

**Splunk** is a Security Information and Event Management (SIEM) platform used to collect, process, index, search, and analyze machine-generated data.

It provides centralized visibility into activities across endpoints, servers, applications, databases, and network infrastructure.

Security teams use Splunk to investigate suspicious activities, correlate events from different sources, identify potential threats, and accelerate incident detection and response.

### Core Learning Areas

- Understanding Splunk architecture and its components.
- Exploring the Splunk user interface.
- Understanding how data is collected and ingested.
- Learning how logs are processed and stored.
- Searching and analyzing ingested security data.
- Using Search Processing Language (SPL).

---

## 1. Splunk Architecture and Core Components

Splunk uses a distributed architecture consisting of three primary components:

1. **Forwarder:** Collects data from monitored systems and sends it to Splunk.
2. **Indexer:** Processes incoming data, creates searchable events, and stores them.
3. **Search Head:** Provides the interface through which analysts search and visualize indexed information.

These components work together to establish a centralized log monitoring and analysis environment.

### 1.1 Universal Forwarder – Data Collection

A **Splunk Forwarder** is a lightweight software agent installed on endpoints and servers that need to be monitored.

Its primary responsibility is to collect machine-generated data and transmit it to a Splunk Indexer.

The **Universal Forwarder** is designed to consume relatively few system resources. Its CPU and memory consumption depend on:

- Configured data inputs.
- Volume of incoming logs.
- Number of monitored sources.
- Data collection and forwarding activity.

#### Common Data Sources

- **Web Servers:** HTTP requests, web traffic, access logs, and error logs.
- **Windows Systems:** Windows Event Logs, PowerShell activity, and Sysmon events.
- **Linux Systems:** Authentication logs, system logs, and host-related records.
- **Database Servers:** Database connection requests, responses, and error records.

#### How It Works

1. The forwarder runs on a monitored endpoint or server.
2. It reads data from configured log sources.
3. It collects the generated records.
4. It forwards the information to the designated Splunk Indexer.
5. The indexer processes the incoming data.

**Example:** A Windows endpoint generates authentication events whenever users log in or attempt to access the system. A Universal Forwarder collects these events and forwards them to Splunk for centralized monitoring.

**SOC Relevance:** Forwarders allow security analysts to monitor multiple systems without manually accessing each endpoint to retrieve its logs.

### 1.2 Indexer – Data Processing and Storage

The **Splunk Indexer** processes incoming data and stores it in a searchable format.

It receives information from forwarders and converts incoming records into individual events that can be searched and analyzed.

#### Primary Responsibilities

- Receive incoming data from forwarders.
- Process and transform incoming information.
- Break incoming data into individual events.
- Extract and index important fields during ingestion.
- Store processed events for future searches.
- Make indexed information available to Search Heads.

#### Understanding Event Processing

When raw log data reaches the indexer, Splunk processes it into individual events.

For example, a server log containing multiple records can be separated into individual events, allowing analysts to investigate each activity independently.

Splunk indexes certain fields during ingestion. Additional fields can be extracted when a search is executed.

This distinction is important:

- **Index-time processing:** Information is processed and selected fields are indexed when data enters Splunk.
- **Search-time field extraction:** Additional fields are identified when an analyst searches the stored events.

Once the data has been processed and stored, the Search Head can retrieve relevant events.

**Example:** A firewall generates thousands of connection records. The indexer processes and stores these records, making them available for searches involving source IP addresses, destination IP addresses, ports, and connection activity.

**SOC Relevance:** The indexer makes large volumes of security telemetry searchable, allowing analysts to investigate historical activity and identify suspicious patterns.

### 1.3 Search Head – Investigation and Analysis

The **Search Head** is the interface used by analysts to search and investigate data stored in Splunk.

The primary search environment is provided through the **Search & Reporting App**.

Analysts interact with indexed events using **Search Processing Language (SPL)**, Splunk's query language.

#### Primary Responsibilities

- Execute searches against indexed data.
- Retrieve relevant events from indexers.
- Filter events using specific conditions.
- Extract and display field-value pairs.
- Perform statistical analysis.
- Generate reports and visualizations.
- Create dashboards for security monitoring.

#### Search Processing Language (SPL)

SPL is used to retrieve, filter, process, and analyze information stored in Splunk.

A search can identify specific events, extract relevant fields, calculate statistics, and transform raw information into meaningful results.

Example:

\`\`\`spl
index=main
\`\`\`

This search retrieves events stored in the main index.

Another example:

\`\`\`spl
index=main error
\`\`\`

This searches for events containing the term error within the specified index.

#### Search Execution Process

1. An analyst enters an SPL query in the Search Head.
2. The Search Head sends the search request to the relevant indexer or indexers.
3. The indexers retrieve matching events from their stored data.
4. The results are returned to the Search Head.
5. The Search Head presents the results to the analyst.

#### Data Visualization

The Search Head provides visualization capabilities that allow analysts to convert search results into graphical representations.

Common visualization formats include:

- Pie charts.
- Bar charts.
- Column charts.
- Tables.
- Statistical reports.

**Example:** An analyst searches firewall logs to identify the number of connections originating from different countries. The results can be displayed as a chart to make geographical traffic patterns easier to understand.

**SOC Relevance:** Search Heads provide analysts with the tools needed to investigate alerts, examine suspicious activity, identify patterns, and communicate findings through reports and dashboards.

### 1.4 How the Three Components Work Together

The three components form a complete data collection and investigation pipeline.

#### End-to-End Workflow

1. An endpoint, server, firewall, or application generates log records.
2. The Universal Forwarder collects records from configured sources.
3. The forwarder transmits the collected data to the Splunk Indexer.
4. The indexer processes incoming records and converts them into searchable events.
5. Processed events are stored in the appropriate index.
6. An analyst opens the Search Head and writes an SPL query.
7. The Search Head requests matching information from the indexer.
8. The indexer returns matching events.
9. The Search Head displays results as events, tables, reports, or visualizations.

#### Architecture Diagram

\`\`\`text
+-----------------------------+
|         DATA SOURCES        |
|                             |
| Windows | Linux | Firewall  |
| Web Server | Database       |
+--------------+--------------+
               |
               v
+-----------------------------+
|       UNIVERSAL             |
|        FORWARDER            |
|                             |
| Collects and forwards logs  |
+--------------+--------------+
               |
               v
+-----------------------------+
|          INDEXER            |
|                             |
| Processes incoming data     |
| Creates searchable events   |
| Stores indexed information  |
+--------------+--------------+
               |
               v
+-----------------------------+
|        SEARCH HEAD          |
|                             |
| SPL searches                |
| Event investigation         |
| Reports and dashboards      |
+--------------+--------------+
               |
               v
+-----------------------------+
|      SECURITY ANALYST       |
|                             |
| Detection and investigation |
+-----------------------------+
\`\`\`

**Memory Tip:**

- Forwarder = Collect and send.
- Indexer = Process and store.
- Search Head = Search and visualize.

---

## 2. Navigating the Splunk Interface

When accessing a Splunk instance, users are presented with its home interface.

The home screen provides access to applications, configuration settings, documentation, data ingestion options, and dashboards.

Understanding the interface helps analysts navigate the platform efficiently.

### 2.1 Splunk Bar

The **Splunk Bar** is the navigation panel located at the top of the interface.

It provides quick access to several platform-wide functions.

#### Available Options

**Messages**
- Displays system-level notifications and messages.
- Helps users remain informed about important platform updates.

**Settings**
- Provides access to Splunk configuration options.
- Allows administrators to manage instance settings.

**Activity**
- Displays information about running and completed search jobs.
- Allows users to monitor search execution and processing activity.

**Help**
- Provides access to tutorials, documentation, and assistance resources.

**Find**
- Allows users to search across the application interface.

#### Application Navigation

The Splunk Bar also provides a way to switch between installed Splunk applications without returning to the Apps Panel.

### 2.2 Apps Panel

The **Apps Panel** displays applications installed on the Splunk instance.

Splunk applications extend the platform's functionality by providing specialized interfaces and capabilities.

The default application available in a standard Splunk installation is:

**Search & Reporting**

This application provides the primary environment for:

- Searching indexed data.
- Writing SPL queries.
- Examining events.
- Creating reports.
- Generating visualizations.

Users can access installed applications through either the Apps Panel or application navigation options in the Splunk Bar.

### 2.3 Explore Splunk

The **Explore Splunk** section provides shortcuts to important platform resources.

**Add Data**
- Opens the data ingestion workflow.
- Allows users to upload files or configure other data inputs.

**Find More Apps**
- Provides access to additional Splunk applications.
- Allows users to extend their Splunk environment.

**Documentation**
- Provides access to technical documentation.
- Helps users understand platform functionality and configuration procedures.

These shortcuts are particularly useful when setting up a new Splunk environment.

### 2.4 Home Dashboard

The **Home Dashboard** provides a centralized location for viewing selected dashboards.

A dashboard presents information obtained from searches and reports in an organized visual format.

By default, the home dashboard may not contain any configured dashboards.

Users can:

- Select an existing dashboard through the dashboard selection dropdown.
- Browse available dashboards through the dashboard listing page.
- Create custom dashboards.
- Add dashboards to the home screen.
- Access personally created dashboards through the **Yours** tab.

#### Why Dashboards Matter in a SOC

Dashboards help analysts monitor security information without repeatedly executing individual searches.

A SOC dashboard might display:

- Authentication failures.
- Suspicious network connections.
- Endpoint security events.
- Firewall activity.
- Alert frequency.
- Security incidents over time.

Dashboards are useful for continuous monitoring and identifying unusual activity.

---

## 3. Data Ingestion and Supported Log Sources

### 3.1 Understanding Data Ingestion

**Data ingestion** is the process of collecting information from external sources and bringing it into a platform for processing, storage, and analysis.

Splunk supports different types of machine-generated data.

When information enters Splunk, it is processed and transformed into individual events that can be searched.

Common data sources include:

- Operating system event logs.
- Web server logs.
- Firewall logs.
- Network device logs.
- Application logs.
- Database logs.
- Authentication records.
- VPN connection logs.

These sources contain valuable information about user activity, system behavior, network communication, and potential security incidents.

### 3.2 Common Data Source Categories

#### Operating System Logs

Contain information about system activity, authentication, process execution, errors, and configuration changes.

Examples:
- Windows Event Logs.
- Linux system logs.
- Authentication logs.
- Sysmon events.

#### Network Device Logs

Record network communication and security-related activity.

Examples:
- Firewall traffic.
- Router events.
- Network connection records.
- VPN activity.

#### Web Server Logs

Contain information about requests made to web applications and servers.

Examples:
- HTTP requests.
- Client IP addresses.
- Requested URLs.
- Response status codes.
- Server errors.

#### Application Logs

Record events generated by software applications.

Examples:
- Application errors.
- Login activity.
- User actions.
- Application performance information.

#### Database Logs

Contain information about database operations and connections.

Examples:
- Database connection attempts.
- Query activity.
- Authentication failures.
- Database errors.

### 3.3 Why Log Ingestion Matters in Security Monitoring

Different systems generate different types of security information.

Analyzing these logs independently can make it difficult to understand what is happening across an entire environment.

Centralized ingestion allows Splunk to bring these records together for correlation and investigation.

**Example:**

Consider a suspicious authentication attempt against an organization's VPN.

An analyst might need to examine:

1. VPN connection records to identify the source IP address.
2. Authentication logs to determine whether the login succeeded.
3. Endpoint logs to identify subsequent activity.
4. Firewall records to examine related network communication.

When these records are available in Splunk, the analyst can investigate related activities through a centralized search environment.

---

## 4. Importing Log Files into Splunk

Splunk provides several methods for adding data to an instance.

One available method is the **Upload** option, which allows users to import files stored on their local machines.

This is useful when analyzing exported logs, sample datasets, and previously collected security telemetry.

### 4.1 Accessing the Data Upload Workflow

The data ingestion workflow can be accessed from the Splunk home screen.

The general process is:

1. Open the Splunk home interface.
2. Navigate to **Add Data**.
3. Select **Upload**.
4. Choose the log file from the local machine.
5. Configure the source type and input settings.
6. Review the configuration.
7. Complete the ingestion process.

### 4.2 Five Stages of File Ingestion

#### Stage 1: Select Source

The first stage involves selecting the file that needs to be ingested.

The user identifies the local log file and provides it to Splunk.

The selected file becomes the source of incoming data.

#### Stage 2: Select Source Type

A **Source Type** describes the format and structure of incoming data.

It helps Splunk understand how the data should be interpreted and processed.

Examples include:

- JSON.
- Syslog.
- CSV.
- Other supported structured and unstructured formats.

Selecting the correct source type is important because incorrect parsing can cause problems when extracting fields and searching events.

#### Stage 3: Input Settings

This stage allows users to configure how incoming data will be identified and stored.

**Index**

An index is a logical storage location in Splunk where events are organized.

It allows analysts to separate different categories of data and retrieve them efficiently.

Example:

\`\`\`text
vpn_logs
\`\`\`

This can be used as a dedicated index for VPN-related records.

**Host**

The host field identifies the system associated with incoming events.

It helps analysts determine which machine or device generated the recorded activity.

#### Stage 4: Review

Before completing ingestion, Splunk provides an opportunity to review the selected configuration.

The analyst should verify:

- Selected source file.
- Detected or configured source type.
- Destination index.
- Host information.
- Other input settings.

Reviewing these settings helps prevent incorrect data ingestion.

#### Stage 5: Done

The final stage completes the upload.

Splunk processes the uploaded information and makes the resulting events available for searching and analysis.

Once ingestion finishes, analysts can access the data through the Search & Reporting application.

---

## 5. Working with JSON-Based Log Data

### 5.1 Understanding JSON

**JavaScript Object Notation (JSON)** is a lightweight data-interchange format used to represent structured information.

JSON organizes information using key-value pairs.

Example:

\`\`\`json
{
    "UserName": "Maleena",
    "Source_ip": "107.14.182.38",
    "Source_Country": "France",
    "Action": "Login"
}
\`\`\`

In this example:

- `UserName` is a field name.
- `Maleena` is its corresponding value.
- `Source_ip` identifies the originating IP address.
- `Source_Country` identifies the geographical source.
- `Action` describes the recorded activity.

JSON is commonly used in application logs, APIs, cloud services, and security telemetry.

### 5.2 Newline-Delimited JSON (NDJSON)

**Newline-Delimited JSON (NDJSON)** is a format in which each line contains an independent JSON object.

Example:

\`\`\`json
{"UserName":"Maleena","Source_ip":"107.14.182.38","Action":"Login"}
{"UserName":"Alex","Source_ip":"107.3.206.58","Action":"Logout"}
{"UserName":"John","Source_ip":"192.168.1.10","Action":"Login"}
\`\`\`

Unlike a traditional JSON document containing one large object or array, NDJSON stores separate JSON records on individual lines.

This format is useful for log processing because each line can be treated as an independent event.

### 5.3 Importing NDJSON Correctly

When importing newline-delimited JSON data, Splunk should recognize the JSON structure and process each line as an individual event.

Recommended workflow:

1. Open **Add Data**.
2. Select **Upload**.
3. Choose the NDJSON file.
4. Allow Splunk to detect the JSON source type.
5. Verify the input configuration.
6. Select or create the destination index.
7. Complete the upload.
8. Open Search & Reporting.
9. Set the time picker to **All time** when investigating the complete imported dataset.

### 5.4 Understanding the Index

For VPN-related telemetry, a dedicated index can be created:

\`\`\`text
vpn_logs
\`\`\`

Using a dedicated index provides several benefits:

- Separates VPN records from unrelated data.
- Makes searches more targeted.
- Improves data organization.
- Simplifies investigation and reporting.
- Helps analysts manage different log sources.

### 5.5 Avoiding Duplicate Event Ingestion

Uploading the same log file repeatedly into the same index can cause duplicate events to appear.

For example:

- First upload: 1,000 events.
- Second upload: 1,000 additional events.
- Total searchable events: 2,000.

This can distort event counts, statistics, and investigation results.

**Recommended Practice:**

Upload a dataset once.

If the same dataset needs to be imported again for testing, use a new empty index and update the corresponding SPL searches to reference that index.

---

## 6. Extracting JSON Fields with SPL

### 6.1 Understanding Field Extraction

Splunk stores incoming information as searchable events.

However, when working with structured JSON data, field extraction is important because it allows analysts to search individual attributes instead of examining entire raw event messages.

Example:

\`\`\`json
{
    "UserName": "Maleena",
    "Source_ip": "107.14.182.38"
}
\`\`\`

An analyst may want to retrieve only events associated with a particular username or IP address.

### 6.2 The `spath` Command

The SPL command `spath` extracts fields from structured data, particularly JSON and XML.

Syntax:

\`\`\`spl
| spath
\`\`\`

It allows Splunk to interpret JSON content and expose its fields for use in searches and statistical operations.

Example:

\`\`\`spl
index=vpn_logs
| spath
\`\`\`

This retrieves events from the specified index and extracts available JSON fields.

Once the fields are available, analysts can filter events using their values.

### 6.3 Field-Value Searching

Splunk supports searching for events using specific field-value combinations.

General syntax:

\`\`\`spl
field_name="field_value"
\`\`\`

Example:

\`\`\`spl
UserName="Maleena"
\`\`\`

This identifies events in which the `UserName` field contains the specified value.

Field names must match the names extracted from the underlying data.

For JSON-based logs, capitalization and underscores should be checked carefully.

### 6.4 Combining Searches with Statistics

SPL commands can be combined to filter records and summarize results.

Example:

\`\`\`spl
index=vpn_logs
| spath
| search UserName="Maleena"
| stats count
\`\`\`

This search:

1. Selects events from the `vpn_logs` index.
2. Extracts fields from JSON records.
3. Filters events associated with the specified username.
4. Counts the matching events.

The result provides a numerical summary rather than displaying every matching event individually.

---

## 7. Essential SPL Commands for Log Investigation

### 7.1 Index Selection

**Command:**

\`\`\`spl
index=vpn_logs
\`\`\`

**Purpose:**

Retrieves events from the specified index.

**Security Use:**

Allows analysts to focus on a particular log source instead of searching unrelated datasets.

### 7.2 JSON Field Extraction – `spath`

**Command:**

\`\`\`spl
| spath
\`\`\`

**Purpose:**

Extracts fields from structured JSON or XML event data.

**Security Use:**

Makes attributes such as usernames, IP addresses, countries, and activity types available for filtering and analysis.

### 7.3 Event Filtering – `search`

**Command:**

\`\`\`spl
| search UserName="Maleena"
\`\`\`

**Purpose:**

Filters events based on specified search conditions.

**Security Use:**

Helps analysts isolate activities associated with a particular user, source address, or event attribute.

### 7.4 Statistical Analysis – `stats`

**Command:**

\`\`\`spl
| stats count
\`\`\`

**Purpose:**

Calculates statistical information from events.

The `count` function returns the number of records in the current result set.

**Security Use:**

Helps analysts quantify suspicious activity, authentication attempts, connection records, and other security events.

### 7.5 Extracting Unique Values – `values()`

**Command:**

\`\`\`spl
| stats values(UserName)
\`\`\`

**Purpose:**

Returns the distinct values present in a specified field.

**Security Use:**

Allows analysts to identify which users are associated with a particular activity or network address.

### 7.6 Assigning Output Field Names – `as`

**Command:**

\`\`\`spl
| stats values(UserName) as UserName count
\`\`\`

**Purpose:**

The `as` keyword assigns an alias to a field or statistical result.

**Security Use:**

Makes search output easier to understand and organize.

### 7.7 Excluding Values with `!=`

**Command:**

\`\`\`spl
Source_Country!="France"
\`\`\`

**Purpose:**

Filters out events where the specified field matches the given value.

**Security Use:**

Helps analysts investigate activity originating outside a particular country.

**Important:** Missing-field behavior and null values should be considered when interpreting exclusion searches. A filter using `!=` should not automatically be treated as proof that every event has a known country value.

---

## 8. Practical SPL Investigation Patterns

The following searches demonstrate common techniques for validating and analyzing JSON-based VPN logs.

### 8.1 Counting All Events in an Index

\`\`\`spl
index=vpn_logs
| stats count
\`\`\`

**Explanation:**

- `index=vpn_logs` selects the VPN log dataset.
- `stats count` calculates the total number of matching events.

**Purpose:**

Provides a basic validation check to determine whether events were successfully ingested.

### 8.2 Identifying Activity Associated with a Username

\`\`\`spl
index=vpn_logs
| spath
| search UserName="Maleena"
| stats count
\`\`\`

**Explanation:**

- Selects the VPN index.
- Extracts JSON fields.
- Filters events associated with the specified username.
- Calculates the number of matching records.

**Purpose:**

Helps analysts investigate activity associated with a particular account.

### 8.3 Identifying Users Associated with a Source IP

\`\`\`spl
index=vpn_logs
| spath
| search Source_ip="107.14.182.38"
| stats values(UserName) as UserName count
\`\`\`

**Explanation:**

- Searches the VPN log index.
- Extracts structured JSON fields.
- Filters events originating from the specified IP address.
- Returns the distinct usernames associated with the address.
- Counts the matching events.

**Purpose:**

Helps analysts determine which accounts are associated with a particular network source.

This technique can be useful when investigating suspicious IP addresses and identifying potentially affected accounts.

### 8.4 Excluding Activity from a Specific Country

\`\`\`spl
index=vpn_logs
| spath
| search Source_Country!="France"
| stats count
\`\`\`

**Explanation:**

- Retrieves VPN events.
- Extracts JSON fields.
- Excludes records whose `Source_Country` value is `France`.
- Counts the remaining matching events.

**Purpose:**

Helps analysts examine activity originating from locations other than a specified country.

**Investigation Consideration:**

Geographical information should be treated as contextual evidence rather than definitive proof of a user's physical location. VPN services, proxies, and geolocation inaccuracies can affect country attribution.

### 8.5 Counting Connections from a Specific IP Address

\`\`\`spl
index=vpn_logs
| spath
| search Source_ip="107.3.206.58"
| stats count
\`\`\`

**Explanation:**

- Searches the VPN log index.
- Extracts the JSON fields.
- Filters events associated with the specified source IP.
- Calculates the total number of matching records.

**Purpose:**

Helps analysts measure how frequently a particular source address appears in the collected VPN telemetry.

---

## 9. SOC Investigation Applications

Splunk provides several capabilities that are valuable during security monitoring and incident investigation.

### 9.1 User Activity Investigation

Analysts can search authentication records to identify activity associated with specific user accounts.

Useful investigation attributes include:

- Username.
- Source IP address.
- Authentication activity.
- Event frequency.
- Geographical information.

### 9.2 IP Address Investigation

Source IP addresses can be used to group and examine network activity.

Analysts may investigate:

- Repeated connection attempts.
- Unusual source locations.
- Multiple accounts accessed from one address.
- Suspicious connection patterns.
- Activity associated with known malicious infrastructure.

### 9.3 Geographical Activity Analysis

Country-related fields can help analysts understand the geographical distribution of network activity.

Unexpected geographical patterns may provide useful investigation leads.

However, geographical information alone is insufficient to establish malicious intent.

### 9.4 Event Frequency Analysis

Statistical commands such as `stats count` allow analysts to measure the frequency of particular activities.

For example, a high number of authentication failures from one source IP may indicate:

- Password guessing.
- Brute-force activity.
- Automated authentication attempts.
- Misconfigured applications.
- Legitimate but unsuccessful user activity.

Additional investigation is required before classifying the behavior as malicious.

### 9.5 Centralized Visibility

One of the major advantages of Splunk is the ability to analyze information from different systems within a centralized environment.

This helps SOC analysts connect related events and develop a broader understanding of suspicious activities.

---

## 10. Operational Best Practices

### Data Ingestion

- Select the correct source type for incoming data.
- Verify that events are being stored in the intended index.
- Use meaningful index names.
- Confirm that the associated host information is accurate.
- Avoid repeatedly uploading identical datasets into the same index.

### Search and Analysis

- Specify the correct index before executing searches.
- Use an appropriate time range.
- Apply `spath` when JSON fields are not automatically available.
- Verify field names and capitalization.
- Use statistical commands to summarize large datasets.
- Validate search results before drawing conclusions.

### Security Investigation

- Do not rely on a single field when investigating suspicious activity.
- Correlate usernames, source IPs, timestamps, and related events.
- Treat geographical information as supporting context.
- Investigate unusual patterns rather than automatically classifying them as attacks.
- Preserve relevant event information for further analysis.

---

## 11. Quick Revision Cheatsheet

### Splunk Architecture

| Component | Primary Responsibility |
|---|---|
| Universal Forwarder | Collects and forwards data |
| Indexer | Processes, indexes, and stores events |
| Search Head | Searches, analyzes, and visualizes data |

### Interface Components

| Interface Element | Function |
|---|---|
| Splunk Bar | Global navigation and platform options |
| Messages | Displays notifications |
| Settings | Configures Splunk |
| Activity | Monitors search jobs |
| Help | Provides documentation and tutorials |
| Find | Searches within the application |
| Apps Panel | Displays installed applications |
| Explore Splunk | Provides shortcuts for adding data and accessing resources |
| Home Dashboard | Displays selected dashboards |

### Data Ingestion Stages

1. Select Source.
2. Select Source Type.
3. Configure Input Settings.
4. Review Configuration.
5. Complete Upload.

### Important Concepts

- **Forwarder:** Lightweight agent responsible for data collection and forwarding.
- **Indexer:** Processes incoming data and stores searchable events.
- **Search Head:** Interface for searching and analyzing indexed data.
- **SPL:** Search Processing Language used to query and process information.
- **Index:** Logical storage location for Splunk events.
- **Source Type:** Describes the format and structure of incoming data.
- **Host:** Identifies the system associated with an event.
- **Data Ingestion:** Process of bringing external data into Splunk.
- **JSON:** Structured data format based on key-value pairs.
- **NDJSON:** Format containing one independent JSON object per line.
- **spath:** Extracts fields from structured JSON or XML data.
- **stats:** Performs statistical calculations on search results.
- **values():** Returns distinct values from a field.
- **search:** Filters events according to specified conditions.

### Essential SPL Syntax

**Select an index:**

\`\`\`spl
index=vpn_logs
\`\`\`

**Extract JSON fields:**

\`\`\`spl
| spath
\`\`\`

**Filter by username:**

\`\`\`spl
| search UserName="Maleena"
\`\`\`

**Filter by source IP:**

\`\`\`spl
| search Source_ip="107.14.182.38"
\`\`\`

**Exclude a country:**

\`\`\`spl
| search Source_Country!="France"
\`\`\`

**Count matching events:**

\`\`\`spl
| stats count
\`\`\`

**Retrieve distinct usernames:**

\`\`\`spl
| stats values(UserName)
\`\`\`

**Rename a statistical output field:**

\`\`\`spl
| stats values(UserName) as UserName count
\`\`\`

### Key Mental Model

\`\`\`text
DATA SOURCES
     |
     v
FORWARDER
Collects and sends logs
     |
     v
INDEXER
Processes and stores events
     |
     v
SEARCH HEAD
Executes SPL queries
     |
     v
ANALYST
Investigates and interprets results
\`\`\`

**Remember:** Splunk turns machine-generated data into searchable security information. Forwarders collect the telemetry, indexers process and store it, and Search Heads give analysts the ability to investigate that information through SPL, reports, and dashboards.
