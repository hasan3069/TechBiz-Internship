# Task 05 — Intro to Logs

**Platform:** TryHackMe  
**Room / Topic:** Intro to Logs  
**Focus:** Understanding log files, log sources, log collection, log management, centralisation, and basic log investigation.

## 1. Introduction

A log is a record of activity produced by an operating system, application, server, or network device. Logs help administrators and security analysts understand what happened on a system, when it happened, and sometimes which user or device was involved.

In cybersecurity, logs are an important source of evidence. Analysts use them to investigate failed logins, unusual access, application errors, suspicious network activity, and possible security incidents.

A log entry commonly contains some of these fields:

| Field | Meaning |
|---|---|
| Timestamp | Date and time when the event occurred |
| Host / device | System that generated the event |
| Username | Account associated with the activity, when available |
| Source IP | Originating IP address, when recorded |
| Event / message | Description of what happened |
| Result / status | Outcome, such as success, failure, or an HTTP status code |

Not every log contains every field. The format depends on the application or system that generated it.

## 2. Common Log Sources

Logs can come from several places:

- **Servers:** Record system activity, services, authentication, and resource use.
- **Network devices:** Routers, switches, firewalls, and other devices record network events and connections.
- **Applications and software:** Record application access, errors, user actions, and service activity.
- **Databases:** Record database activity, queries, authentication, and errors.
- **Operating systems:** Record logons, process activity, system changes, and security events.

A security analyst should identify which systems are important to monitor and which logs are relevant to the investigation.

## 3. Why Accurate Time Matters

Timestamps help analysts build a timeline of activity across different systems. If system clocks are not synchronised, events from different devices may appear in the wrong order.

**NTP (Network Time Protocol)** is used to synchronise clocks across systems. Correct time settings make it easier to correlate events and reconstruct an incident timeline.

## 4. Log Collection

Log collection means gathering event records from their original sources so that they can be reviewed and analysed.

A basic collection process is:

1. Identify the systems and applications that generate useful logs.
2. Choose a log collector or forwarding method.
3. Configure which logs, facilities, or event types should be collected.
4. Set collection and forwarding parameters.
5. Test the configuration and confirm that records arrive.
6. Check timestamps and ensure that the collected data is readable.

Logs may be collected locally or forwarded to a central log server or SIEM.

## 5. Log Management

Collecting logs is not enough. They must also be managed properly.

Log management includes:

- **Storage:** Keep logs in an appropriate location.
- **Organisation:** Separate or label logs by host, application, or type.
- **Retention:** Keep records for an appropriate period according to operational and policy requirements.
- **Backup:** Protect important records against accidental loss.
- **Review:** Examine logs regularly and investigate unusual events.
- **Rotation:** Archive, compress, or remove older log files according to a configured policy.

On Linux systems, logrotate is commonly used to manage log-file size and retention. Configuration files are commonly found in:

```text
/etc/logrotate.d/
/var/opt/gitlab/logrotate/logrotate.d/
```

The exact location depends on the software and system configuration.

## 6. Log Centralisation and SIEM

Log centralisation means sending logs from multiple systems to a central location. This makes it easier to search, correlate, monitor, and investigate activity across an environment.

Common platforms include:

- **Splunk**
- **Elastic Stack**

A SIEM (Security Information and Event Management) platform collects and analyses security-related data. It can help analysts search events, correlate activity, create alerts, and support incident response.

A typical centralised logging workflow is:

1. Configure log sources.
2. Forward records to the central collector or SIEM.
3. Confirm that records are received.
4. Parse and organise the data.
5. Search and monitor the data.
6. Create alerts for activity that needs investigation.

If a system is not configured to forward logs, an analyst may need to collect them manually. Tools such as `scp` and `rsync` can transfer files securely between systems when permitted.

## 7. Practical Example: Reviewing a GitLab Nginx Access Log

A public-facing GitLab server may generate Nginx web-server access logs. One log path used in the lab material is:

