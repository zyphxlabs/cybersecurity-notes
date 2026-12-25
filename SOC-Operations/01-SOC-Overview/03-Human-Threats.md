# Human Threats

## 1. Human Attack Surface

- The human attack surface consists of employees, contractors, administrators, and other people who can access an organization's systems or information.
- Attackers target people to obtain credentials, sensitive information, financial access, or an initial foothold inside a network.
- Compromising a single employee account can provide access to email, internal applications, cloud services, or corporate infrastructure.
- High-value targets include IT administrators, finance employees, HR personnel, and executives because of their privileges or access to sensitive information.

## 2. Social Engineering

- Social engineering is the manipulation of people into performing actions that benefit an attacker.
- Instead of exploiting a software vulnerability, attackers exploit human trust, emotions, and decision-making.

### Common Psychological Triggers

- **Authority:** Pretending to be a manager, executive, or IT administrator.
- **Urgency:** Creating pressure to make someone act without verification.
- **Fear:** Threatening account suspension, financial loss, or disciplinary action.
- **Curiosity:** Using interesting documents, links, or unexpected information.
- **Trust:** Impersonating a familiar person or legitimate organization.

### Common Social Engineering Techniques

- Phishing emails and messages.
- Telephone-based impersonation (vishing).
- SMS-based phishing (smishing).
- Fake technical support requests.
- Fraudulent job offers and recruitment messages.
- Physical access manipulation and malicious USB devices.
- Insider threats involving individuals with legitimate organizational access.

## 3. Common Human-Targeted Attacks

### Phishing

- Fraudulent communication designed to trick recipients into revealing information, opening malicious files, or visiting attacker-controlled websites.
- Common objectives:
  - Stealing usernames and passwords.
  - Capturing authentication tokens.
  - Delivering malware.
  - Redirecting financial transactions.
- Common indicators:
  - Unexpected attachments or links.
  - Lookalike domains.
  - Unusual sender addresses.
  - Requests for credentials or sensitive information.
  - Unexpected urgency or unusual communication patterns.

### Malware Distribution

- Attackers disguise malicious software as legitimate applications, documents, updates, or downloads.
- Common delivery methods:
  - Fake software download websites.
  - Malicious email attachments.
  - Search engine manipulation (SEO poisoning).
  - Fake CAPTCHA verification pages.
  - Malicious QR codes.
- Execution can establish persistence, steal information, or provide remote access to an attacker.

### Deepfake Attacks

- AI-generated or manipulated audio and video used to imitate real individuals.
- Attackers can impersonate executives, employees, or business partners.
- Common objectives include fraudulent payments, credential disclosure, and unauthorized access.
- Voice or video identity alone should not be treated as sufficient proof of authenticity.

### Impersonation

- An attacker pretends to be a trusted individual or organization.
- Common examples:
  - Fake IT support requesting account credentials.
  - Impersonated executives requesting urgent payments.
  - Fraudulent vendors requesting bank-detail changes.
- Verification should use an independently established communication channel.

## 4. Prevention and Detection

Effective defense combines preventive security controls with continuous monitoring and incident detection.

### Prevention (Mitigation)

- **Email Security:** Filter spam, malicious attachments, suspicious links, and spoofed messages.
- **Antivirus / EDR:** Detect and block malicious files, processes, and endpoint activity.
- **Security Awareness:** Train employees to recognize phishing and suspicious requests.
- **MFA:** Reduce the risk of account compromise through stolen passwords.
- **Identity Verification:** Require independent verification for sensitive requests and financial transactions.
- **Least Privilege:** Limit the access available to individual accounts.
- **Application Control:** Restrict execution of unauthorized applications.

### Detection

Preventive controls cannot stop every attack. SOC monitoring helps identify suspicious activity that bypasses those controls.

Important detection opportunities include:

- Multiple failed authentication attempts.
- Successful login from an unusual location or device.
- Unexpected MFA requests or authentication changes.
- Suspicious email links or attachments.
- Execution of unusual applications or scripts.
- Unexpected downloads followed by suspicious process activity.
- Unusual outbound network connections.
- Abnormal access to sensitive files or business applications.
- Unexpected changes to account permissions.

## 5. SOC Analyst Responsibilities

When a human-targeted attack is suspected, an L1 analyst should:

1. **Identify:** Recognize suspicious emails, authentication events, endpoint activity, or user reports.
2. **Validate:** Examine available logs, alerts, sender information, URLs, and affected accounts.
3. **Correlate:** Connect related email, identity, endpoint, and network events.
4. **Assess Impact:** Determine whether the user clicked a link, opened an attachment, executed malware, or disclosed credentials.
5. **Escalate:** Forward confirmed or potentially serious incidents to the appropriate security team.
6. **Contain:** Follow approved procedures for account disabling, session revocation, endpoint isolation, or email removal.
7. **Document:** Record evidence, affected assets, timestamps, findings, and actions taken.

## 6. Key Security Distinctions

- **Social Engineering vs. Technical Exploitation:** Social engineering manipulates people; technical exploitation abuses weaknesses in systems or software.
- **Phishing vs. Malware:** Phishing is a delivery and deception technique; malware is malicious software that may be delivered through phishing.
- **Mitigation vs. Detection:** Mitigation reduces the likelihood or impact of attacks; detection identifies suspicious activity that occurs despite preventive controls.
- **Antivirus vs. EDR:** Antivirus primarily focuses on detecting and blocking malicious files and activity; EDR provides broader endpoint monitoring, investigation, and response capabilities.
- **Insider Threat vs. External Threat:** Insider threats originate from people with legitimate organizational access, while external threats originate outside the organization.

## Memory Summary

- People are part of an organization's attack surface.
- Social engineering exploits human psychology rather than relying exclusively on technical vulnerabilities.
- Phishing, impersonation, deepfakes, and malicious downloads are common attack methods.
- Prevention reduces exposure, but detection remains necessary.
- SOC analysts investigate suspicious user, identity, email, endpoint, and network activity.
- Successful defense requires both security controls and an effective incident response process.
