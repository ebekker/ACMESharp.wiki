This page hosts contributions by the community that complement or relate to ACMESharp.

Please note, these have not been vetted or tested and are not necessarily supported, so YMMV.

* [@Lone-Coder](https://github.com/Lone-Coder) has a [stand-alone client](https://github.com/Lone-Coder/letsencrypt-win-simple) that uses the ACMESharp client library and simplifies/automates lots of steps for Windows/IIS environments.
* [@webprofusion-chrisc](https://github.com/webprofusion-chrisc) has started a [front-end UI](https://github.com/ebekker/ACMESharp/issues/10#issuecomment-156808749) that calls out to the ACMESharp POSH module
* This [video](https://youtu.be/SVUY7ygbGm8) and this [sequel](https://youtu.be/nRnfAAjcaaM) shows how to use an older version of the library and PS module (by [icannotgetafreename](https://www.youtube.com/user/icannotgetafreename/about)).
* [@bseddon](https://github.com/bseddon) has contributed:
  * a [script](https://github.com/ebekker/ACMESharp/issues/76#issuecomment-174705344) to create/renew certificates
    * The script now lives [here](https://github.com/bseddon/acmesharp-script) by [Bill Seddon](https://github.com/bseddon)
    * An offshoot script lives [here](https://github.com/whereisaaron/acmesharp-update-certificate) by [Aaron Roydhouse](https://github.com/whereisaaron)
  * a [video](https://youtu.be/a2jYiGahea4) that shows you how to use his script
  * very active in the [issues list](https://github.com/ebekker/ACMESharp/issues) and has provided help on numerous occasions to the ACMESharp user base.  Thank you [@bseddon](https://github.com/bseddon)!
* [@animetauren](https://github.com/animetauren) has a [script](https://github.com/animetauren/ACMEAzure) that uses the ACMESharp client library and automates the steps to deploy a LE Cert to an Azure WebApps from requesting a certificate to uploading it to your Azure WebSite.
* [@RobBiddle](https://github.com/RobBiddle) contributed a PowerShell module [ACMESharpRoute53Automation](https://github.com/RobBiddle/ACMESharpRoute53Automation) which automates the ACMESharp process using Amazon Route53 DNS for Domain Validation
* [Chris Henderson](https://github.com/emcxh35_twitter) has contributed [this script](https://groups.google.com/forum/#!topic/acmesharp/f5ht6Go3Qxs) which helps automate the Manual MS-DNS validation for Exchange 2016.


### Mentions on other sites:
* [Blog post](https://weblog.west-wind.com/posts/2016/Feb/22/Using-Lets-Encrypt-with-IIS-on-Windows) by [Rick Strahl](https://github.com/RickStrahl)
* [Blog post](https://peter.hahndorf.eu/blog/letsencryptoniis.html) by [Peter Hahndorf](https://github.com/hahndorf)
* [Blog post](https://www.blog.anmtrn.com/azure/cert/powershell/2016/09/08/ACME-Azure/) by [Henry Robalino](https://github.com/animetauren)

### Misc and Related:
* A useful tool to help troubleshoot DNS challenges: https://unboundtest.com/
* [wat.ps1](https://github.com/lbehm/wat) An alternate Windows ACME client, written as a single PS script