```text
/var/log/gitlab/nginx/access.log
```

To inspect the file, use:

```bash
sudo less /var/log/gitlab/nginx/access.log
```

Or display its contents with:

```bash
sudo cat /var/log/gitlab/nginx/access.log
```

The `less` command is often more convenient for large files because it allows the analyst to move through the output without printing the entire file at once.

An Nginx access-log entry may contain:

- Client IP address
- Timestamp
- HTTP method, such as GET or POST
- Requested URL or resource
- HTTP response status
- Response size
- Referrer
- User-Agent

The referrer and User-Agent fields are useful when identifying the log format. The lab material identified the format as **Combined**.

### What to look for

When reviewing a web access log, look for:

- Repeated requests from the same IP address.
- Requests for unusual paths or sensitive files.
- Unexpected POST requests or repeated login attempts.
- Large numbers of requests in a short period.
- Unusual User-Agent values.
- Unexpected HTTP status codes, such as repeated 401, 403, or 404 responses.

A single unusual request does not prove an attack. Compare related entries and other evidence before making a conclusion.

## 8. Practical Example: Forwarding SSH Logs with rsyslog

The lab also covers collecting SSH service logs with rsyslog.

First, check whether the rsyslog service is running:

```bash
sudo systemctl status rsyslog
```

A configuration file can be created under `/etc/rsyslog.d/`, for example:

```text
/etc/rsyslog.d/98-websrv-02-sshd.conf
```

The configuration shown in the exercise is:

```text
$FileCreateMode 0644
:programname, isequal, "sshd" /var/log/websrv-02/rsyslog_sshd.log
```

This directs messages whose program name is `sshd` to the specified log file. The file-creation mode controls the permissions used when rsyslog creates the output file.

After saving a configuration change, restart rsyslog:

```bash
sudo systemctl restart rsyslog
```

Then generate a test SSH event, for example by connecting to localhost:

```bash
ssh localhost
```

Finally, inspect the destination log:

```bash
sudo less /var/log/websrv-02/rsyslog_sshd.log
```

The important verification step is to confirm that new SSH events appear in the expected file.

## 9. Forwarding and Troubleshooting Considerations

If logs are expected to reach a SIEM, check both the source configuration and the receiving system.

Useful checks include:

- Confirm that the service is running.
- Check that the correct configuration file exists.
- Confirm that the forwarding destination and port are correct.
- Restart or reload the logging service after configuration changes.
- Generate a test event.
- Check the destination log or SIEM for the new event.
- Verify that system clocks are synchronised.

In the GitLab example discussed in the lab, forwarding to SIEM-02 was commented out or not configured. This means the expected records might not be reaching the central system. Manual collection may be needed until forwarding is correctly configured.

## 10. Key Takeaways

1. Logs are records of events generated by systems, applications, and network devices.
2. Timestamps, host information, usernames, IP addresses, and event messages help explain activity.
3. NTP helps synchronise clocks so events can be placed in the correct order.
4. Log collection gathers records from their original sources.
5. Log management covers storage, organisation, retention, backup, review, and rotation.
6. Centralisation makes it easier to analyse activity from multiple systems.
7. rsyslog can route selected Linux service messages into dedicated log files.
8. Nginx access logs can help investigate web requests and suspicious scanning.
9. Always test log collection and forwarding instead of assuming that configuration is working.

## Learning Outcome

This topic introduced the purpose of logs and the basic lifecycle of collecting, managing, centralising, and reviewing them. The practical examples demonstrated how to inspect a web-server access log and configure rsyslog to write SSH events to a dedicated file. These skills are useful for SOC monitoring, troubleshooting, and incident response.

## Reference

- [TryHackMe](https://tryhackme.com/) — Intro to Logs learning material.

---

**Documentation note:** This write-up summarises the concepts and practical steps covered in the learning material. Machine-specific answers, credentials, and private infrastructure details are intentionally excluded.
