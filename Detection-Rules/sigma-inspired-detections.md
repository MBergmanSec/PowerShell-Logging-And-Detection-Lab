# Sigma-Inspired Detection Observations

## Suspicious PowerShell Execution

### Detection Logic

Monitor for PowerShell executions containing suspicious arguments such as:

* `-EncodedCommand`
* `-ExecutionPolicy Bypass`
* `-WindowStyle Hidden`

### Reasoning

These arguments are frequently associated with:

* obfuscated execution
* defense evasion
* malicious scripting activity
* payload staging

### Example Observed Command

```powershell id="3u4j7f"
powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass
```

---

# Suspicious PowerShell Web Requests

### Detection Logic

Monitor for PowerShell processes initiating outbound web requests or external HTTPS communication.

### Reasoning

PowerShell-based web requests are commonly abused for:

* payload retrieval
* command-and-control communication
* remote script execution
* data staging

### Example Observed Command

```powershell id="m5r2mz"
powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri https://example.com"
```

---

# Encoded PowerShell Commands

### Detection Logic

Monitor for PowerShell executions containing the `-EncodedCommand` argument.

### Reasoning

Encoded commands may indicate:

* obfuscated scripting
* payload concealment
* malicious automation
* attacker tradecraft

### Example Observed Command

```powershell id="f6g9yo"
powershell.exe -EncodedCommand dwBoAG8AYQBtAGkA
```

---

# Reconnaissance Command Chains

### Detection Logic

Monitor for PowerShell sessions executing multiple reconnaissance commands within a short timeframe.

### Example Commands

* `whoami`
* `hostname`
* `ipconfig`

### Reasoning

Reconnaissance chains may indicate:

* host discovery
* environmental awareness gathering
* attacker enumeration activity

Context is important, as these commands may also appear during legitimate administrative activity.
