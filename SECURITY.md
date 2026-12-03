# Security Policy

The Bareos project believes that everyone should have access to quality
information needed to mitigate security risks.
We strive to adhere to industry best-practices to protect our community from
digital security threats.

This policy is intended to provide security researchers with a guideline for
submitting vulnerabilities and incidents to the Bareos project and to coordinate
handling and public disclosure.

## What to report

Please report any vulnerability, incident, or otherwise security-related problem
in Bareos and its
[associated imported dependencies](#associated-imported-dependencies).

Please also report any vulnerability, incident, or otherwise security-related
problem in any of the publicly available services that one would consider part
of the Bareos project.

## How to report
Please send any report via e-mail to security@bareos.org.

While there are no formal requirements, we really appreciate if your report
contains the following:
* A short summary of the problem
* The name or a description of the affected component(s)
* The version number(s) that you think are affected
* The environment where the issue was discovered (e.g. operating system,
  architecture, etc.)
* The steps to reproduce, if reproducible
* The way an attacker might exploit this
* The type of immediate impact when exploited (e.g. denial of service, privilege
  escalation, code execution)

Feel free to provide any additional useful information.

## What we expect from you
For futher coordination we will contact you using the e-mail address you sent
the report from.
**In case you don't want to be contacted, please state this in your initial
report.**

We want to make sure you get full recognition for your finding and report.
Thus, we would like to learn your full name, company and GitHub username, so we
can credit you appropriately.
We will not require you to share information that you do not want to share.

As we might have prior knowledge or have obtained your personal information
elsewhere, make sure that you **explicitly state if you don't want to be
credited**, or want specific attribution (e.g. no company, company only,
GitHub user only, etc.).

## What you can expect from us
First of all, we will try to respond to you within two days.
Please be patient with us.

Together with you, we will determine
* if what you reported is a vulnerability or an incident
* which components, packages and versions are affected
* a severity rating using CVSS v4
* a preliminary timeline for public disclosure

Based on that information we will then plan further actions.

We try to ship fixed versions of the software before publicly disclosing 
vulnerabilities.
However, all vulnerabilities, regardless of the fix status, will be disclosed as
soon as they are public.

## Supported Versions

Besides the `master`-branch of the project in the `next` repository, we maintain
the three newest major releases.
Binary packages of maintenance releases for the major-branches are only shipped
to customers with a subscription.
However, binary packages of the latest pre-release - which will also contain
every released fix - will be available to the general public.

| Repository                                           | Description           | Maintained         |
| ----------                                           | -----------           | ------------------ |
| [25](https://download.bareos.com/bareos/release/25/) | Bareos 25 releases    | :heavy_check_mark: |
| [24](https://download.bareos.com/bareos/release/24/) | Bareos 24 releases    | :heavy_check_mark: |
| [23](https://download.bareos.com/bareos/release/23/) | Bareos 23 releases    | :heavy_check_mark: |
| <= 22                                                | Older Bareos releases | :x:                | 
| [current](https://download.bareos.org/current/)      | latest pre-release    | :heavy_check_mark: |
| [next](https://download.bareos.org/next/)            | nightly build         | :heavy_check_mark: |

You can find an overview of previously publicly disclosed vulnerabilities in the
project's
[Security Advisories](https://github.com/bareos/bareos/security/advisories).

### End of Life versions
We will accept reports for versions that are not maintained anymore and that
will not receive fixes.
Our take on this is, that if it was important enough for you to look into it, it
is probably important enough to have a report.

## Associated Imported Dependencies
Over the years, Bareos has imported several external dependencies.
This usually happened whenever an upstream project we rely on had been
abandoned.

Technically we either forked the original repository or, more likely, just
merged the original code from the upstream repository into the Bareos
repository.

As there are no upstream maintainers for these projects anymore, we need to fix
any issues as part of the Bareos project.
With no upstream maintainers there is nobody else you could report a
vulnerability to, so we will accept reports for these components ourselves.

### List of associated imported dependencies

| What                             | Where is it?                  | Scope limitation                                           |
| ---------------------------------| ----------------------------- | ---------------------------------------------------------- |
| FastLZ                           | `core/src/fastlz/`            | none (fully covered)                                       |
| Lightning Memory-Mapped Database | `core/src/lmdb/`              | out-of-scope, report to the OpenLDAP project               |
| Scality Droplet                  | `core/src/droplet/`           | limited to functionality consumed by Bareos                |
| NDMJOB                           | `core/src/ndmp/`              | none (fully covered)                                       |
| CRC32                            | `core/src/stored/crc32/`      | currently unclear, report to us and we will figure it out  |
| MS-SQL Server Sample Code        | `core/src/win32/vdi/include/` | out-of-scope, report to Microsoft Security Response Center |
| laminas-form                     | [bareos/laminas-form]         | limited to functionality consumed by Bareos                |
| laminas-http                     | [bareos/laminas-http]         | limited to functionality consumed by Bareos                |

This list is non-exhaustive. If something is not mentioned here, we might just
have missed it.

[bareos/laminas-form]: https://github.com/bareos/laminas-form/
[bareos/laminas-http]: https://github.com/bareos/laminas-http/
