Functions that have common verbs for making changes (e.g., Set, Remove, New, etc.) will have support for the -WhatIf parameter. This parameter can be used to verify the endpoint and body (if required) that will be sent to the endpoint.

```powershell
$session = New-TssSession -SecretServer 'https://proservices.secretservercloud.com' -Credential $secretCloudCred
Disable-TssSecret -TssSession $session -Id 27 -WhatIf
Set-TssSecret -Session $session -Id 27 -Property ProxyEnabled -Value $true -WhatIf
```

<img src="https://user-images.githubusercontent.com/11204251/102914035-4e2df900-4445-11eb-850a-a5043a6c0f40.png" width="713" height="282" alt="sample output of WhatIf with Disable and Set functions">