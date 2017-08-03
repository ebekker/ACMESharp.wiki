> NOTE:  This documentation applies to ACMESharp version 0.9.0 and later

The recommended approach to installing the latest release of the ACMESharp PowerShell client is from the [PowerShell Gallery](https://www.powershellgallery.com/) using the native `Install-Module` cmdlet.

The ACMESharp PowerShell client is composed of several PowerShell modules:
* [ACMESharp](https://www.powershellgallery.com/packages/ACMESharp) - core module that provides the majority of cmdlets and base functionality, including support for interacting with an ACME CA (Let's Encrypt), managing extension providers and some basic provider implementations
* [ACMESharp Providers](https://www.powershellgallery.com/items?q=Tags%3A%22acmesharp_ext%22) - various modules that add functionality to the ACMESharp core through the extension provider model

To install and use the PowerShell client, you need to:
1. install the core module 
1. install one or more extension modules based on your specific need
1. enable the extension module through the extension management cmdlets

## ACMESharp Core Module

The core module includes support for the following providers out of the box:
* Local Vault Provider (`local`) - simple file-based storage
* Challenge Decoder for (`dns-01`)
* Challenge Decoder for (`http-01`)
* Manual Challenge Handler Provider (`manual`) - generates instructions that must be implemented manually

* Several PKI Tool implementations
  * The default and recommended PKI Tool Provider - pure .NET implementation based on [BouncyCastle](http://bouncycastle.org/csharp/index.html) (`BouncyCastle`)
  * OpenSSL via the library interface (`OpenSSL-LIB`)
  * OpenSSL via the CLI interface (`OpenSSL-CLI`)

## ACMESharp Provider Modules

At present, the following additional extension providers are supported:
* AWS:
  * Challenge Handler for `dns` *via **Route 53*** (`aws-elb`)
  * Challenge Handler for `http` *via **S3*** (`aws-s3`)
  * Installer *via **IAM Server Certificate*** (`aws-iam`)
  * Installer *via **IAM + ELB*** (`aws-elb`)
* CloudFlare:
  * Challenge Handler for `dns`
* Microsoft IIS
  * Challenge Handler for `http` (`iis`)
  * Installer (`iis`)
* Microsoft DNS:
  * Challenge Handler for `dns` (`msdns`)
* Microsoft Windows
