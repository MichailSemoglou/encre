# Security Policy

## Supported versions

| Version | Supported |
|---------|-----------|
| 1.1.x   | Yes       |
| 1.0.x   | No        |

## Reporting a vulnerability

Encre is an educational course repository. It does not expose network
services, process untrusted user input at runtime, or store credentials.
The principal security risks are dependency vulnerabilities in the Python
packages listed in `requirements.txt`.

If you discover a security vulnerability in Encre itself or in a pinned
dependency, please report it by email to:

**m.semoglou@tongji.edu.cn**

Include in your report:

- A description of the vulnerability and its potential impact.
- The affected version(s).
- Steps to reproduce or a proof-of-concept where possible.

Do not open a public GitHub issue for security vulnerabilities until a fix
has been prepared and coordinated with the maintainer.

The maintainer will acknowledge receipt within seven days and aim to release
a fix or mitigation within 30 days of a confirmed report.
