## Alias gts

Being that this command will be used heavily a 3-character alias has been added to save those in interactive sessions.

```powershell
$session = nts 'https://proservices.secretservercloud.com' $secretCloudCred
gts $session 36
```

<img src="https://user-images.githubusercontent.com/11204251/102913488-710bdd80-4444-11eb-96dc-5466f2a38410.png" width="731" height="96" alt="sample output using alais for Get-TssSecret">

## GetCredential Method

A method has been added to Get-TssSecret to make it simpler for users to get a PSCredential in their  PowerShell scripts. It is common that modules or other systems for authentication accept a PSCredential object. This method simplifies this for authors in their scripts:

```powershell
$session = New-TssSession -SecretServer 'https://proservices.secretservercloud.com' -Credentials $secretCloudCred
$secret = gts $session 4

$secret.Items
$cred = $secret.GetCredential()

$cred.Username
$cred.GetNetworkCredential().Password
```

<img src="https://user-images.githubusercontent.com/11204251/102913743-c942df80-4444-11eb-82d3-64b67482d170.png" width="478" height="282" alt="sample output of GetCredential method">
