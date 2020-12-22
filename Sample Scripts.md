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
$session = New-TssSession -SecretServer 'https://proservices.secretservercloud.com' -Credential $cred
$setParams = @{
  TssSession = $session
  Id = 27
  Field = 'Notes'
  Value = "Updated the notes field on $(Get-Date)"
}
Set-TssSession @setParams
```
