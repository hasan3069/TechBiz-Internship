# Task 05 — Investigating Windows

**Platform:** TryHackMe  
**Room:** [Investigating Windows](https://tryhackme.com/room/investigatingwindows)  
**Focus:** Windows host investigation, account activity, scheduled tasks, persistence, event logs, credential theft indicators, network connections, web shells, firewall rules, and DNS poisoning.

## 1. Introduction

In this room, the learner investigates a Windows machine that shows signs of compromise. The goal is to examine system information and artefacts, identify suspicious changes, and build an understanding of what an attacker may have done.

This type of work is part of **Digital Forensics and Incident Response (DFIR)**. A responder should collect evidence, preserve useful details, compare timestamps, and avoid making conclusions from a single suspicious item.

## 2. Start with Basic System Information

Before investigating suspicious activity, identify the Windows environment.

Useful information includes:

- Windows edition and version.
- Hostname.
- Current user.
- Local user accounts.
- Local administrator group membership.
- Network configuration.

Useful Command Prompt commands:

```cmd
hostname
whoami
winver
systeminfo
ipconfig /all
net user
net localgroup Administrators
```

To inspect an individual local account:

```cmd
net user <username>
```

The output can include account status, group membership, and the last logon field. The available information depends on the account and system.

**Investigation tip:** Do not assume that an account is malicious only because its name is unfamiliar. Check when it was created, its group membership, its logon history, and whether it is expected in the environment.

## 3. Investigate User Accounts and Privileges

Attackers may create accounts or change group membership to maintain access or obtain additional privileges.

Useful commands:

```cmd
net user
net localgroup Administrators
net user <username>
```

What to check:

- Accounts that are unfamiliar or unexpected.
- Accounts with administrator privileges.
- Accounts that are disabled or unexpectedly enabled.
- Last logon information.
- Unexpected changes to local groups.

An account in the local Administrators group has powerful permissions on the machine. Verify whether each member is authorised.

## 4. Use Event Viewer to Investigate Logons

Windows records security activity in the Security event log.

Open Event Viewer:

```cmd
eventvwr.msc
```

Navigate to:

```text
Event Viewer
  → Windows Logs
    → Security
```

Use **Filter Current Log** to search for relevant Event IDs.

| Event ID | Meaning | Why it matters |
|---|---|---|
| 4624 | An account was successfully logged on. | Helps identify successful access. |
| 4625 | An account failed to log on. | Helps investigate failed authentication and possible password guessing. |
| 4672 | Special privileges were assigned to a new logon. | Helps identify logons that received sensitive privileges. |
| 4720 | A user account was created. | Helps identify unexpected account creation. |
| 4728 | A member was added to a security-enabled global group. | Helps identify group membership changes. |

### Understanding Event ID 4624

A 4624 event records a successful logon. Review the account name, timestamp, logon type, and source information where available.

### Understanding Event ID 4625

A 4625 event records a failed logon. Review:

- Account Name
- Account Domain
- Logon Type
- Workstation Name
- Source Network Address
- Failure Reason
- Status and Sub Status
- Time Created

Common logon types include:

| Logon Type | Meaning |
|---|---|
| 2 | Interactive logon, usually at the local console. |
| 3 | Network logon. |
| 5 | Service logon. |
| 10 | Remote Interactive logon, commonly Remote Desktop. |

Several failed logons for one account may indicate password guessing, but they can also result from a user mistyping a password or an application using old credentials. Correlate the events with source addresses, timestamps, and any later successful logon.

### Understanding Event ID 4672

This event indicates that a new logon was assigned special privileges. It is useful during an investigation, but it is not proof of malicious activity by itself. Administrators and legitimate system processes can also generate it.

## 5. Investigate Scheduled Tasks

Windows Task Scheduler can run programs or scripts automatically at a configured time or trigger. Attackers may abuse scheduled tasks to run unwanted code repeatedly or maintain persistence.

Open Task Scheduler:

```cmd
taskschd.msc
```

Then:

1. Select **Task Scheduler Library**.
2. Review task names and folders.
3. Look for unfamiliar or misleading task names.
4. Open a suspicious task.
5. Review the **Triggers** tab to understand when it runs.
6. Review the **Actions** tab to identify the program or script it executes.
7. Check the task's author, creation details, and run history where available.

The most important evidence is the actual action and file path, not just the task's display name. A harmless-looking task name can execute a suspicious script.

## 6. Check Startup Persistence

Windows provides startup locations that allow programs to run automatically when the system starts or a user signs in. Attackers may abuse these locations to maintain persistence.

One registry location to inspect is:

```text
HKEY_LOCAL_MACHINESOFTWAREMicrosoftWindowsCurrentVersionRun
```

Open Registry Editor:

```cmd
regedit
```

Navigate to the key above and review its values.

For each entry, record:

- Value name.
- Executable or script path.
- Command-line arguments.
- Whether the file is expected.
- File location and timestamps, where available.

Do not delete suspicious entries during evidence collection. Record the details first and follow the incident-response process.

## 7. Investigate Suspicious Files and Credential-Theft Indicators

Review directories and files referenced by scheduled tasks, startup entries, or event records. A file's name alone is not enough to determine whether it is malicious.

The room discusses **Mimikatz**, a tool known for extracting credentials and authentication material from Windows systems. It is used in security testing but can also be abused by attackers.

When investigating a suspected credential-dumping tool:

- Record the file path and filename.
- Review associated task or process execution evidence.
- Inspect output files and timestamps.
- Correlate the activity with relevant logon and privilege events.
- Treat the presence of a tool as an indicator to investigate, not as proof by itself.

Avoid running unknown files. Analyse evidence using an approved, isolated lab environment.

## 8. Investigate Network Connections and Command and Control

A compromised computer may communicate with an external system controlled by an attacker. This is commonly called **Command and Control (C2)**.

Useful commands for a basic network review include:

```cmd
ipconfig /all
netstat -ano
```

- `ipconfig /all` displays network adapter configuration.
- `netstat -ano` displays network connections and listening ports, along with process IDs.

When investigating a suspicious connection, record:

- Local IP and port.
- Remote IP and port.
- Connection state.
- Process ID (PID).
- Timestamp and related process evidence.

A connection to an unfamiliar IP address is not automatically malicious. Compare it with other evidence and expected network activity.

## 9. Investigate Web Server Files and Web Shells

A web shell is a script uploaded to a web server that can provide an attacker with a way to interact with the server through web requests.

For an IIS web server, the default website directory is commonly:

```text
C:\inetpub\wwwroot
```

During an investigation:

1. Review files in the web root.
2. Identify files that are unexpected or recently added.
3. Check file extensions and timestamps.
4. Compare the files with the expected website content.
5. Review web-server access logs for requests to suspicious files.
6. Correlate file activity with network and account events.

Do not assume that a file is malicious based only on its extension. Review its contents and context using safe forensic procedures.

## 10. Review Windows Firewall Inbound Rules

Windows Defender Firewall controls network traffic. An attacker may try to add an inbound rule to allow connections to a service or port.

Open:

**Windows Defender Firewall with Advanced Security**

Or run:

```cmd
wf.msc
```

Then:

1. Select **Inbound Rules**.
2. Review enabled rules.
3. Look for unexpected or recently added rules.
4. Open a rule's Properties.
5. Check Protocols and Ports, Programs, Scope, and Advanced settings.
6. Record the rule name, port, protocol, remote addresses, and action.

A newly opened port may be suspicious, but verify whether it belongs to a legitimate application or approved administration activity.

## 11. Check for DNS Poisoning Through the Hosts File

The Windows hosts file can map a domain name to an IP address without using normal DNS resolution. An attacker with sufficient access may modify it to redirect users to an unintended server.

The hosts file is located at:

```text
C:\Windows\System32\drivers\etc\hosts
```

To inspect it from Command Prompt:

```cmd
type C:\Windows\System32\drivers\etc\hosts
```

Review entries that map well-known domains to unexpected IP addresses. Compare the entries with the expected configuration and investigate any unexplained changes.

**Important:** A hosts-file entry is not automatically malicious. Some legitimate software and administrators use custom mappings. Check the destination IP and the reason for the entry.

## 12. Build an Investigation Timeline

A timeline helps connect separate artefacts into a sequence of events.

Useful evidence includes:

- Account creation and group membership changes.
- Successful and failed logons.
- Special-privilege logons.
- Scheduled task creation or execution.
- Startup registry entries.
- Suspicious file timestamps.
- Network connections.
- Firewall rule changes.
- Web-server requests.
- Hosts-file modifications.

Record each finding with its source, timestamp, relevant account or process, and a short explanation. Check that timestamps use a consistent time zone before correlating events from different sources.

## 13. A Simple Investigation Checklist

- [ ] Identify the Windows version, hostname, and network configuration.
- [ ] Review local users and administrator group membership.
- [ ] Check relevant Security log events.
- [ ] Review suspicious scheduled tasks and their actions.
- [ ] Inspect startup registry entries.
- [ ] Investigate suspicious files and credential-theft indicators.
- [ ] Review network connections and listening ports.
- [ ] Inspect the IIS web root for unexpected files.
- [ ] Review inbound firewall rules.
- [ ] Inspect the hosts file for unexpected domain mappings.
- [ ] Build a timeline and correlate evidence before drawing conclusions.

## 14. Key Takeaways

1. Windows Event Viewer is an important source of evidence during host investigations.
2. Event ID 4624 records successful logons, while 4625 records failed logons.
3. Event ID 4672 records special privileges assigned to a new logon.
4. Local accounts and administrator group membership should be reviewed for unexpected changes.
5. Scheduled tasks and Run registry entries can be abused for persistence.
6. Mimikatz is associated with Windows credential extraction.
7. Network connections and listening ports can provide evidence of suspicious communication.
8. Unexpected web-root files may indicate a web-shell upload.
9. Firewall rules and hosts-file entries can reveal changes made to enable or redirect attacker access.
10. Strong investigations correlate multiple artefacts rather than relying on a single indicator.

## Learning Outcome

This room provides practical exposure to Windows host investigation. It demonstrates how to examine accounts, Security events, scheduled tasks, startup locations, network activity, web-server files, firewall rules, and hosts-file mappings. These techniques are useful for SOC monitoring, incident triage, and basic digital forensics.

## Reference

- [TryHackMe — Investigating Windows](https://tryhackme.com/room/investigatingwindows)

---

**Documentation note:** This write-up focuses on investigation methods and security concepts. Machine-specific answers and lab flags are not included. Always verify findings against the evidence on the assigned lab machine.
