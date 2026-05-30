# PowerShell Logging And Detection Lab

## Overview

This project focused on generating and analyzing PowerShell-related endpoint telemetry using Sysmon and Event Viewer within a controlled Windows lab environment.

The objective of the lab was to improve understanding of:

* PowerShell process creation telemetry
* suspicious PowerShell execution patterns
* parent-child process relationships
* reconnaissance behavior
* DNS and network telemetry correlation
* temporary PowerShell file artifacts
* multi-event investigation workflows
* detection-focused analysis

The project emphasized distinguishing legitimate administrative activity from behavior commonly associated with attacker tradecraft.

---

# Lab Environment

## Platform

* Windows 10 Virtual Machine

## Tools Used

* Sysmon
* Event Viewer
* Windows PowerShell
* CMD

---

# Sysmon Event IDs Investigated

| Event ID | Description        |
| -------- | ------------------ |
| 1        | Process Creation   |
| 3        | Network Connection |
| 11       | File Creation      |
| 22       | DNS Query          |

---

# Suspicious Behaviors Simulated

The lab generated telemetry for multiple PowerShell behaviors commonly monitored by defenders:

* Hidden PowerShell execution
* Execution policy bypass
* Encoded PowerShell commands
* PowerShell reconnaissance activity
* PowerShell web requests
* DNS resolution activity
* Outbound HTTPS communication
* Temporary PowerShell artifact creation

---

# Key Findings

The lab demonstrated how suspicious PowerShell activity can generate correlated telemetry across multiple Sysmon event types.

Examples included:

* hidden PowerShell execution combined with reconnaissance commands
* PowerShell-driven DNS queries followed by outbound HTTPS communication
* execution policy bypass combined with web request activity
* temporary PowerShell script artifacts generated during execution

The project also demonstrated the importance of correlating multiple telemetry sources rather than relying on isolated events alone.

---

# Screenshots

## Baseline PowerShell Process Lineage

![PowerShell Hostname Process Creation](Screenshots/powershell-hostname-process-create.png)

---

## Suspicious PowerShell Reconnaissance Chain

![Hidden PowerShell Reconnaissance](Screenshots/powershell-hidden-bypass-recon-ipconfig.png)

---

## Invoke-WebRequest Process Creation

![Invoke-WebRequest Process Creation](Screenshots/powershell-invokewebrequest-process-create.png)

---

## Full Telemetry Correlation

![Full Telemetry Correlation](Screenshots/powershell-full-telemetry-correlation.png)

---

# Notes

Additional investigation notes and observations are included in:

* `powershell-suspicious-behaviors.md`
* `telemetry-correlation.md`
* `detection-observations.md`

---

# Project Structure

```text
PowerShell-Logging-And-Detection-Lab/
│
├── Commands/
├── Findings/
├── Notes/
│   ├── powershell-suspicious-behaviors.md
│   ├── telemetry-correlation.md
│   └── detection-observations.md
│
├── Screenshots/
│
└── README.md
```

# Skills Demonstrated

- Windows endpoint telemetry analysis
- Sysmon investigation workflows
- PowerShell behavioral analysis
- parent-child process analysis
- DNS and network telemetry correlation
- suspicious command-line analysis
- PowerShell detection concepts
- multi-event timeline reconstruction