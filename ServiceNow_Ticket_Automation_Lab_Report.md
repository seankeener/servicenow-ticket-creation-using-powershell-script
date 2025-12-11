## Watch me do it HERE
https://www.loom.com/share/71f68e29112943f484d235576d50b2a9

# ServiceNow Ticket Automation Lab Report

## Steps Performed

1. **Created the PowerShell Script**
   - Opened a PowerShell editor on the AWS VM.
   - Wrote a script that connects to the ServiceNow API.
   - Filled in necessary information such as username, password, and instance URL.
    <img width="852" height="769" alt="image" src="https://github.com/user-attachments/assets/2992cab1-0063-4879-bfb4-09b78e69e699" />


   **Example script snippet:**
```powershell
$User = "USER_NAME"
$Pass = "PASSWORD"

# 2. Encode for Basic Auth 
$pair = "${User}:${Pass}"
$bytes = [System.Text.Encoding]::UTF8.GetBytes($pair)
$encoded = [Convert]::ToBase64String($bytes)

# 3. Headers
$Headers = @{
    "Accept" = "application/json"
    "Content-Type" = "application/json"
    "Authorization" = "Basic $encoded"
}

# 4. Incident JSON body
$Body = @{
    short_description = "SHORT_DESCRIPTION"
    description       = "DETAILED_DESCRIPTION."
    category          = "CATEGORY"
    subcategory       = "SUBCATEGORY"
    impact            = "IMPACT_VALUE"
    urgency           = "URGENCY_VALUE"
} | ConvertTo-Json

# 5. Execute API call
$Response = Invoke-RestMethod -Uri "YOUR DEVSERVICE LINK/api/now/table/incident" `
                              -Method Post `
                              -Headers $Headers `
                              -Body $Body

# 6. Output response
$Response.result | Format-List

```

2. **Running the Script**
   - Saved the script as a `.ps1` file.
   - Opened PowerShell and navigated to the script's directory.
   - Ran the script using: `./CreateTicket.ps1`
   - If an issue appeared, simply pressed **Enter** again to continue.
<img width="1111" height="626" alt="image" src="https://github.com/user-attachments/assets/e956ab1c-df95-4bf2-9e57-a4634b1efadb" />

3. **Verification**
   - Logged into the ServiceNow instance.
   - Confirmed the ticket was successfully created.
   - Verified the details matched what the script submitted.
<img width="1489" height="354" alt="image" src="https://github.com/user-attachments/assets/18f02ab6-4b23-49ca-940c-f3fd0fe2bd42" />

## Outcome
The script successfully automated ticket creation in ServiceNow using PowerShell.

## Notes
- Ensure credentials and URLs are entered correctly.
- Prompt interruptions can often be bypassed by pressing Enter.
- This workflow can be expanded to automate additional ServiceNow operations.
