# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| `v1.0.0-alpha` (bigip-precheck 1.0.0a0, check_multi 2.0.0-alpha) | Yes (maintenance mode: best effort) |
| Anything older, including the retired `ALPHA` tag | No |

The project is in **maintenance mode**: there is no active development, and
fixes are made on a best-effort basis.

## Reporting a vulnerability

Please **do not open a public issue or pull request** for a security problem.

Report it privately through GitHub's
[private vulnerability reporting](https://github.com/Lipford-Dutch/f5-staging-precheck/security/advisories/new)
(repository **Security** tab → **Report a vulnerability**). Include the affected
version or commit, the impact, and steps to reproduce. Do not include real device
addresses, hostnames or credentials; use RFC 5737 addresses such as `192.0.2.10`.

You can expect an acknowledgement when the report is triaged. Confirmed issues
are fixed on `main`, noted under `### Security` in [CHANGELOG.md](CHANGELOG.md),
and released as a new tag.

## Security design

- **`bigip-precheck` is read-only.** It issues only HTTP `GET` requests (plus
  token login/logout) and never changes a BIG-IP's configuration.
- **Secrets are never stored in configuration.** Credentials are read from
  environment variables at runtime, and all log, audit and report output passes
  through a central redaction layer (`src/bigip_precheck/redaction.py`).
- **`capture` sanitizes device payloads** and aborts if a secret or address
  would leak into a fixture.
- `check_multi` security practices (SSH keys preferred, `0600` temp files,
  audit trail) are documented in [docs/SECURITY.md](docs/SECURITY.md).

The repository must never contain real lab IPs, hostnames, usernames or
credentials. Test fixtures use RFC 5737 addresses and `example.com`.
