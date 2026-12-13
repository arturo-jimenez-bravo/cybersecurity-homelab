# Project 10: Detection & Automation

## Overview

This project focused on transitioning from manual SOC investigation into detection engineering and security automation.

Previous projects focused on:

```text
What happened?
        ↓
What does the evidence support?
        ↓
What should the security team do?
```

Project 10 introduced another question:

```text
How can security systems
identify suspicious patterns
and automate repetitive analysis?
```

The project began with detection-engineering concepts and progressed into a hands-on Kali Linux lab where authentication telemetry was manually analyzed, detection logic was developed, a reusable Bash/awk detection script was created, and the detection was validated against multiple test datasets.

The project followed this progression:

```text
Security telemetry
        ↓
Manual analysis
        ↓
Detection logic
        ↓
Threshold
        ↓
Automated parsing
        ↓
Alert generation
        ↓
Context enrichment
        ↓
Testing
        ↓
Human analyst decision
```

All authentication records, identities, source IP addresses, and security events used in this project were synthetic training data.

## Project Status

**Detection mindset:** Completed ✅  
**Behavior-based detection:** Completed ✅  
**Threshold detection:** Completed ✅  
**Multi-event correlation:** Completed ✅  
**False-positive analysis:** Completed ✅  
**Detection tuning:** Completed ✅  
**KQL fundamentals:** Completed ✅  
**Authentication telemetry analysis:** Completed ✅  
**Bash automation:** Completed ✅  
**Threshold detection script:** Completed ✅  
**Alert enrichment concepts:** Completed ✅  
**Positive detection testing:** Completed ✅  
**Negative detection testing:** Completed ✅  
**Generalization testing:** Completed ✅  
**SOC documentation:** Completed ✅

## Objectives

- Understand the purpose of detection engineering
- Distinguish indicators from behavioral detections
- Understand threshold-based detection
- Correlate multiple security events
- Analyze false positives
- Understand detection tuning
- Learn foundational KQL concepts
- Filter security telemetry
- Count security events
- Group events by account
- Understand time-window logic
- Apply thresholds to authentication activity
- Create synthetic authentication telemetry
- Analyze raw logs manually before automation
- Use Linux tools to parse security telemetry
- Build a reusable detection script
- Generate an alert when a threshold is exceeded
- Test detections against multiple datasets
- Validate expected vs. observed results
- Separate automated detection from analyst disposition
- Practice evidence-based SOC documentation

## Detection Engineering Mindset

A major principle introduced in this project was:

```text
Alert
≠
Confirmed compromise
```

A detection identifies activity that meets defined conditions.

The purpose of the detection is to bring potentially meaningful activity to an analyst's attention.

The analyst must still investigate the surrounding evidence before reaching a security conclusion.

## Behavior-Based Detection

The project compared broad single-event detections against detections containing greater behavioral context.

For example:

```text
PowerShell executed
```

may occur during legitimate administrative activity.

A more contextual sequence could be:

```text
Office application
        ↓
PowerShell
        ↓
Temporary file creation
        ↓
Unusual outbound communication
```

The project reinforced:

```text
Single event
     ↓
Limited context

Correlated behavior
     ↓
Stronger investigative signal
```

Behavior-based detection can remain useful even when individual indicators such as IP addresses change.

## Indicators vs. Behavior

Indicator-based detections may search for specific known values such as:

- IP addresses
- Domains
- File hashes
- File names

Behavior-based detections focus on activity patterns and relationships.

Conceptually:

```text
Known IP
   ↓
Specific indicator

vs.

Process
   ↓
Child process
   ↓
File activity
   ↓
Network activity
   ↓
Behavioral pattern
```

Both can contribute to detection, but they provide different types of security context.

## Threshold-Based Detection

The primary threshold used throughout the project was:

```text
10 or more failed authentications
        ↓
Same account
        ↓
Defined time window
        ↓
Generate alert
```

The purpose of the threshold was not to prove compromise.

Instead:

```text
Threshold crossed
        ↓
Activity deserves investigation
```

This prevented the detection from treating every individual authentication failure as a security incident.

## Multi-Event Correlation

The project explored how multiple events can form a more meaningful sequence.

For example:

```text
Repeated authentication failures
        ↓
Successful authentication
        ↓
Endpoint activity
        ↓
Network activity
```

Correlation gives a SOC analyst additional context.

A successful authentication after repeated failures may warrant investigation, but it does not automatically prove unauthorized access.

