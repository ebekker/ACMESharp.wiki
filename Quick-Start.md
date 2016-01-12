> WIP

> TODO:  Provide a quick tutorial-by-example of how to start using ACMESharp quickly.

### (1) ACMESharp Installation
* First, make sure the ACMESharp PowerShell module is installed.

> TODO: show how to install module, either manually, or via choco

* Next, make sure the ACMESharp PowerShell module is loaded.
```PowerShell
PS> Import-Module ACMESharp
```
### (2) Vault Initialization
* Start by initializing a Vault to store your Certificates and related artifacts.
  *  Note, if you run as Administrator, your Vault will be created in a system-wide path, otherwise it will be created in a private, user-specific location.
```PowerShell
PS> Initialize-ACMEVault
```
### (3) Create a new Registration
* Register yourself with the Let's Encrypt CA:
  * Provide a method of contact, e.g. an email
  * Accept their Terms-of-Service (TOS).
```PowerShell
PS> New-ACMERegistration -Contacts mailto:somebody@example.org -AcceptTos
```
### (4) Submit a new Domain Identifier
* Submit a DNS domain name that you want to secure with a PKI certificate.
```PowerShell
PS> New-ACMEIdentifier -Dns myserver.example.com -Alias dns1
```

### (5) Handle the Challenge to Prove Domain Ownership
The LE server will respond with one or more Challenges that you need to complete in order to prove that you are the owner and operator of the DNS domain name you submitted.  This is where you have to make some choices.

You can do this either by managing DNS records under this domain name, or by serving up HTTP content from a Web server that this domain name points to.
  * If you want to handle the HTTP Challenge using Windows IIS, use [Method #1](https://github.com/ebekker/ACMESharp/wiki/Quick-Start#method-1---handling-the-http-challenge-using-iis).
  * If you want to handle the HTTP Challenge manually, use [Method #2](https://github.com/ebekker/ACMESharp/wiki/Quick-Start#method-2---handling-the-http-challenge-manually).
  * If you want to handle the DNS Challenge manually, use [Method #3](https://github.com/ebekker/ACMESharp/wiki/Quick-Start#method-3---handling-the-dns-challenge-manually)


#### Method #1 - Handling the HTTP Challenge using IIS
If you are on a Web server that answers to this domain name, and you are running Windows IIS 7.0 or greater, you can use IIS to serve content that will prove domain ownership and control.  Use the following cmdlet, substituting the name of the IIS Web Site that handle HTTP traffic for the DNS name you're serving up. 
```PowerShell
PS> Complete-ACMEChallenge dns1 -ChallengeType http-01 -Handler iis -HandlerParams @{ WebSiteRef = 'Default Web Site' }
```

#### Method #2 - Handling the HTTP Challenge Manually
If you want to handle the HTTP Challenge manually, use the following cmdlet and to print out the necessary instructions that you need to follow on your Web server of choice.  Implement the steps described in the instructions before moving on to the next step.
```PowerShell
PS> Complete-ACMEChallenge dns1 -ChallengeType http-01 -Handler manual
== Manual Challenge Handler - HTTP ==
  * Handle Time:      [1/12/2016 1:16:34 PM]
  * Challenge Token:  [2yRd04TwqiZTh6TWLZ1azL15QIOGaiRmx8MjAoA5QH0]
To complete this Challenge please create a new file
under the server that is responding to the hostname
and path given with the following characteristics:
  * HTTP URL:     [http://myserver.example.com/.well-known/acme-challenge/2yRd04TwqiZTh6TWLZ1azL15QIOGaiRmx8MjAoA5QH0]
  * File Path:    [.well-known/acme-challenge/2yRd04TwqiZTh6TWLZ1azL15QIOGaiRmx8MjAoA5QH0]
  * File Content: [2yRd04TwqiZTh6TWLZ1azL15QIOGaiRmx8MjAoA5QH0.H3URk7qFUvhyYzqJySfc9eM25RTDN7bN4pwil37Rgms]
  * MIME Type:    [text/plain]
------------------------------------
```

#### Method #3 - Handling the DNS Challenge Manually
If you want to handle the HTTP Challenge manually, use the following cmdlet and to print out the necessary instructions that you need to follow on your Web server of choice.  Implement the steps described in the instructions before moving on to the next step.
