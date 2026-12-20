# Security policy

## Supported versions

Only the latest release is supported with security fixes. Please upgrade
to the newest release before reporting an issue that may already be fixed.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub's private
vulnerability reporting for this repository:

https://github.com/suorcd/openbao-plugin-secrets-nebula/security/advisories/new

Do not open a public issue for a suspected vulnerability. Include the
plugin version, OpenBao version, and enough detail to reproduce the
problem. You can expect an acknowledgement within a few days.

This plugin handles CA private keys and issues node certificates, so
reports involving key disclosure, unauthorized certificate issuance, or
revocation bypass are treated as high priority.
