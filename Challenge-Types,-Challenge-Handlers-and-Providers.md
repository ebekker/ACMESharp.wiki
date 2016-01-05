You can use a pair of cmdlets to discover the different Challenge Types and Handlers that are supported by the running POSH session, and manage the Challenge Handler profiles defined in a particular Vault.  The actual lists in the examples below may vary from your experience depending on which Challenge Decoder and Challenge Handler providers are discoverable and loaded into your running POSH session.

  * `Get-ACMEChallengeHandlerProfile`
  * `Set-ACMEChallengeHandlerProfile`


List all the supported Challenge types
```PowerShell
PS> Get-ACMEChallengeHandler -ListChallengeTypes
dns-01
http-01
```

Get a description of a specific Challenge Type
```PowerShell
PS> Get-ACMEChallengeHandler -GetChallengeType dns-01
Name          : dns-01
Label         :
SupportedType : DNS
ChallengeType : dns-01
Description   : Challenge type decoder for the DNS type as specified in https://tools.ietf.org/html/draft-ietf-acme-acme-01#section-7.5
```

List all the supported Challenge Handlers
```PowerShell
PS> Get-ACMEChallengeHandler -ListChallengeHandlers
manual
```

Get a description of parameters for a given Challenge Handler
```PowerShell
Get-ACMEChallengeHandler -GetChallengeHandler manual -ParametersOnly | Out-GridView
```
