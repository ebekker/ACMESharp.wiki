ACMESharp makes use of a ***Vault*** which is a repository to store and manage the state of the ACME protocol and persist various artifacts supporting different ACME operations.

The ***Vault Provider*** model allows different implementations of the Vault store to be supported.  A Vault Provider can manifest a concrete Vault implementation with specific operational characteristics (such as credentials, file paths or security attributes) by providing parameters to the Provider.

The combination of a specific Vault Provider along with specific Vault Parameters are captured in a ***Vault Profile***.  Vault Profiles can be defined on a per-user basis and multiple Profiles can indicate the same Provider with different Vault parameters yielding different Vault instances.

Vault Profiles are managed with the following ACMESharp POSH Module cmdlets:
  * `Get-ACMEVaultProfile`
  * `Set-ACMEVaultProfile`

While a user can define any number of Vault Profiles, two *built-in* Profiles are implicitly defined and resolve to a well-known set of default parameters.
  * **`:sys`** - the default system-wide Vault Profile which:
    * is based on the `local` Vault Provider
    * stores its content on disk at the path **`%ALLUSERPROFILE%\ACMESharp\sysVault`**
  * **`:user`** - the default user-specific Vault Profile which:
    * is based on the `local` Vault Provider
    * stores its content on disk at the path **`%LOCALAPPDATA%\ACMESharp\sysVault`**


| Vault Providers, Now and Future
--------------
| At this time, only a **`local`** Vault Provider is defined which stores its repository content as local folders and files.  In the future, Vault Providers supporting remote storage, such as cloud storage (e.g. S3, OneDrive, GDrive), SQL databases (e.g. SQLServer, PGSQL, MySQL, NuoDB) or NoSQL databases (e.g. DocumentDB, RavenDB, DynamoDB, Mongo) are planned.
