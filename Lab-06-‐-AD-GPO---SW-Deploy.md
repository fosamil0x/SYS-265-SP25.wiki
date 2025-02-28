# Lab 06 | AD GPO + SW Deploy
### Work Summary
This lab involved creating and deleting an OU in Powershell, moving objects, and searching for event logs in Powershell. I didn't have too many issues with this lab based on the actual work, but I did have several typing errors. Long story short, I was not patient enough and needed to slow down. 

### OUs and Objects in Powershell
* These are the commands I used to create an OU and move objects to the new OU in Powershell:
1. `New-ADOrganizationalUnit -Name "NEW OU NAME" -Path "DC=DOMAINNAME,DC=local"`
2. `Move-ADObject -Identity "CN=OBJECT NAME,OU=ORIGINAL OU,DC=DOMAINNAME,DC=local" -TargetPath "OU=NEW OU NAME,DC=DOMAINNAME,DC=local"`
* If you need to find the CN= information, you can use `Get-AD(Computer or User) -Identity "username or computer's hostname" -Properties DistinguishedName` to get it.
* This was how I deleted the Test OU in Powershell:
1. `Set-ADOrganizationalUnit -Identity "OU=ORIGINAL OU,DC=DOMAINNAME,DC=local" -ProtectedFromAccidentalDeletion $false`
* NOTE: I had to do this because of a setting from when I created the OU. Otherwise, you cannot delete the OU.
2. `Remove-ADOrganizationalUnit -Identity "OU=ORIGINAL OU,DC=DOMAINNAME,DC=local" -Confirm:$false`

### Event Logs in Powershell
* The command below was what I used to search for specific event logs in Powershell:
1. `Get-WinEvent -FilterHashTable @{LogName='System'; ID=302`} | Format-Table
* This was specifically for finding the log that I needed. However, this shows that you can search by the type and ID, which were System and 302 respectively. This is only the tip of the iceberg for searching for logs in Powershell, but this can also be done in Event Viewer.