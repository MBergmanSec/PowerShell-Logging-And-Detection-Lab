`Get-Process` did not generate a separate Sysmon Event ID 1 because it is an internal PowerShell cmdlet executed within the existing PowerShell process rather than spawning a new external executable.

Commands such as `hostname`, `whoami`, and `ipconfig` generated separate process creation telemetry because they launched external binaries.