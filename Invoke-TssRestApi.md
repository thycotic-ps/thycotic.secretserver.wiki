This is a function that handles a few things more than just using `Invoke-RestMethod`. All public functions in the module base their API calls using this function.

- It can be treated just like `Invoke-RestMethod` if desired (i.e. can pass in header, body, and Uri values)
- Instead of dealing with creating a header object, just pass the `AccessToken` that is output from `New-TssSession` to the `-PersonalAccessToken` parameter of the `Invoke-TssRestApi` function. It handles creating the header and passing it to the endpoint call for you. You can utilize the Client SDK (`tss.exe`) and pass that token to the `-PersonalAccessToken` parameter.
- The internal code of this function unwraps the object returned by the REST API. You can simply reference the desired property using `-ExpandProperty` parameter and get the direct output of that property.

## Examples

```powershell
$session = New-TssSession -SecretServer 'https://proservices.secretservercloud.com' -Credential $secretCloudCred
$invokeParams = @{
  Uri = "$($session.SecretServer)/api/v1/secrets/27"
  Method = 'Get'
  PersonalAccessToken = $session.AccessToken
  ExpandProperty = 'items'
}
Invoke-TssRestApi @invokeParams
```

The -Property parameter can be used to add additional properties to a given output object (i.e., logging purposes ):

```powershell
$session = New-TssSession -SecretServer 'https://proservices.secretservercloud.com' -Credential $secretCloudCred
$invokeParams = @{
  Uri = "$($session.SecretServer)/api/v1/secrets/27"
  Method = 'Get'
  PersonalAccessToken = $session.AccessToken
  ExpandProperty = 'items'
  Property = @{CurrentDateTime = Get-Date}
}
Invoke-TssRestApi @invokeParams
```

The -RemoveProperty parameter can be used to remove any properties from the output object

```powershell
$session = New-TssSession -SecretServer 'https://proservices.secretservercloud.com' -Credential $secretCloudCred
$invokeParams = @{
  Uri = "$($session.SecretServer)/api/v1/secrets/27"
  Method = 'Get'
  PersonalAccessToken = $session.AccessToken
  ExpandProperty = 'items'
  RemoveProperty = 'itemid'
}
Invoke-TssRestApi @invokeParams
```

## No Function for endpoint?

If you desire to write your own scripts for Secret Server REST API you can utilize Invoke-TssRestApi to help simplify those scripts as examples showed. However, the other purpose can be to also write scripts for endpoints that have not been implemented into the module as well.
