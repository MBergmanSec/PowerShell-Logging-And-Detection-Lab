# Key Findings

## 1. PowerShell Arguments Can Strongly Affect Suspicion

PowerShell execution by itself is not automatically malicious.

However, the following arguments significantly increased investigative interest:

- `-EncodedCommand`
- `-ExecutionPolicy Bypass`
- `-WindowStyle Hidden`

These arguments are commonly associated with obfuscation, stealth, and defense evasion.

---

## 2. Context Matters More Than The Binary Name

Legitimate Windows tools can be used for both normal administration and attacker tradecraft.

The lab reinforced that analysts should evaluate:

- parent process
- command-line arguments
- user context
- integrity level
- follow-on network activity
- file creation activity

rather than relying on the executable name alone.

---

## 3. Internal PowerShell Cmdlets May Not Create New Processes

`Get-Process` did not generate a separate Sysmon Event ID 1 because it executed internally within the existing PowerShell process.

This demonstrated a visibility limitation when relying only on process creation telemetry.

---

## 4. Multi-Event Correlation Provides Stronger Evidence

The `Invoke-WebRequest` activity generated multiple related telemetry events:

- Event ID 1 — PowerShell process creation
- Event ID 22 — DNS query
- Event ID 3 — outbound HTTPS connection
- Event ID 11 — temporary file artifact creation

Correlating these events provided a stronger investigation picture than reviewing each event individually.

---

## 5. Suspicious Does Not Automatically Mean Malicious

Several behaviors appeared suspicious in isolation but still required context.

The lab reinforced the importance of avoiding overconfidence and considering legitimate explanations such as:

- administration
- automation
- troubleshooting
- scheduled tasks
- normal PowerShell behavior

---

## 6. Strongest Detection Pattern Observed

The highest-signal behavior observed was:

```powershell
powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri https://example.com"