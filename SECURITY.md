# Security Policy

This policy applies to every repository in the [guitar0-net](https://github.com/guitar0-net) organization
and to the services they power: the [guitar0.net](https://guitar0.net) website, the
[REST API](https://api.guitar0.net/api/v1/docs/redoc/), and the Android and iOS apps.

## Supported versions

| Component                  | Supported                                       |
| -------------------------- | ----------------------------------------------- |
| Website and API            | The version currently deployed to production    |
| Mobile apps                | The latest release on Google Play and App Store |
| `expo-precision-metronome` | The latest published npm version                |

## Reporting a vulnerability

**Do not open a public issue, pull request, or discussion for security vulnerabilities.**

Report privately through one of these channels:

1. **GitHub private vulnerability reporting** (preferred): open the affected repository's
   **Security** tab and click **Report a vulnerability**.
2. **Email**: [guitar0.app@gmail.com](mailto:guitar0.app@gmail.com), if you do not have a GitHub account.

Please include:

- The affected component and version (or URL)
- A description of the vulnerability and its potential impact
- Steps to reproduce or a proof of concept
- A suggested fix, if you have one

## What to expect

- **Acknowledgement** within 48 hours.
- **Status update** with an assessment and a planned fix within 7 days.
- Once the fix is released, you will be **credited in the release notes** unless you prefer to stay anonymous.

Please give us a reasonable time to ship a fix before any public disclosure.

## Scope

In scope:

- Authentication and authorization bypasses
- Injection (SQL, command, template), XSS, CSRF, SSRF
- Exposure of user data through the API, website, or apps
- Insecure storage or transmission of data in the mobile apps
- Misconfigurations in the deployment code in [`infrastructure`](https://github.com/guitar0-net/infrastructure)
- Dependency vulnerabilities with a demonstrated, exploitable impact

Out of scope:

- Attacks that require physical access to a device or server
- Social engineering and phishing
- Denial of service without a realistic attack vector
- Reports from automated scanners without a proof of impact
- Missing security headers or best practices with no demonstrated exploit