## False Positives

A detection can function exactly as designed while still alerting on legitimate activity.

A synthetic example involved a service account producing repeated authentication failures because stored credentials had not been updated after a password change.

The project reinforced:

```text
Detection triggered
        ↓
Investigate
        ↓
Determine cause
        ↓
Benign explanation identified
        ↓
Fix underlying issue
        ↓
Evaluate whether tuning is needed
```

A false positive should not automatically cause the detection to be disabled.

## Detection Tuning

Detection tuning was treated as:

> Refining detection logic to reduce unnecessary alerts while preserving visibility into suspicious activity.

The project examined why the following approaches could create security gaps:

```text
Disable the entire detection
```

or:

```text
Ignore every service account
```

A safer process is:

```text
Investigate
   ↓
Understand legitimate behavior
   ↓
Correct underlying configuration problems
   ↓
Document findings
   ↓
Tune carefully if necessary
   ↓
Retest
```

## KQL Fundamentals

The project introduced Kusto Query Language concepts using authentication telemetry.

Two Windows Security Event IDs were reinforced:

```text
4624 = Successful logon

4625 = Failed logon
```

A simple failed-logon filter was:

```kusto
SecurityEvent
| where EventID == 4625
```

Conceptually:

```text
SecurityEvent
     ↓
Keep failed-logon events
```

Filtering for one account adds additional context:

```kusto
SecurityEvent
| where EventID == 4625
| where Account == "j.smith"
```

The project then introduced counting:

```kusto
SecurityEvent
| where EventID == 4625
| count
```

and grouping events by account:

```kusto
SecurityEvent
| where EventID == 4625
| summarize FailedLogins=count() by Account
```

Finally, threshold and time-window concepts were combined:

```kusto
SecurityEvent
| where EventID == 4625
| summarize FailedLogins=count() by Account, bin(TimeGenerated, 1h)
| where FailedLogins >= 10
```

Conceptually:

```text
Find failed logons
        ↓
Group by account
        ↓
Group into time windows
        ↓
Count failures
        ↓
Keep accounts meeting threshold
```

## Hands-On Lab Environment

The practical portion of Project 10 was completed in the existing cybersecurity homelab.

Environment:

```text
Host:
Apple Silicon MacBook Pro

Virtualization:
UTM

Guest:
Kali Linux ARM64

Architecture:
ARM64 / aarch64

Kali username:
jerai

Project directory:
/home/jerai/Projects/detection-automation
```

The project workspace contained:

```text
detection-automation/
├── detect.sh
└── logs/
    ├── auth.log
    ├── auth-suspicious.log
    ├── auth-benign.log
    └── auth-new-user.log
```

The authentication records were synthetic and created specifically for testing detection logic.

## Authentication Telemetry Format

The synthetic authentication records used four fields:

```text
timestamp | account | result | source
```

Each field answered an investigation question:

```text
timestamp
   ↓
WHEN?

account
   ↓
WHO?

result
   ↓
WHAT HAPPENED?

source
   ↓
WHERE FROM?
```

Example:

```text
2026-12-02T09:00:00|j.smith|FAILED|203.0.113.45
```

## Manual Authentication Investigation

Before building automation, the telemetry was examined manually.

One dataset contained repeated authentication failures associated with:

```text
Account:
j.smith

Source:
203.0.113.45
```

Manual review identified:

```text
12 failed authentications
        ↓
Same account
        ↓
Same source
        ↓
Approximately 33-minute failure period
        ↓
Successful authentication
```

The successful event occurred at:

```text
2026-12-02T09:36:00
```

The evidence supported:

```text
Threshold crossed
        ↓
Further investigation required
```

The evidence did not independently prove:

```text
Confirmed account compromise
```

## Linux Log Analysis

Linux command-line tools were used to inspect and analyze the telemetry.

The log contents were reviewed with:

```bash
cat logs/auth.log
```

Account-specific activity was isolated with:

```bash
grep 'j.smith' logs/auth.log
```

This represented an entity pivot:

```text
Alert
   ↓
Identify account
   ↓
Search related activity
   ↓
Analyze account timeline
```

## Automated Failure Counting

AWK was used to parse the pipe-delimited authentication telemetry:

```bash
awk -F'|' '$3=="FAILED" {count[$2]++} END {for (user in count) print user, count[user]}' logs/auth.log
```

The initial suspicious dataset produced:

```text
r.lee 2
j.smith 12
```

