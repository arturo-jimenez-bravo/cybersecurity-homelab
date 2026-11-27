# Project 09: Incident Response

## Overview

This project focused on transitioning from Security Operations Center (SOC) investigation into structured incident response.

Project 08 focused primarily on determining:

```text
What happened?
```

Project 09 introduced the next question:

```text
What should the security team do about it?
```

The project required making evidence-based decisions throughout the incident-response lifecycle:

```text
Detection
   ↓
Validation
   ↓
Scoping
   ↓
Evidence Preservation
   ↓
Containment
   ↓
Artifact Investigation
   ↓
Eradication
   ↓
Recovery
   ↓
Post-Recovery Monitoring
   ↓
Documentation
   ↓
Lessons Learned
```

A major focus of the project was learning to distinguish between exposure, suspicious activity, and confirmed compromise before taking response actions.

All incidents, users, devices, IP addresses, files, and telemetry documented in this project are synthetic and were created for cybersecurity training purposes.

## Project Status

**Incident-response mindset:** Completed ✅  
**Evidence preservation:** Completed ✅  
**Identity containment:** Completed ✅  
**Endpoint containment:** Completed ✅  
**Recovery fundamentals:** Completed ✅  
**Recovery validation:** Completed ✅  
**Continuous improvement:** Completed ✅  
**Multi-asset scoping:** Completed ✅  
**Exposure vs. execution analysis:** Completed ✅  
**Incident timeline construction:** Completed ✅  
**Artifact investigation:** Completed ✅  
**Eradication and remediation:** Completed ✅  
**Recovery decision:** Completed ✅  
**Post-recovery monitoring:** Completed ✅  
**Incident documentation:** Completed ✅  
**Final incident-response scenario:** Completed ✅

## Objectives

- Understand the purpose of incident response
- Transition from SOC investigation into response decisions
- Preserve evidence before destructive remediation
- Determine which identities and endpoints require containment
- Understand account and session containment concepts
- Understand endpoint isolation concepts
- Build incident timelines
- Determine incident scope
- Distinguish exposure from confirmed execution
- Investigate suspicious artifacts
- Avoid overstating conclusions
- Perform evidence-based eradication and remediation
- Validate systems before recovery
- Make controlled recovery decisions
- Monitor systems after recovery
- Recognize possible recurrence
- Document incident findings accurately
- Separate confirmed compromise from suspicious activity
- Communicate incident scope using defensible language
- Apply the complete incident-response lifecycle

## Incident Response Methodology

The project used the following response model:

```text
DETECT
  ↓
What triggered the investigation?

VALIDATE
  ↓
Is the activity actually suspicious?

SCOPE
  ↓
Which identities and systems are involved?

PRESERVE
  ↓
What evidence must be retained?

CONTAIN
  ↓
How can additional impact be limited?

INVESTIGATE
  ↓
What artifacts and activity explain the incident?

ERADICATE
  ↓
What confirmed malicious components must be removed?

VALIDATE
  ↓
Was remediation successful?

RECOVER
  ↓
Can the system safely return to normal operation?

MONITOR
  ↓
Does suspicious activity return?

DOCUMENT
  ↓
What happened and what actions were taken?

IMPROVE
  ↓
What can be learned from the incident?
```

A central principle throughout the project was:

```text
Response actions
should follow
the available evidence.
```

## Incident Response vs. SOC Investigation

Project 08 established the SOC investigation process:

```text
Alert
  ↓
Investigate
  ↓
Correlate
  ↓
Determine scope
  ↓
Disposition
```

Project 09 expanded that process:

```text
Confirmed / suspected incident
          ↓
Preserve evidence
          ↓
Contain
          ↓
Investigate scope
          ↓
Eradicate
          ↓
Validate
          ↓
Recover
          ↓
Monitor
          ↓
Document
```

This required moving beyond identifying suspicious behavior and beginning to determine the appropriate security response.

## Evidence Preservation

One of the first incident-response concepts introduced was the importance of preserving evidence before making destructive changes.

