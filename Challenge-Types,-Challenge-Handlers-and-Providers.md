

List all the supported Challenge types
```PowerShell
PS> Get-ACMEChallengeHandler -ListChallengeTypes
dns-01
http-01
```

List all the supported Challenge Handlers
```PowerShell
PS> Get-ACMEChallengeHandler -ListChallengeHandlers
manual
```

Get a description of parameters for a given Challenge Handler
```PowerShell
Get-ACMEChallengeHandler -ChallengeHandler manual -ParametersOnly | Out-GridView
```
