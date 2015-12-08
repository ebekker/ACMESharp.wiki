PRELIM DOC

Ext / Providers Mechanism

Borrowing some terms from official LE client:
  * https://letsencrypt.readthedocs.org/en/latest/contributing.html#writing-your-own-plugin

* Authenticator Providers
  * Challenge
    * Type (dns-01, http-01, tls-sni-01)
    * Challenge subclasses
      * DnsChallenge
      * HttpChallenge
      * TlsSniChallenge
  * IAuthenticatorProvider
    * bool IsSupported(Challenge)
    * IAuthenticator GetAuthenticator(Challenge)
  * IAuthenticator
    * Authenticate(Challenge)

* Installer Providers