Potential evidence may include:

- Security logs
- Authentication telemetry
- Endpoint telemetry
- Process activity
- Network activity
- Suspicious files
- File hashes
- Email evidence
- User statements
- Incident timelines

The project reinforced:

```text
Investigate and preserve
before destroying evidence.
```

Deleting a suspicious artifact immediately may remove information needed to understand:

- What created the artifact
- When the artifact appeared
- Which process interacted with it
- Whether similar artifacts exist elsewhere
- Whether additional systems may be affected

## Containment

Containment was treated as a method of limiting additional impact while preserving the ability to investigate.

The project examined two important containment areas:

```text
Identity containment
```

and:

```text
Endpoint containment
```

The correct response depends on the evidence associated with the incident.

Containment decisions should not be performed simply because an alert exists.

They should be based on the observed risk and current incident scope.

## Incident Scenario: Malicious Email Attachment

The primary synthetic incident involved a suspicious email attachment:

```text
Invoice_Update.docm
```

The attachment was delivered to three users:

```text
Original sender
      ↓
Invoice_Update.docm
      ↓
 ┌────┼────┐
 ↓    ↓    ↓
r.lee k.jones m.wilson
```

Receiving the attachment did not automatically mean that all three endpoints were compromised.

The investigation needed to determine what occurred after delivery.

## Confirmed Execution on WS-041

Evidence associated with r.lee and workstation WS-041 showed:

```text
Invoice_Update.docm
        ↓
Document opened
        ↓
WINWORD.EXE
        ↓
powershell.exe
        ↓
Suspicious temporary artifact
        ↓
External network connection
```

The correlation of these events provided stronger evidence than any individual event alone.

The response team therefore treated WS-041 as the confirmed affected endpoint in the reviewed evidence.

## Incident Timeline

The synthetic incident timeline included:

```text
Phishing email delivered
        ↓
Attachment received
        ↓
Attachment opened
        ↓
WINWORD.EXE execution
        ↓
PowerShell execution
        ↓
Suspicious artifact created
        ↓
External connection
        ↓
SOC containment
        ↓
Artifact investigation
        ↓
Remediation
        ↓
Recovery validation
        ↓
Controlled recovery
        ↓
Post-recovery monitoring
```

Constructing the timeline helped establish which activity occurred before and after the suspected compromise.

## Multi-Asset Scoping

One of the most important parts of the incident involved determining whether the other recipients were also affected.

The investigation distinguished three different states.

### r.lee / WS-041

Evidence included:

- Attachment received
- Attachment opened
- Word-to-PowerShell execution
- Suspicious artifact
- Suspicious external communication

Assessment:

```text
CONFIRMED COMPROMISE
```

### k.jones

Evidence included:

- Attachment received
- Suspicious artifact present
- No confirmed Word-to-PowerShell execution in the reviewed evidence
- No suspicious outbound connection observed in the reviewed evidence

Assessment:

```text
SUSPICIOUS
     ↓
Further investigation required
```

### m.wilson

Evidence included:

- Attachment received
- No suspicious artifact identified
- No execution observed
- No suspicious network connection observed

Assessment:

```text
EXPOSED
     ↓
No observed execution
in reviewed evidence
```

This distinction prevented the incident scope from being overstated.

## Exposure vs. Execution vs. Compromise

A major lesson from Project 09 was:

```text
Exposure
   ≠
Execution
   ≠
Confirmed compromise
```

For example:

```text
Attachment received
```

indicates exposure.

```text
Suspicious artifact discovered
```

increases suspicion and requires investigation.

A correlated sequence such as:

```text
Attachment opened
        ↓
Word
        ↓
PowerShell
        ↓
Suspicious artifact
        ↓
External connection
```

provides stronger evidence supporting compromise.

Response decisions should reflect these differences.

## Artifact Investigation

Artifact investigation became an important bridge between investigation and remediation.

The synthetic response team examined the suspicious artifact associated with the malicious document.

Relevant questions included:

- Where did the artifact originate?
- Which process created it?
- When was it created?
- Which user was associated with it?
- Did it execute?
- Did it communicate externally?
- Was the artifact found elsewhere?
- Did additional suspicious activity occur around it?

The project reinforced:

```text
Artifact present
does not automatically mean
execution confirmed.
```

The suspicious artifact discovered on the k.jones endpoint therefore justified additional investigation without automatically classifying the endpoint as compromised.

## Evidence vs. Assumptions

Incident response requires strong control over analyst language.

The project repeatedly separated:

```text
What the evidence shows
```

from:

```text
What might have happened
```

For example:

Supported:

```text
A suspicious artifact was identified
on the endpoint.
```

Not automatically supported:

```text
The artifact executed.
```

Supported:

```text
The attachment was delivered
to three recipients.
```

Not automatically supported:

```text
All three recipients were compromised.
```

Supported:

```text
WS-041 established a suspicious
outbound connection after execution.
```

Not automatically supported:

```text
Every exposed endpoint communicated
with the same destination.
```

Incident-response conclusions must remain proportional to available evidence.

## Eradication and Remediation

After evidence was preserved and the scope was better understood, the incident moved into eradication and remediation.

For the confirmed affected endpoint, remediation included addressing the confirmed malicious components and checking for additional indicators.

The synthetic remediation process considered:

- Malicious attachment removal
- Suspicious artifact removal
- Suspicious process activity
- Persistence indicators
- Known malicious destinations
- Endpoint security results
- Related indicators of compromise

The project emphasized that remediation should reflect the confidence level of each asset.

```text
Confirmed compromise
        ↓
Confirmed-compromise remediation

Suspicious evidence
        ↓
Further investigation
and appropriate precaution

Exposure only
        ↓
Monitor and respond
according to evidence
```

## Recovery Decision

Removal of known malicious components does not automatically mean an endpoint should immediately return to production.

Before recovery, the project evaluated:

- Whether remediation completed successfully
- Whether suspicious processes remained
- Whether persistence indicators remained
- Whether known indicators of compromise remained
- Whether security scanning identified additional issues
- Whether the endpoint appeared stable after remediation

The recovery model was:

```text
Remediate
   ↓
Validate
   ↓
Assess
   ↓
Controlled recovery
   ↓
Monitor
```

The project reinforced:

```text
Clean scan
≠
Automatic recovery approval
```

Recovery should be based on multiple pieces of evidence.

## Post-Recovery Monitoring

After controlled recovery, monitoring continued.

The response team watched for:

- Recurrence of suspicious PowerShell activity
- Connections to known suspicious destinations
- Recreation of malicious artifacts
- New persistence indicators
- Additional endpoint security alerts
- Other unexpected behavior

Normal activity after recovery was encouraging, but the incident was not immediately considered finished.

The system continued under heightened monitoring for a defined observation period.

This reinforced:

```text
Recovery
does not mean
stop investigating.
```

## Incident Documentation

The incident report needed to communicate the difference between the three affected identities accurately.

A defensible summary of the synthetic incident was:

> A malicious attachment was delivered to three users. Evidence associated with r.lee on WS-041 showed the attachment being opened followed by suspicious Word-to-PowerShell execution, creation of a suspicious artifact, and external network communication. A suspicious artifact was identified on the k.jones endpoint, but execution and external communication were not confirmed in the reviewed evidence. m.wilson received the attachment, but no suspicious execution or artifact was observed in the reviewed evidence. WS-041 was contained, investigated, remediated, validated, and returned to service under enhanced monitoring.

The report intentionally avoided claiming that all recipients were compromised.

## Incident Scope Assessment

At the end of the investigation, the scope was represented as:

```text
r.lee / WS-041
        ↓
CONFIRMED COMPROMISE

k.jones
        ↓
SUSPICIOUS
        ↓
FURTHER INVESTIGATION REQUIRED

m.wilson
        ↓
EXPOSED
        ↓
NO OBSERVED EXECUTION
```

