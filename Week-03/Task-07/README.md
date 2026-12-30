# Week 03 — Task 07: Common Attacks and Vulnerabilities

## Assigned TryHackMe rooms

1. **[Common Attacks (FREE)](https://tryhackme.com/room/commonattacks)**
2. **[Vulnerabilities 101 (FREE)](https://tryhackme.com/room/vulnerabilities101)**

## Task objective

Understand how attackers target people, accounts, devices, applications, and networks. Learn the basic language of vulnerabilities, how security weaknesses are rated and researched, and how defenders can reduce risk. These notes explain the concepts in original, beginner-friendly wording and focus on defensive understanding.

---

# Part A — TryHackMe: Common Attacks

## 1. Social engineering

Social engineering is an attack that manipulates people instead of directly attacking a technical weakness. The attacker tries to influence someone into revealing information, approving an action, opening a file, or providing access.

Common manipulation methods include:
- **Urgency:** claiming that an account will be closed unless the user acts immediately.
- **Authority:** pretending to be a manager, bank, IT support worker, or government representative.
- **Fear:** warning about a security problem to make the victim react without checking.
- **Curiosity or reward:** offering an unexpected prize, document, or opportunity.
- **Trust:** impersonating a known person or organisation.

A well-known lesson from the Stuxnet case is that removable media can be used to introduce malicious software into networks that are not directly connected to the internet. The defensive lesson is to control removable media and never connect unknown USB devices to work systems.

**Defensive practices:** verify unusual requests using a separate trusted channel, follow identity-verification procedures, report suspicious messages, restrict removable media, and train staff to recognise manipulation.

## 2. Phishing

Phishing is a form of social engineering in which a person receives a deceptive email, text, message, phone call, or website link. The attacker tries to make the victim visit a fake website, disclose credentials, open a malicious attachment, or perform another unsafe action.

### Common phishing categories

| Type | Description | Example |
|---|---|---|
| General phishing | Broad messages sent to many people without selecting one specific victim. | A fake delivery notification sent to many email addresses. |
| Spear phishing | A tailored message aimed at a particular person or small group. | A message written to look relevant to an employee's department. |
| Whaling | Highly targeted phishing aimed at senior or high-value individuals. | A fake urgent payment request impersonating an executive. |

### Typical phishing sequence

1. A deceptive message reaches a potential victim.
2. The recipient is encouraged to open a link or attachment.
3. A fake page or malicious content asks the victim to take an action.
4. The victim may disclose credentials or run unsafe content.
5. The attacker may attempt to misuse the information or access gained.

### Warning signs

- Sender address does not match the organisation it claims to represent.
- Unexpected urgency, threats, or unusual payment requests.
- Links whose destination does not match the visible text.
- Unexpected attachments or requests to enable macros.
- Spelling, branding, or language that seems inconsistent.
- A login page asking for information that should not be requested.

**Defence:** inspect the sender and link destination, avoid unexpected attachments, use MFA, report suspicious messages, and access important services through a known bookmark or official app rather than a message link.

## 3. Malware and ransomware

Malware means malicious software intended to perform unauthorised or harmful actions. It may steal information, damage files, monitor activity, or give an attacker remote control.

Some malware communicates with an external **command-and-control (C2)** service. This communication can allow an operator to send instructions or receive information from an infected device.

**Ransomware** is malware that makes data unavailable, commonly by encrypting files, and demands payment. It can affect individual devices and spread its impact to shared resources or business systems.

### Malware categories

| Type | Basic behaviour | Possible defensive signs |
|---|---|---|
| Virus | Attaches to another file or program and runs when the host is executed. | Unexpected file changes or endpoint protection alerts. |
| Worm | Can spread between systems with limited user involvement. | Unusual device-to-device traffic or rapid spread. |
| Trojan | Pretends to be legitimate software while performing hidden actions. | Unapproved installation or unexpected process activity. |
| Ransomware | Makes files or systems unavailable and demands payment. | Many files modified rapidly, unfamiliar extensions, ransom messages. |
| Spyware | Secretly gathers information about a user or device. | Unusual data collection or unexpected outbound traffic. |
| Keylogger | Records keyboard input, potentially capturing sensitive information. | Suspicious input-monitoring behaviour or endpoint alerts. |
| Rootkit | Attempts to hide malicious activity and maintain privileged access. | Unexpected driver activity or security tools being disabled. |
| Bot malware | Allows a device to be controlled as part of a group of infected devices. | Repeated connections to unfamiliar external infrastructure. |

### Ransomware prevention and response awareness

- Keep operating systems and applications patched.
- Maintain protected backups and test restoration.
- Use updated endpoint protection.
- Restrict administrator permissions.
- Avoid unknown downloads, links, and removable media.
- If ransomware is suspected, follow the organisation's incident-response plan and contact the authorised security team immediately. Do not independently delete evidence, negotiate with an attacker, or take disruptive actions outside your authority.

## 4. Passwords and authentication

Passwords protect accounts, but weak or reused passwords make accounts easier to compromise.

### Password security principles

- Use long, unique passwords for each service.
- Avoid names, birthdays, predictable patterns, and details that can be found publicly.
- Never share passwords or store them in visible places.
- Use an approved password manager to create and store unique credentials.
- Change exposed credentials promptly and check for reuse on other services.

### Common password attack concepts

| Attack | Explanation |
|---|---|
| Brute force | Repeatedly tries possible passwords until one works or the system blocks attempts. |
| Dictionary attack | Tries likely passwords from a prepared list. |
| Wordlist mutation | Uses common words with predictable additions or substitutions. |
| Credential stuffing | Tries username/password pairs exposed in one breach against other services. |

Local password guessing works against a stolen password-hash file, while remote guessing sends authentication attempts to a live service. Credential stuffing relies on credentials exposed elsewhere. Defenders can monitor repeated failures, unusual login patterns, and successful logins after a burst of failures.

## 5. Multi-factor authentication and password managers

**Multi-factor authentication (MFA)** requires more than one kind of proof to confirm identity. For example, a password may be combined with an authenticator-app approval or a hardware security key.

MFA helps because a stolen password alone may not be enough to access the account. Stronger phishing-resistant methods, such as passkeys or hardware security keys where supported, provide better protection against fake login pages than codes that can be typed into a phishing site.

A **password manager** stores unique passwords in an encrypted vault and can generate strong passwords. Protect the vault with a strong master password and MFA where available. Use only a trusted manager approved for the environment.

## 6. Public network safety

Public Wi-Fi may be shared by many unknown users and may not provide the same level of trust as a managed private network. A user should not assume that every network with a familiar name is genuine.

**Risks include:** connecting to a fake hotspot, exposure on poorly secured networks, and visiting fake websites that imitate legitimate services.

**Safer habits:**
- Confirm the network name with the venue or responsible staff.
- Prefer mobile data or a trusted network for sensitive activity.
- Use HTTPS and pay attention to browser certificate warnings.
- Avoid installing unexpected certificates or configuration profiles.
- Disable automatic connection to open Wi-Fi networks.
- Use an organisation-approved VPN when required by policy.

## 7. Backups — the 3-2-1 rule

Backups provide a way to restore information after accidental deletion, hardware failure, ransomware, or another incident.

The **3-2-1 rule** is a common backup strategy:
- Keep at least **three copies** of important data, counting the working copy.
- Store copies on **two different types of storage**.
- Keep **one copy off-site** or otherwise separate from the primary location.

Backups should be protected from unauthorised access and ransomware. Test restoration regularly; a backup that cannot be restored is not a reliable recovery plan. Offline or immutable copies can help protect backup data from being changed by an attacker.

## 8. Updates and patches

Software updates can fix security weaknesses, correct bugs, and improve stability. An unpatched application may remain vulnerable even when a fix is publicly available.

A basic patch-management process includes:
1. Maintain an inventory of operating systems and applications.
2. Monitor vendor security advisories.
3. Prioritise updates based on severity, exposure, and business risk.
4. Test important updates where appropriate.
5. Deploy updates within the organisation's maintenance process.
6. Verify installation and record exceptions.

Do not download updates from random pop-ups or unofficial websites. Use the vendor's official update mechanism or the organisation's managed software process.

## 9. Common Attacks — SOC detection summary

| Area | Possible indicator | Useful defensive follow-up |
|---|---|---|
| Phishing | User reports a suspicious message or clicks an unusual link. | Review email security records, URL reputation, and subsequent sign-ins. |
| Password attacks | Repeated authentication failures. | Group events by account, source, and time; check for later successful access. |
| Malware | Unknown executable or suspicious process behaviour. | Review endpoint alerts, process history, file details, and network connections. |
| C2 activity | Repeated outbound connections to an unfamiliar destination. | Correlate DNS, proxy, firewall, and endpoint telemetry. |
| Ransomware | Rapid file changes and unusual file extensions. | Follow incident procedures, identify affected devices, and protect backups. |
| Unpatched software | Outdated exposed application or operating system. | Confirm asset version, vendor advisory, exposure, and patch status. |

---

# Part B — TryHackMe: Vulnerabilities 101

## 1. What is a vulnerability?

A vulnerability is a weakness in the design, implementation, configuration, or behaviour of a system or application. If an attacker can take advantage of it, the weakness may allow unauthorised access, data exposure, service disruption, or other harmful actions.

Important related terms:

- **Threat:** something that could cause harm.
- **Vulnerability:** a weakness that could be used to cause harm.
- **Exploit:** a technique or code that takes advantage of a vulnerability.
- **Risk:** the possibility and impact of harm, taking the environment into account.
- **Patch:** an update that fixes a software problem or security weakness.

### Broad vulnerability categories

| Category | Explanation | Example |
|---|---|---|
| Operating system | A weakness in the OS or its configuration. | A flaw that could allow a user to gain higher permissions. |
| Application logic | A weakness in how an application makes decisions or handles a workflow. | A login or access-control check can be bypassed. |
| Configuration | An insecure setting or unnecessary exposure. | A service is accessible to users who do not need it. |
| Software implementation | A coding flaw in an application or service. | Unsafe handling of user input. |

A vulnerability's category helps describe where the weakness exists. The impact depends on what an attacker can do and which systems or data are affected.

## 2. Identifying software and version information

Software often displays a product name and version number. This information helps administrators maintain systems, but exposing it publicly can also help an attacker identify outdated software.

For example, if a web service reveals its product and version, a security researcher can compare that information with vendor advisories and vulnerability databases.

This is called **version disclosure**. It is an information-disclosure weakness because the service reveals details that may help someone select further research or attacks.

**Defensive measures:**
- Avoid unnecessary software banners and detailed version disclosure.
- Keep public-facing applications updated.
- Do not rely on hiding version numbers as the only defence.
- Inventory software and compare versions with vendor security advisories.
- Restrict administrative interfaces and unnecessary services.

## 3. Scoring vulnerabilities — CVSS and VPR

A vulnerability score helps organisations compare and prioritise weaknesses. A score is not a complete decision by itself; real risk also depends on exposure, asset importance, available mitigations, and whether exploitation is occurring.

### CVSS

The **Common Vulnerability Scoring System (CVSS)** is an open framework for describing the technical severity of vulnerabilities. It considers factors such as:
- How an attacker might reach the vulnerable component.
- Whether special access or user interaction is required.
- The effect on confidentiality, integrity, and availability.

CVSS scores are commonly expressed on a 0–10 scale. The score helps communicate severity consistently, but an organisation should still consider its own environment.

### VPR

**Vulnerability Priority Rating (VPR)** is a risk-prioritisation approach associated with Tenable. It aims to help organisations prioritise vulnerabilities based on risk context rather than relying only on a static technical severity score.

### CVSS compared with VPR

| Framework | Main purpose | How to use it |
|---|---|---|
| CVSS | Standardised technical severity assessment. | Understand and communicate the technical severity of a vulnerability. |
| VPR | Risk-oriented prioritisation. | Help decide which vulnerabilities deserve attention first in a particular environment. |

Neither score should replace asset-owner judgement, patch policy, or investigation of active exploitation.

## 4. Vulnerability research databases

Security professionals use trusted databases to research known vulnerabilities, affected products, severity information, and available references.

| Resource | What it provides | How it helps |
|---|---|---|
| CVE List | Common identifiers for publicly disclosed vulnerabilities. | Provides a consistent ID to reference a vulnerability. |
| NVD (National Vulnerability Database) | Enriched vulnerability information, including CVSS data and affected-product references where available. | Helps research severity and affected versions. |
| Exploit Database (Exploit-DB) | Public archive of exploit information and security research. | Helps authorised researchers understand whether public exploit material exists. |
| Vendor security advisories | Product-specific information from the software maker. | Confirms affected versions, fixes, and recommended actions. |

### A safe research workflow

1. Identify the product and exact version from an authorised asset.
2. Confirm the product name and version are accurate.
3. Search the CVE List or NVD for relevant vulnerability records.
4. Read the vendor advisory to verify affected versions and available fixes.
5. Review severity and exposure in the context of the organisation.
6. Check whether the asset is actually vulnerable; do not assume a product match proves exploitability.
7. Document the finding, evidence, impact, and recommended remediation.

A CVE identifier is a reference, not proof that every installation is affected. Product editions, configuration, patches, and backported fixes can change the result.

## 5. Finding a vulnerability through version disclosure

The room demonstrates how learning an application's name and version can support vulnerability research. The key idea is:

1. Observe the application information exposed by an authorised test target.
2. Record the product name and exact version.
3. Research that version using trusted vulnerability resources.
4. Check whether the reported weakness applies to the exact version and configuration.
5. Confirm the vendor's recommended fix or mitigation.

The important learning point is that version disclosure can make research easier for an attacker. Defenders should reduce unnecessary information exposure and, more importantly, keep software patched.

## 6. ACKme application assessment — learning summary

The room includes a guided, intentionally vulnerable application exercise that demonstrates how a tester can investigate an application weakness in an authorised lab.

A responsible assessment follows a structured process:
- Understand the scope and rules of engagement.
- Observe the application and identify its exposed functionality.
- Record relevant evidence and the suspected weakness.
- Validate the issue only within the authorised training environment.
- Understand the impact and document the result.
- Recommend a fix and verify that the weakness has been addressed.

The purpose of the exercise is to connect vulnerability research with a practical assessment. Do not test the same techniques against real websites or systems without explicit permission.

## 7. Vulnerability remediation and prioritisation

When a weakness is confirmed, remediation may include:
- Applying the vendor's security patch.
- Upgrading to a supported version.
- Changing an insecure configuration.
- Restricting access to the affected service.
- Disabling unnecessary functionality.
- Adding monitoring or compensating controls while a permanent fix is planned.

Prioritise based on technical severity, whether the system is exposed, the value of the affected asset, exploit availability, evidence of active exploitation, and the feasibility of mitigation.

## 8. SOC and security-team detection opportunities

| Observation | Why it matters | Follow-up |
|---|---|---|
| Old software version | May contain known weaknesses. | Check asset inventory and vendor advisories. |
| Unexpected service exposure | Increases the reachable attack surface. | Confirm business need and restrict access if unnecessary. |
| Repeated suspicious web requests | May indicate probing or attempted exploitation. | Review web, WAF, application, and network logs. |
| Unusual application errors | Could be caused by malformed or unexpected input. | Correlate timestamps and request details with application logs. |
| Unexpected privilege change | May indicate exploitation or misuse. | Review identity and operating-system audit events. |

---

# Key Learning Outcomes

After studying these two rooms, a learner should be able to:

1. Explain social engineering and recognise common phishing approaches.
2. Describe malware, ransomware, and command-and-control at a high level.
3. Explain password attacks and the value of MFA and password managers.
4. Describe safe public-network habits, backups, and patching.
5. Define threat, vulnerability, exploit, and risk.
6. Explain the difference between CVSS and VPR.
7. Identify the purpose of CVE, NVD, Exploit-DB, and vendor advisories.
8. Explain how software version disclosure can support vulnerability research.
9. Describe a safe, authorised vulnerability-assessment workflow.
10. Identify useful detection clues and recommend basic defensive controls.

## References

- [TryHackMe — Common Attacks](https://tryhackme.com/room/commonattacks)
- [TryHackMe — Vulnerabilities 101](https://tryhackme.com/room/vulnerabilities101)
- [National Vulnerability Database (NVD)](https://nvd.nist.gov/)
- [CVE Program](https://www.cve.org/)
- [Exploit Database](https://www.exploit-db.com/)

## Progress and evidence

**Status:** Study notes added. Update this section after completing both TryHackMe rooms.

Add your own:
- Completion screenshots.
- Answers to room questions, where appropriate.
- Notes from practical exercises.
- Any observations from the authorised lab.

**Integrity note:** This write-up is an original learning summary, not a claim that the rooms have been completed. Practical answers, flags, and machine-specific observations should be recorded only after you personally complete the relevant exercises.
