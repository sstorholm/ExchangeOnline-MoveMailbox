This is my preferred way to move mailboxes to Exchange Online, rather than dealing with migration batches in the GUI. The downside of this method is that, once the move is complete, it automatically completes, so you don't have control over when the cutover happens. I still find this preferable to deal with the migration batches, and it might be possible to get that same cutover control with New-MoveRequest.  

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
