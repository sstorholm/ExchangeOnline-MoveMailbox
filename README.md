
```powershell
# Connect to Exchange Online
Connect-ExchangeOnline

#Store credentials for on-prem Exchange environment in a variable
$Cred = Get-Credential

# Move Mailbox using MoveRequest
New-MoveRequest -Identity "user@example.com" -Remote -RemoteHostName "exchangeserver.example.com" -TargetDeliveryDomain "example.mail.onmicrosoft.com" -RemoteCredential $Cred

# Check MoveRequest Progress
Get-MoveRequest | Get-MoveRequestStatistics

# Remove Old Completed MoveRequests that slow down Get-MoveRequest
Get-MoveRequest -MoveStatus Completed -ResultSize Unlimited | Remove-MoveRequest -Confirm:$false
```
