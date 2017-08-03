> NOTE:  this documentation is effective as of the 0.9 release of ACMESharp

The recommended approach to installing the latest release of the ACMESharp PowerShell client is from the [PowerShell Gallery](https://www.powershellgallery.com/) using the native `Install-Module` cmdlet.

The ACMESharp PowerShell client is composed of several PowerShell modules:
* [ACMESharp](https://www.powershellgallery.com/packages/ACMESharp) - core module that provides the majority of cmdlets and base functionality, including support for interacting with an ACME CA (Let's Encrypt), managing extension providers and some basic provider implementations
* [ACMESharp Providers](https://www.powershellgallery.com/items?q=Tags%3A%22acmesharp_ext%22) - various modules that add functionality to the ACMESharp core through the extension provider model

To install and use the PowerShell client, you need to:
1. install the core module 
1. install one or more extension modules based on your specific need
1. enable the extension module through the extension management cmdlets

The core module includes support for the following providers out of the box:
* Manual Challenge Handler Provider
* Several PKI Tool implementations
  * The default, pure .NET implementation based on BouncyCastle (recommended)
  * 2 implementations based on OpenSSL, one for each of x86 and x64 platforms

At present, the following additional extension providers are supported:
* AWS
* CloudFlare
* Microsoft IIS
* Microsoft Windows
