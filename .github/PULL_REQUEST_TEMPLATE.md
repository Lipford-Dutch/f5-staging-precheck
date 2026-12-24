## Summary

<!-- What does this change do, and why? Link any related issue or PR. -->

## Type of change

- [ ] Bug fix
- [ ] New check or feature
- [ ] Documentation
- [ ] CI / build / repository maintenance

## Verification

- [ ] `make check` (ShellCheck, `bash -n`, bats, dry-run smoke)
- [ ] `python3 -m pytest -q tests/python`
- [ ] `python3 -m ruff check src tests/python` and `python3 -m mypy --strict src`
- [ ] `make docs` builds cleanly (if docs, README or build scripts changed)

## Safety checklist

- [ ] `bigip-precheck` stays read-only: no request other than `GET` (plus token login/logout)
- [ ] No real IPs, hostnames, usernames or credentials anywhere in the diff (use `192.0.2.x` / `example.com`)
- [ ] `CHANGELOG.md` updated under `[Unreleased]` for user-visible changes
