This is a place to brainstorm about design and implementation ideas.

### Some Ideas:
* Oriented around a local "store" of information
  * Server Directory (endpoint mapping and config)
  * Registration details
    * Contact Info
    * Local copy of ToS
  * Identifiers
    * Authorization details
    * Some sensitive details
  * Certs
    * CSRs
    * Private Keys - sensitive
    * Public Certs
    * Revocations
* The "store" will use a provider model
  * Need to support storing or classifying of sensitive details
  * Initial implementation supporting file-based storage
      * Using file perms (and maybe EFS?) to store sensitive elements

## POSH Module
### Local Store Management and Configuration
* `Init-ACMEStore` - Create and initialize a local store
  * `Init-ACMEStore` -Base <base-URI> -Signer <sign-provider> -
* `Set-ACMEServerDirectory` - manage ACME server URI endpoints and related configuration
  * `Set-ACMEServerDirectory` -Base <base-URI>
  * `Set-ACMEServerDirectory` -IssuerCert <URI>
  * `Set-ACMEServerDirectory` -Resource <res-id> -Path <res-path>
### ACME Actions
* `New-ACMERegistration`
* `Update-ACMERegistration`
* New-ACMEIdentifier
* New-ACMECertificate
