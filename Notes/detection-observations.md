# Detection Observations

## Suspicious PowerShell Behaviors Observed

Multiple PowerShell execution patterns generated telemetry commonly associated with suspicious or potentially malicious activity.

Observed suspicious arguments included:

* `-EncodedCommand`
* `-ExecutionPolicy Bypass`
* `-WindowStyle Hidden`
* `Invoke-WebRequest`

These arguments are commonly monitored by defenders because they are frequently abused during:

* reconnaissance activity
* payload staging
* defense evasion
* remote content retrieval
* script-based attacks

---

# Behavioral Correlation

Single events alone were not automatically considered malicious.

However, combinations of behaviors significantly increased suspicion levels.

Examples observed during the lab included:

* hidden PowerShell execution combined with reconnaissance commands
* execution policy bypass combined with outbound HTTPS communication
* PowerShell-driven DNS resolution followed by external network connections
* PowerShell creating temporary script-related artifacts in AppData temp directories

Correlating multiple Sysmon Event IDs provided significantly more investigative value than reviewing isolated events individually.

---

# Reconnaissance Activity

Reconnaissance-related commands observed included:

* `whoami`
* `hostname`
* `ipconfig`

These commands by themselves are legitimate administrative utilities.

However, when executed through hidden or bypass-enabled PowerShell sessions, they may indicate early-stage host discovery or attacker reconnaissance activity.

---

# PowerShell Internal Cmdlets vs External Executables

The lab demonstrated the difference between:

## External Executables

Commands such as:

* `hostname`
* `whoami`
* `ipconfig`

generated separate Sysmon Event ID 1 process creation telemetry because they spawned external Windows executables.

## Internal PowerShell Cmdlets

Commands such as:

* `Get-Process`

did not generate separate process creation events because the cmdlet executed internally within the existing PowerShell process.

This demonstrated how some PowerShell activity may reduce visibility when relying solely on process creation telemetry.

---

# Multi-Event Telemetry Correlation

The `Invoke-WebRequest` activity generated correlated telemetry across multiple Sysmon event types:

| Event ID | Observed Activity                 |
| -------- | --------------------------------- |
| 1        | PowerShell process creation       |
| 3        | Outbound HTTPS network connection |
| 11       | Temporary file artifact creation  |
| 22       | DNS query activity                |

This demonstrated how defenders can reconstruct behavioral timelines by correlating endpoint telemetry across multiple event categories.

---

# False Positive Considerations

Many observed behaviors may still occur during legitimate administrative or automation activity.

Examples may include:

* IT scripting
* software deployment
* automation workflows
* troubleshooting activity
* legitimate PowerShell administration

Because of this, suspicious telemetry should be evaluated within broader behavioral and environmental context before being classified as malicious.
