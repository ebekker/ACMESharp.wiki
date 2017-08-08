> NOTE: This documentation applies to ACMESharp **version 0.9.0** and later

> To access the Quick Start for prior versions go to (TODO)

This document outlines the basic steps to get up and running quickly with the **ACMESharp PowerShell client**.  This is for users that want to generate and install PKI certificates, for example, from the **Let's Encrypt CA** project.

This document will show these basic steps to get up and running:
1. **Install ACMESharp** - installing the ACMESharp PowerShell client
2. **Initialize Vault** - initializing a local Vault to store generated assets
3. **Register Account** - register a new ACME account
4. **Validate Identifiers** - prove you control one or more DNS domains
5. **Generate Certificate** - request and retrieve a PKI certificate
6. **Install Certificate** - install the PKI certificate to a server or service

### Quick Start Scenario

Because there are many variations for each of the steps outlined above depending on your particular use case, we will define a fairly common scenario as an example to follow in this guide.  Within each section corresponding to the steps above, we will link to more detailed instructions that describe other options that may suit your needs better.

The scenario that we will follow in this Quick Start guide will be as follows:
* You are an Administrator with elevated privileges on a Windows Server
* You have IIS running on the local server and you want to obtain and install a PKI certificate
* Your IIS is accessible publicly on the Internet at the following DNS addresses:
  * `www.example.com`
  * `www.example.net`
  * `example.com`
* Your IIS site is named `MyExampleSite`
* Your IIS site is listening on port 80
* You want to obtain a free certificate from the [Let's Encrypt](https://www.letsencrypt.org) CA server.
* You want the certificate to identify `www.example.com` as the primary DNS name of your server, but also allow all the other names as alternatives.
* You want to install the free certificate into your IIS site and enable HTTPS traffic over the standard port (443).
