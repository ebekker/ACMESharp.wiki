> NOTE:  This documentation applies to ACMESharp version 0.9.0 and later

The recommended approach to installing the latest release of the ACMESharp PowerShell client is from the [PowerShell Gallery](https://www.powershellgallery.com/) using the native `Install-Module` cmdlet.

The ACMESharp PowerShell client is composed of several PowerShell modules:
* [ACMESharp](https://www.powershellgallery.com/packages/ACMESharp) - core module that provides the majority of cmdlets and base functionality, including support for interacting with an ACME CA (Let's Encrypt), managing extension providers and some basic provider implementations
* [ACMESharp Providers](https://www.powershellgallery.com/items?q=Tags%3A%22acmesharp_ext%22) - various modules that add functionality to the ACMESharp core through the extension provider model.  (More info about the [Extension Provider Model](https://github.com/ebekker/ACMESharp/wiki/%5BWIP%5D-ACMESharp-Details#extension-provider-model).)

To install and use the PowerShell client, you need to:
1. install the core module 
1. install one or more extension modules based on your specific need
1. enable the extension module through the extension management cmdlets

## Default and Extended Providers

Several Extension Providers are included with the core PowerShell module and several others are available as extended Provided PowerShell modules.  (See what [extension types](https://github.com/ebekker/ACMESharp/wiki/%5BWIP%5D-ACMESharp-Details#extension-types) are possible.)

### ACMESharp Core Module

The core module includes support for the following providers out of the box:
* DNS Challenge Decoder for (`dns-01`)
* HTTP Challenge Decoder for (`http-01`)
* Manual Challenge Handler Provider for `dns` and `http` - generates instructions that must be implemented manually (`manual`)
* Default Vault Provider - simple, local file-based storage (`local`)
* Default PKI Tool via a pure .NET implementation based on [BouncyCastle](http://bouncycastle.org/csharp/index.html)) (`BouncyCastle`)
* *(no installers our provided out of the box)*

### ACMESharp Provider Modules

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
* OpenSSL Library
  * PKI Tool via OpenSSL native library, comes in x86 and x64 flavors (`OpenSSL-LIB`)
* OpenSSL CLI
  * PKI Tool via the OpenSSL CLI executable (`OpenSSL-CLI`)
