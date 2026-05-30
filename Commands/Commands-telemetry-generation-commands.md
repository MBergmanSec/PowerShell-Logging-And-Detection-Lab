# Telemetry Generation Commands

## Baseline PowerShell Activity

```powershell
hostname
whoami
Get-Process
ipconfig
```

Generated standard PowerShell process activity and demonstrated differences between internal PowerShell cmdlets and external executable spawning.

---

# Hidden PowerShell Execution

```powershell
powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass
```

Generated PowerShell telemetry involving hidden execution and execution policy bypass behavior.

---

# Encoded PowerShell Command Generation

```powershell
$Text = 'whoami'
$Bytes = [System.Text.Encoding]::Unicode.GetBytes($Text)
$Encoded = [Convert]::ToBase64String($Bytes)
$Encoded
```

Generated a Base64-encoded PowerShell command for later execution testing.

---

# Encoded PowerShell Execution

```powershell
powershell.exe -EncodedCommand dwBoAG8AYQBtAGkA
```

Generated telemetry commonly associated with suspicious or obfuscated PowerShell execution.

---

# Suspicious Reconnaissance Chain

```powershell
powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass -Command "whoami; hostname; ipconfig"
```

Generated a correlated reconnaissance-oriented telemetry chain involving:

* hidden execution
* execution policy bypass
* multiple child process executions

---

# PowerShell Web Request Activity

```powershell
powershell.exe -WindowStyle Hidden -ExecutionPolicy Bypass -Command "Invoke-WebRequest -Uri https://example.com"
```

Generated:

* process creation telemetry
* DNS query telemetry
* outbound HTTPS network telemetry
* temporary PowerShell file artifact telemetry

This activity was used to demonstrate multi-event Sysmon correlation workflows.

```
```
