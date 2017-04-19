This page documents useful reference information regarding the specifics of the Let's Encrypt CA (LE) service.  The information here was current at the time it was updated, but may be out of date.  Always see the source material for the official details.

## Rate Limits

Full details can be found [here](https://letsencrypt.org/docs/rate-limits/).

| Metric                            | PROD   | STAGE  |
|-----------------------------------|--------|--------|
| Certs/Registered Domain/Week      | 20     | 30,000 |
| Duplicate Certificate/Week        | 5      | 30,000 |
| Max Registrations/IP Address/Hour | 500    | 500    |
| Max Pending Authorizations        | 300    | 300    |
| Max Failed Validations            | [5](https://community.letsencrypt.org/t/failed-validation-limit-validation-ip-addresses-and-authorization-lifetime/31520) | > 5 |

* LE uses a sliding window for rate limiting so if you hit a rate during the week, the limit will be relaxed one week after the metric started accumulating -- not from time you hit the limit.
* **Registered domains** are the part of the domain you pay for to a registrar as calculated by the [Public Suffix List](https://publicsuffix.org/).
* Certs are considered **Duplicate Certs** if they have the *exact* same names ignoring case and ordering.
* The "Failed Validations" limit is measured per account, per hostname, per hour.

## Expirations

| Entity           | PROD | STAGE
|------------------|------|------
| Challenge Tokens | [1 week](https://community.letsencrypt.org/t/does-a-challenge-token-expires/13436) | ?
| Identifier Authorization<sup>1</sup> | ~~[60](https://community.letsencrypt.org/t/authorization-recycling/24387/3)~~ [30](https://community.letsencrypt.org/t/failed-validation-limit-validation-ip-addresses-and-authorization-lifetime/31520) days | ~~60~~ 30 days
| Certificates     | [90 days](https://community.letsencrypt.org/t/pros-and-cons-of-90-day-certificate-lifetimes/4621) | 90 days

<sup>1</sup> *Identifier Authorizations originally expired after [10 months](https://community.letsencrypt.org/t/renewal-process/3971) but this was reduced to [60 days](https://community.letsencrypt.org/t/authorization-recycling/24387/3) as part of a set of [API changes](https://community.letsencrypt.org/t/upcoming-api-changes/17947) rolled out in August 2016.  Additionally, Authorizations that have more than 24 hours remaining till expiration are recycled on subsequent Identifier Authorization requests, as part of the new "Authorization Recycling" feature.*

## Feature Limitations

| Feature        | PROD | STAGE 
|----------------|------|-------
| SAN Names/Cert | 100  | 100

## ACME Protocol Divergences

The Boulder CA server that power the LE project diverges from the ACME Spec in a few areas.

The complete list can be found here:
* [Boulder ACME Divergences](https://github.com/letsencrypt/boulder/blob/release/docs/acme-divergences.md)

Some **notable** differences from this list:
* Boulder does not allow `tel` URIs in the registrations contact list.
* Boulder does not implement the `status`, `applications` or `certificates` fields in the registration object.
* Boulder does not implement the `new-application` resource.  Instead it implements `new-cert`.
* Boulder does not provide a `Retry-After` header when a user hits a rate-limit.
* Boulder uses a modifies style of key roll-over.
* Boulder does not implement the `reason` field for the `revoke-cert` endpoint and defaults to `unspecified` for all requests.
* Boulder implements `tls-sni-01` and not `tls-sni-02` validation method.
* Boulder does not implement `oob-01` validation method.
