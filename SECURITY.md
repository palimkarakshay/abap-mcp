# Security policy

## Supported versions

Only the latest release on npm receives security fixes.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub:
**Security → Report a vulnerability** on this repository
(https://github.com/palimkarakshay/abap-mcp/security/advisories/new).

Do not open a public issue for a security problem. You can expect a first
reply within 7 days. Once a fix is released, the advisory is published with
credit to the reporter unless you ask otherwise.

## Scope

abap-mcp analyses ABAP source text offline and does not connect to an SAP
system. Reports of particular interest: code execution or file access outside
the intended paths when processing untrusted ABAP input, and supply-chain
issues in the published package.
