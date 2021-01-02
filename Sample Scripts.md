## Pulling report data

```powershell
<#
  Example pulling a report
#>
$ReportId = "12"
$session = New-TssSession -SecretServer 'http://ss3' -Credential $labSs3ApiCred
$body = @{ id = $ReportId } | ConvertTo-Json
$invokeParams = @{
  Uri = 'http://ss3/api/v1/reports/execute'
  Method = 'POST'
  Body = $body
  PersonalAccessToken = $session.AccessToken
}
$data = Invoke-TssRestApi @invokeParams

$results = @()
foreach ($row in $data.rows) {
    $reportData = [PSCustomObject]@{ }
    for ($r = 0;$r -lt $data.columns.Count;$r++) {
        $reportData.PSObject.Properties.Add([PSNoteProperty]::new($data.columns[$r],$row[$r]))
    }
    $results += $reportData
}
$results
```

## Update the Notes field on a Secret

```powershell
$cred = [pscredential]::new('api',(ConvertTo-SecureString 'mypassword' -AsPlainText -Force))
$session = New-TssSession -SecretServer 'https://tenant.secretservercloud.com' -Credential $cred
$setParams = @{
  TssSession = $session
  Id = 27
  Field = 'Notes'
  Value = "Updated the notes field on $(Get-Date)"
}
Set-TssSession @setParams
```

## Get PSCredential for Secrets (Piping support)

> Where output has a matching property to input of another function, nature of PowerShell should support piping those commands together.

```powershell
$cred = [pscredential]::new('api',(ConvertTo-SecureString 'mypassword' -AsPlainText -Force))
$session = nts 'https://vault.company.com' $cred

# Set the TssSession parameter for every command in the module (save typing and referencing)
$PSDefaultParameterValues.Remove("*:TssSession")
$PSDefaultParameterValues.Add("*:TssSession",$TssSession)

$secrets = Search-TssSecret -FolderId 6 | Get-TssSecret
$secrets.GetCredential()
```

```console
[PS 5.1] [23:43:42] [783.0ms ] C:\
 [61] > $secrets = Search-TssSecret -FolderId 6 | Get-TssSecret
[PS 5.1] [23:43:46] [420.0ms ] C:\
 [62] > $secrets.GetCredential()

UserName                               Password
--------                               --------
searchsecretuser   System.Security.SecureString
searchsecretaduser System.Security.SecureString


[PS 5.1] [23:43:54] [  8.0ms ] C:\
 [63] >
```

## Connect to SQL Server using Secret Server secret

```powershell
Import-Module Thycotic.SecretServer,dbatools
$s = New-TssSession -SecretServer $ssv3 -Credential $secretVault3Cred
New-Variable -Name TssSession -Value $s -Scope Script -Force
$PSDefaultParameterValues.Remove("*:TssSession")
$PSDefaultParameterValues.Add("*:TssSession",$TssSession)

# Locate the secret for SQL Server of interest: sql.lab.local
# Only one login for this server exists so no additional filtering is required
Search-TssSecret -FieldSlug server -FieldText 'sql.lab.local' -ExactMatch

# I can pipe that directly to Get-TssSecret to get the fields, capturing it to a variable
$sqlSecret = Search-TssSecret -FieldSlug server -FieldText 'sql' | Get-TssSecret

# Call the GetFieldValue() and pass in the slug name to output the server value
$sqlSecret.GetFieldValue('server')

# Use the previous method for passing those field values required to dbatools command Connect-DbaInstance
# Then output the list of databases on the instance
$sqlcn = Connect-DbaInstance -SqlInstance $sqlSecret.GetFieldValue('server') -SqlCredential $sqlSecret.GetCredential()
Get-DbaDatabase -SqlInstance $sqlcn
```
