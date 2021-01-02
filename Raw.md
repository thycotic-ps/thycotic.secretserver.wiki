The modules' functions are meant to make processing more straightforward and, in doing so, will mean the content from an endpoint is manipulated. The manipulation is done for two main reasons:

1. Allow output of the function to be easier to read and consume
2. Allow consistency in functions and their output/input

As such, each function will include a `-Raw` parameter that will force the command to output precisely what the endpoint returns.

```powershell
New-TssSession -SecretServer 'https://proservices.secretservercloud.com' -Credential $secretCloudCred -Raw
```

There will be a few exceptions where some functions that are not meant to include output will not have the `-Raw` parameter.