This automated the same counting process that had first been performed manually.

## Threshold Detection

The logic was then modified to display only accounts meeting the detection threshold:

```bash
awk -F'|' '$3=="FAILED" {count[$2]++} END {for (user in count) if (count[user] >= 10) print "ALERT:", user, "failed logins:", count[user]}' logs/auth.log
```

The result was:

```text
ALERT: j.smith failed logins: 12
```

The system detected the threshold crossing.

The analyst still retained responsibility for determining the meaning of the alert.

## Alert Enrichment

Additional commands were used to extract context associated with the alert.

The unique source associated with `j.smith` was identified with:

```bash
awk -F'|' '$2=="j.smith" {print $4}' logs/auth.log | sort -u
```

Result:

```text
203.0.113.45
```

The related successful authentication was identified with:

```bash
awk -F'|' '$2=="j.smith" && $3=="SUCCESS" {print $1, $4}' logs/auth.log
```

Result:

```text
2026-12-02T09:36:00 203.0.113.45
```

The enriched investigative context therefore included:

```text
Account:
j.smith

Failed authentications:
12

Source:
203.0.113.45

Successful authentication afterward:
YES

Success time:
2026-12-02T09:36:00

Analyst disposition:
INVESTIGATE
```

## Reusable Detection Script

The detection logic was converted into a reusable Bash script:

```bash
#!/bin/bash

LOG_FILE="${1:-logs/auth.log}"
THRESHOLD=10

awk -F'|' -v threshold="$THRESHOLD" '
$3=="FAILED" {
    count[$2]++
}
END {
    for (user in count) {
        if (count[user] >= threshold) {
            print "ALERT:", user, "failed logins:", count[user]
        }
    }
}' "$LOG_FILE"
```

The script was made executable:

```bash
chmod +x detect.sh
```

It could then be run against different datasets:

```bash
./detect.sh logs/auth-suspicious.log
```

This allowed the same detection logic to be validated without rewriting the script for each user.

## Detection Validation

The project tested the detection against multiple datasets rather than relying on one successful execution.

### Test 1: Suspicious Authentication Pattern

Input:

```text
j.smith
12 failed authentications
```

Expected:

```text
Alert
```

Observed:

```text
ALERT: j.smith failed logins: 12
```

Result:

```text
PASS ✅
```

## Test 2: Low-Volume Authentication Activity

A separate benign training dataset contained failure counts below the threshold.

The test was executed using:

```bash
./detect.sh logs/auth-benign.log
```

Expected:

```text
No alert
```

Observed:

```text
No alert
```

Result:

```text
PASS ✅
```

This test demonstrated that the detection remained quiet when the configured threshold was not reached.

## Test 3: Different Account

A third dataset was created to determine whether the detection logic was unintentionally dependent on the original `j.smith` account.

The new dataset contained:

```text
Account:
m.wilson

Failed authentications:
11

Source:
198.51.100.27

Failure period:
11:00–11:30

Successful authentication:
11:33
```

Before executing the automation, the telemetry was manually reviewed.

The analyst assessment was:

> The `m.wilson` account generated 11 failed authentication attempts from source IP `198.51.100.27`, followed by a successful authentication at 11:33. The activity exceeded the configured threshold and requires further investigation.

The reusable detection was then executed:

```bash
./detect.sh logs/auth-new-user.log
```

Observed result:

```text
ALERT: m.wilson failed logins: 11
```

Result:

```text
PASS ✅
```

This demonstrated that the detection logic was not hard-coded to the original account.

## Expected vs. Observed Testing

The completed detection tests were:

```text
TEST 1
Suspicious dataset
Expected: ALERT
Observed: ALERT
PASS ✅

TEST 2
Below-threshold dataset
Expected: NO ALERT
Observed: NO ALERT
PASS ✅

TEST 3
Different account crosses threshold
Expected: ALERT FOR NEW ACCOUNT
Observed: ALERT FOR m.wilson
PASS ✅
```

Testing both positive and negative cases helped demonstrate that the detection behavior matched its intended logic.

## Human vs. Automation Responsibility

A major lesson from this project was:

```text
Automation gathers facts.

Detection identifies patterns.

The analyst determines meaning.
```

The script could determine:

```text
Account crossed threshold
```

but should not independently conclude:

```text
Account compromised
```

That required additional investigation.

The preferred workflow was:

```text
Telemetry
   ↓
Detection
   ↓
Automation
   ↓
Alert
   ↓
Enrichment
   ↓
Human validation
   ↓
Disposition
   ↓
Response
```

## SOC Documentation

The project connected cybersecurity reporting to structured incident documentation.

A defensible analyst narrative was:

> On December 2, 2026, beginning at approximately 11:00 hours, the `m.wilson` account generated 11 failed authentication attempts from source IP `198.51.100.27`. At 11:33 hours, a successful authentication was recorded from the same source. The activity exceeded the configured detection threshold and requires further investigation.

The report documented:

```text
WHEN
WHO
WHAT
WHERE
OBSERVED PATTERN
ASSESSMENT
RECOMMENDED FOLLOW-UP
```

while avoiding unsupported conclusions.

## Detection & Automation Workflow

The completed Project 10 workflow was:

```text
TELEMETRY
    ↓
MANUAL ANALYSIS
    ↓
DETECTION QUESTION
    ↓
THRESHOLD LOGIC
    ↓
AUTOMATED PARSING
    ↓
COUNT BY ACCOUNT
    ↓
THRESHOLD COMPARISON
    ↓
ALERT
    ↓
ENTITY PIVOT
    ↓
CONTEXT ENRICHMENT
    ↓
VALIDATION TESTING
    ↓
ANALYST INTERPRETATION
    ↓
DOCUMENTATION
```

## What I Learned

After completing Project 10, I can:

- Explain the purpose of detection engineering
- Distinguish alerts from confirmed incidents
- Compare indicator-based and behavior-based detection
- Understand threshold detection
- Understand multi-event correlation
- Identify potential false positives
- Explain detection tuning
- Read basic KQL security queries
- Filter Windows authentication events using KQL concepts
- Count security events
- Group activity by identity
- Understand security-event time windows
- Interpret Windows Event IDs 4624 and 4625
- Create controlled authentication telemetry
- Analyze authentication logs manually
- Use Linux command-line tools for security analysis
- Use `grep` to pivot on an identity
- Use AWK to parse structured log data
- Count authentication failures by account
- Apply detection thresholds
- Build a reusable Bash detection script
- Configure a script to accept different telemetry files
- Validate a detection using multiple datasets
- Perform positive detection testing
- Perform negative detection testing
- Test whether detection logic generalizes to new identities
- Extract supporting context from security telemetry
- Separate automated findings from analyst conclusions
- Write evidence-based SOC investigation notes
- Explain why a successful authentication after repeated failures warrants investigation
- Avoid declaring compromise without supporting evidence
- Understand the relationship between detection, automation, enrichment, and human analysis

## Result

Project 10 completed the first phase of the cybersecurity homelab.

The project moved beyond manually investigating alerts and introduced the engineering side of security operations:

```text
What should we detect?

How should we detect it?

When should an alert fire?

How do we reduce unnecessary noise?

Which repetitive steps can be automated?

How do we test whether the detection actually works?

Which decisions should remain with the analyst?
```

The project demonstrated a complete miniature detection lifecycle:

```text
Raw telemetry
      ↓
Understand behavior
      ↓
Create detection logic
      ↓
Automate analysis
      ↓
Generate alert
      ↓
Gather context
      ↓
Test detection
      ↓
Human interpretation
```

The authentication detector was tested against suspicious, below-threshold, and different-user datasets, with observed behavior matching the expected result in each test.

## Phase 1 Complete

Projects 01–10 established the cybersecurity foundation:

```text
Linux
   ↓
System Administration
   ↓
Networking
   ↓
Packet Analysis
   ↓
Windows Security
   ↓
SIEM / Log Analysis
   ↓
SOC Investigation
   ↓
Incident Response
   ↓
Detection Engineering
   ↓
Security Automation
```

The next phase will shift toward increasingly realistic and hands-on cybersecurity work.

## Next Phase

# Phase 2: Real Security Operations

Phase 2 will combine:

- Hands-on SOC investigation
- Identity and Access Management (IAM)
- Microsoft Entra ID concepts and labs
- SIEM and detection engineering
- KQL
- Security automation
- Threat intelligence
- Incident response
- Authorized real-world security research
- Public cybersecurity datasets
- AI-assisted security workflows
- AI security concepts
- Human validation of AI-generated analysis
- Portfolio development
- Internship and job applications

The objective of Phase 2 is to move beyond foundational training and build practical, defensible security experience that can be demonstrated through GitHub projects and discussed confidently during cybersecurity interviews.
