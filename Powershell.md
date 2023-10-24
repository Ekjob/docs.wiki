# test-netconnection



Documentatie



- https://docs.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection?view=win10-ps



Veel gebruikte commando's



Test of een bepaalde poort open is naar een server:



- Test-NetConnection -ComputerName "<HOSTNAME>" -port 8081 -InformationLevel "Detailed"



# Get last 10 reboots



- get-eventlog system | where-object {$_.eventid -eq 6006} | select -first 10



# Get cpu usage per process



- Get-Counter -ComputerName localhost '\Process(*)\% Processor Time' | Select-Object -ExpandProperty countersamples | Select-Object -Property instancename, cookedvalue| Sort-Object -Property cookedvalue -Descending| Select-Object -First 20| ft InstanceName,@{L='CPU';E={($_.Cookedvalue/100).toString('P')}} -AutoSize

# same formated with line continuation
- Get-Counter -ComputerName localhost '\Process(*)\% Processor Time' `

      | Select-Object -ExpandProperty countersamples `

      | Select-Object -Property instancename, cookedvalue `

      | Sort-Object -Property cookedvalue -Descending | Select-Object -First 20 `

      | ft InstanceName,@{L='CPU';E={($_.Cookedvalue/100).toString('P')}} -AutoSize

Check of een kb geinstalleerd is:
- Get-HotFix -id kb4593226