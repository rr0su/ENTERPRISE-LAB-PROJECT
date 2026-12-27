# Lab Setup for Password Spray → GPO Abuse

## Environment
- Domain Controller: Windows Server 2019 (`192.168.84.141`)
- Attacker: Kali Linux (`192.168.84.137`)
- Domain: `lab.local`

## Pre-requisites
- Active Directory installed and promoted
- Test users created with weak password `Password123`
- GPO `Test GPO` created and linked
- `jsmith` granted `GpoEditDeleteModifySecurity` on `Test GPO`
- Anonymous LDAP enabled (`dsHeuristics=0000002`)
- WinRM enabled and `jsmith` added to `Remote Management Users`

## Setup Commands (Run on DC)
```powershell
# Create users
$users = @("jsmith","testuser","bjones","backup_admin")
foreach ($u in $users) {
    New-ADUser -Name $u -UserPrincipalName "$u@lab.local" -SamAccountName $u -AccountPassword (ConvertTo-SecureString "Password123" -AsPlainText -Force) -Enabled $true -PasswordNeverExpires $true
}

# Enable anonymous LDAP
Set-ADObject -Identity "CN=Directory Service,CN=Windows NT,CN=Services,CN=Configuration,DC=lab,DC=local" -Replace @{"dsHeuristics"="0000002"}
Restart-Service NTDS -Force

# Create and link GPO
New-GPO -Name "Test GPO" -Comment "Vulnerable GPO"
New-GPLink -Name "Test GPO" -Target "DC=lab,DC=local"
Set-GPPermissions -Name "Test GPO" -TargetName "jsmith" -TargetType User -PermissionLevel GpoEditDeleteModifySecurity

# Enable WinRM
Enable-PSRemoting -Force
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "*" -Force
net localgroup "Remote Management Users" jsmith /add
Restart-Service WinRM

```
