To start you need to have an authenticated session to your Secret Server. 

Supported authentication types (at this time):
- OAuth2 (username/password)

# New-TssSession

The module utilizes a custom TssSession class type. This function is responsible for building that object and is required to provide to all other public functions in the module for the authentication to Secret Server.

It does accept a PSCredential as input for securely providing the OAuth2 username/password.

```powershell
New-TssSession -SecretServer 'http://ss3' -Credential $labSs3ApiCred
```

The output from this function is a `TssSession` type object. In order to use it with other functions, you will capture it into a variable and then pass it to a function via the `-TssSession` parameter.

If you want to pull Secret Id 48:

```powershell
$session = New-TssSession -SecretServer 'http://vault.secretservercloud.com' -Credential $secretCloudCred
Get-TssSecret -TssSession $session -Id 48
```

## Alias `nts`

A 3-character alias has been added to save those in interactive sessions.

```powershell
$session = nts 'https://proservices.secretservercloud.com' $secretCloudCred
```

## TssSession Methods

The object you get as an output of New-TssSession is a custom class type of TssSession. The module is written to build this type and that provides a few additional methods that may be of use in scripting.

Help is included in the module for more details on this:

```powershell
Import-Module Thycotic.SecretServer
Get-Help about_tsssession
```

<img src="https://user-images.githubusercontent.com/11204251/102905134-4f0c5e00-4438-11eb-8504-72107e0aed8a.png" width="691" height="658" alt="sample output of about_tsssession help">

## SessionExpire()

Disposing of connections to systems is good practice in your scripts. Secret Server REST API offers the ability to expire the token issued for an authenticated session. The endpoint used is `/oauth-expiration`. A method is added to the `TssSession` object where you can call this method and your token for that session will be expired.

```powershell
$session = New-TssSession -SecretServer $ssc -Credential $secretCloudCred
# do what you need
$session.SessionExpire()
```

After calling the method any further use of that `$session` object will result in an error referencing an expired token.

## SessionRefresh()

This method can be used for utilizing the refresh token part of web services in Secret Server. It handles calling the OAuth2 authentication endpoint and sending the refresh token of your current session to request a new access token for further calls.

The number of times you can use this method is directly related to the `Maximum Token Refreshes Allowed` configuration of Secret Server. In Secret Server Cloud for example it defaults to 3, so on the 4th call of this method, you will start seeing invalid grant errors.

```powershell
$session = New-TssSession -SecretServer $ssc -Credential $secretCloudCred
$session.SessionRefresh()
```

<img src="https://user-images.githubusercontent.com/11204251/102907085-233ea780-443b-11eb-9f57-60fda6372552.png" width="801" height="454" alt="sample output of using Session Refresh method">