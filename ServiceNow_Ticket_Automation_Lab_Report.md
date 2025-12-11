# ServiceNow Ticket Automation Lab Report
**Date:** December 11, 2025

## Objective
To automate ticket creation in ServiceNow using a PowerShell script executed on an AWS virtual machine.

## Steps Performed

1. **Created the PowerShell Script**
   - Opened a PowerShell editor on the AWS VM.
   - Wrote a script that connects to the ServiceNow API.
   - Filled in necessary information such as username, password, and instance URL.

   **Example script snippet:**
```powershell
$User = "your_username"
$Pass = "your_password"
$InstanceURL = "https://yourinstance.service-now.com/api/now/table/incident"

$Pair = "$User:$Pass"
$Bytes = [System.Text.Encoding]::UTF8.GetBytes($Pair)
$Encoded = [Convert]::ToBase64String($Bytes)

$Headers = @{
    "Accept" = "application/json"
    "Authorization" = "Basic $Encoded"
}

$Body = @{short_description="Test Ticket"; urgency="2"; impact="2"} | ConvertTo-Json

Invoke-RestMethod -Uri $InstanceURL -Method Post -Headers $Headers -Body $Body
```

2. **Running the Script**
   - Saved the script as a `.ps1` file.
   - Opened PowerShell and navigated to the script's directory.
   - Ran the script using: `./CreateTicket.ps1`
   - If an issue appeared, simply pressed **Enter** again to continue.

3. **Verification**
   - Logged into the ServiceNow instance.
   - Confirmed the ticket was successfully created.
   - Verified the details matched what the script submitted.

## Outcome
The script successfully automated ticket creation in ServiceNow using PowerShell.

## Notes
- Ensure credentials and URLs are entered correctly.
- Prompt interruptions can often be bypassed by pressing Enter.
- This workflow can be expanded to automate additional ServiceNow operations.