This was one of the project's most important analytical distinctions.

## Recovery Validation

Before considering recovery successful, the project evaluated whether:

```text
Known malicious artifacts
were removed

        ↓

Suspicious activity
had stopped

        ↓

No additional indicators
were identified

        ↓

The endpoint could return
in a controlled manner

        ↓

Enhanced monitoring
showed no recurrence
```

Recovery was treated as a process rather than a single action.

## Continuous Improvement

Incident response does not end when technical remediation is complete.

The project introduced the idea that completed incidents should improve future defenses.

Questions included:

- What allowed the activity to occur?
- Which detection identified the incident?
- Which evidence was most valuable?
- Where were visibility gaps present?
- Could similar activity be detected earlier?
- Which response steps worked?
- Which response steps could be improved?
- What should future analysts know about the incident?

This creates a cycle:

```text
Incident
   ↓
Investigate
   ↓
Respond
   ↓
Recover
   ↓
Learn
   ↓
Improve detection and response
   ↓
Better prepared for next incident
```

## Final Incident-Response Scenario

The final scenario required independently assessing multiple assets involved in the same phishing incident.

The final assessment was:

```text
r.lee / WS-041:
Confirmed compromise based on
correlated execution and network evidence.

k.jones:
Suspicious because a related artifact
was discovered, but execution was not
confirmed in the reviewed evidence.

m.wilson:
Exposed to the malicious attachment,
but no execution was observed in the
reviewed evidence.
```

The final exercise required avoiding the assumption that:

```text
Received malicious email
=
Compromised endpoint
```

Instead, each system was evaluated according to its own evidence.

## Incident Response Workflow

The completed Project 09 methodology was:

```text
DETECTION
    ↓
VALIDATION
    ↓
INITIAL SCOPE
    ↓
EVIDENCE PRESERVATION
    ↓
CONTAINMENT
    ↓
TIMELINE
    ↓
MULTI-ASSET SCOPING
    ↓
ARTIFACT INVESTIGATION
    ↓
ERADICATION
    ↓
REMEDIATION VALIDATION
    ↓
RECOVERY DECISION
    ↓
CONTROLLED RECOVERY
    ↓
POST-RECOVERY MONITORING
    ↓
INCIDENT DOCUMENTATION
    ↓
LESSONS LEARNED
```

## What I Learned

After completing this project, I can:

- Explain the purpose of incident response
- Transition from alert investigation into response
- Preserve evidence before remediation
- Understand identity containment concepts
- Understand endpoint containment concepts
- Determine initial incident scope
- Build an incident timeline
- Correlate endpoint, process, file, email, and network evidence
- Distinguish exposure from execution
- Distinguish suspicious activity from confirmed compromise
- Investigate suspicious artifacts
- Avoid treating artifact presence as automatic proof of execution
- Determine which systems require additional investigation
- Apply remediation according to available evidence
- Understand eradication concepts
- Validate remediation before recovery
- Make evidence-based recovery decisions
- Understand controlled system recovery
- Perform post-recovery monitoring
- Look for recurrence of original indicators
- Document incident scope
- Communicate different levels of investigative confidence
- Avoid overstating security conclusions
- Separate observed evidence from assumptions
- Identify opportunities for continuous improvement
- Apply the incident-response lifecycle to a multi-asset scenario

## Result

Project 09 moved the cybersecurity homelab from SOC investigation into structured incident response.

Instead of stopping after answering:

```text
What happened?
```

the project required answering:

```text
What is affected?

What evidence must be preserved?

What should be contained?

What needs further investigation?

What should be eradicated?

When is recovery appropriate?

What should be monitored afterward?

What does the evidence actually support?
```

The project demonstrated that effective incident response requires more than identifying malicious behavior.

Response decisions must be supported by evidence, proportional to the known scope, documented clearly, and followed by validation and monitoring.

## Next Project

**Project 10: Detection & Automation**

The next project will build on SOC investigation and incident response by focusing on detecting suspicious behavior more efficiently and introducing security automation concepts.
