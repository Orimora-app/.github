# Security Policy

We take the security of Orimora and the data our users entrust to it seriously.
This policy applies to the Orimora plugin and integration repositories. The
application has its own, more detailed policy:
[orimora/SECURITY.md](https://github.com/Orimora-app/orimora/blob/main/SECURITY.md).

## Supported versions

Security fixes are provided for the **latest release** of each plugin only.

## Reporting a vulnerability

Please report security issues privately to **security@orimora.com**.

Do **not** open a public GitHub issue for security problems.

Include as much of the following as you can:

- Which plugin or integration is affected, and its version.
- A description of the issue and its impact.
- Steps to reproduce (proof-of-concept, request samples).
- The version of the host application (Obsidian, n8n, WordPress, Kirby) and of
  the Orimora instance involved.

## What to expect

| Stage                  | Target                                 |
| ---------------------- | -------------------------------------- |
| Acknowledgement        | within **2 business days**             |
| Triage & severity      | within **5 business days**             |
| Fix or mitigation plan | communicated after triage, by severity |
| Public disclosure      | coordinated with you after a fix ships |

We will keep you informed throughout and credit you in the release notes if you
wish.

## Safe harbor

We will not pursue or support legal action against researchers who make a
good-faith effort to comply with this policy, only interact with accounts and
installations they own or have explicit permission to test, avoid privacy
violations, data destruction and service degradation, and give us a reasonable
time to remediate before any public disclosure.

## Out of scope

- Vulnerabilities in the host application itself (Obsidian, n8n, WordPress,
  Kirby) — please report those upstream.
- Vulnerabilities in third-party dependencies without a demonstrated impact on
  the plugin.
- Reports from automated scanners without a working proof-of-concept.
