# Session Handoff — f5-staging-precheck

| Field | Value |
|---|---|
| **Date** | 2026-12-24 |
| **Repository** | `Lipford-Dutch/f5-staging-precheck` (moved from the `willyd61` account; old URLs redirect) |
| **Visibility** | Public |
| **Default branch / release** | `main`; latest release [`v1.0.0-alpha`](https://github.com/Lipford-Dutch/f5-staging-precheck/releases/tag/v1.0.0-alpha) (pre-release) |
| **Status** | **Released and in maintenance mode.** Development is paused until a later date or a transfer of ownership. |
| **Live site** | https://lipford-dutch.github.io/f5-staging-precheck/ (hero at `/`, guide at `/docs/`) |
| **Audience** | The next human or AI agent picking this up cold |

> **Security note for readers:** this file intentionally contains no lab IP addresses,
> hostnames, usernames or credentials. The repo is public. Ask the operator for lab
> access details out-of-band. Never commit them (see §11).

---

## 1. TL;DR

- The repo ships **two tools**: the Bash `check_multi` (`2.0.0-alpha`) and the Python
  `bigip-precheck` (`1.0.0a0`) — a **read-only** pre-upgrade / change-window readiness
  validator for F5 BIG-IP that produces an auditable **GO / NO-GO** verdict.
- `main` is green (pytest 129, ruff, mypy `--strict`, bats 44, ShellCheck, docs build).
- The docs site is **live and verified**. Pages source is **GitHub Actions**; `docs.yml`
  is the *only* deployer.
- `v1.0.0-alpha` is **published** as a GitHub pre-release; the stale `ALPHA` tag is retired.
- **Two owner decisions remain:** the licence (`LICENSE` says internal-use-only while the repo
  is public) and rotating a lab credential that was pasted into a chat session. See §2.

## 2. Immediate actions (priority order)

| Pri | Item | Owner | Detail |
|---|---|---|---|
| **P0** | Resolve the licence | Owner | `LICENSE` reads "Internal Use Only … external publication is prohibited", but the repository is public. Pick one: make the repo private again, or replace `LICENSE` (proprietary "all rights reserved" with a named copyright holder, or an open-source licence). This matters most to a buyer. |
| **P0** | Rotate the lab-host credential | Human | A password for the lab scripting host was pasted in plaintext in a chat. Treat as exposed. Never write it anywhere. |
| P1 | Replace synthesized fixtures with real captures | Agent + human | Run `bigip-precheck capture` on the lab host; the sanitized output is already in a `captures/` dir in the checkout there. Commit sanitized payloads only. |
| P2 | **PR C** — SNMP layer + REST↔SNMP cross-checks | Agent | `Source.SNMP` / `Source.CROSS` enum members exist but are unused. |
| P2 | **PR D** — HTML/Markdown reports, report signing, TMSH `load sys config verify` | Agent | `Source.TMSH` exists but is unused. `logging/integrity.py` already writes/verifies sidecar digests. |
| P3 | Install the Claude GitHub App on the repo | Human | Without it, PR events do not wake an agent; use scheduled check-ins instead. |

## 3. What was accomplished (PR history)

| PR | Outcome |
|---|---|
| #1 | Polished/hardened `check_multi` for alpha. |
| #2 | Audit, expanded tests, first published docs site. |
| #3 | **bigip-precheck phase A**: Python REST validator (config, REST client, system/HA checkers, gate, redaction, audit log). |
| #4 | **Phase B**: LTM/GTM object checkers, role auto-detection, pre/post snapshots + `diff`. |
| #5 | Live-device integration suite (`tests/live/`) + `capture` command. |
| #6 | **Bug fix found on real hardware:** unprovisioned module (HTTP 404) now reads as *absent* (`INFO`), not as four HIGH failures. |
| #7 | Official alpha: QA hardening, **security fix** (`Authorization` header redaction leaked the base64 payload), housekeeping, branding. |
| #8 | Merged `development` → `main`. |
| #9 | Fixed duplicate Pages deploy: one site, hero `/`, guide `/docs/`. |
| #10 | Sanitized remaining customer branding → Generals of Chaos. |
| #11 | Removed `jekyll-gh-pages.yml` again (it had been re-added and reintroduced the race). |
| #12 | Bumped package version `0.1.0` → `1.0.0a0`. |
| #13 | Added this handoff document. |
| #14 | Pointed docs and repo links at the `Lipford-Dutch` org. |
| #15 | Release prep: README status and badges, CHANGELOG release section, root `SECURITY.md`, PR template, `CODEOWNERS`, package metadata, docs site title. |

Verified this session: Docs workflow build **and** deploy succeed; live hero shows `1.0.0a0`;
`/docs/` and sub-pages return 200; 162 local links resolve; no stale customer branding.

## 4. Architecture & key design decisions

**Bias: never a silent PASS.** A check that cannot confirm health degrades to WARN/FAIL.
An unexpected checker exception becomes `FAIL` with `Source.INTERNAL`.

| Decision | Rationale |
|---|---|
| **Read-only by construction** | Only GETs (plus token login/logout). Nothing may mutate a BIG-IP. Preserve this. |
| **404 = `NotFound` = absence, not failure** | A 404 on a module collection means "not provisioned". `GET`s retry order in `clients/rest.py`: 401-refresh-once → 401/403 `AuthError` → ≥500 retry → **404 `NotFound`** → other ≥400 `UnexpectedResponse`. Genuine errors (auth, timeout, 5xx) still `FAIL`; partial absence still evaluates. |
| **`RestClient` Protocol + `FakeRestClient`** | The whole suite runs offline. Real-device tests are env-gated. |
| **Central redaction (`redaction.py`)** | Secrets never enter config models; resolved from env at runtime. Authorization regex captures the *entire* header value (`.+`), not first token. |
| **Coexistence with `check_multi`** | The Bash tool is untouched in behavior; Python tool lives in `src/bigip_precheck/`. |
| **Exit codes** | `0` GO · `2` NO-GO · `3` config error. |
| **Snapshots** | Schema-versioned pre/post object availability; `run --baseline` forces NO-GO on regression; `diff` exits `2` on regression. |
| **GO/NO-GO hinges on explicit blockers** | Verified by replay: LTM-only + valid license → GO; expired license → NO-GO (`system.license`). |

## 5. Repo map

```
bin/check_multi              Bash tool entrypoint          lib/  completions/  config/
src/bigip_precheck/
  cli.py                     Typer CLI (run, diff, capture, ...)
  checkers/                  system, ha, ltm, gtm (+ base, _icontrol, _objectcheck)
  clients/rest.py            httpx iControl REST client (token auth, retry, NotFound)
  core/                      context, gate, models, orchestrator, registry, exceptions
  config/                    loader (credential resolution), models (pydantic v2)
  logging/                   audit JSONL + integrity digests      reporting/  snapshot.py
  redaction.py  capture.py
tests/python/                129 offline tests; fixtures in tests/python/fixtures/icontrol.py
tests/live/                  env-gated real-device suite (skips unless BIGIP_LIVE_HOST set)
tests/*.bats                 44 Bash unit tests (tests/run_tests.sh)
scripts/                     build_docs.py (guide) · build_hero.py (landing) · shellcheck_all.sh
docs/                        Markdown sources for the guide (+ docs/bigip-precheck/)
.github/workflows/           ci.yml · docs.yml            qa-report/  demo-assets/  examples/
```

## 6. Run & test

```bash
python3 -m pip install -e '.[dev]'
python3 -m pytest -q tests/python          # 129 passed
python3 -m ruff check src tests/python     # clean
python3 -m mypy --strict src               # clean, 31 files
./tests/run_tests.sh                       # 44 bats tests
./scripts/shellcheck_all.sh                # ShellCheck
make docs                                  # builds ./site (gitignored)
```

Python ≥ 3.11 (`StrEnum`, `datetime.UTC`). Docs build needs `pip install -r requirements-docs.txt`
**with the same interpreter you run** (`python3 -m pip ...`).

**Live testing** (real BIG-IP): runs only from a machine that can route to the lab; the
cloud agent sandbox cannot (§8). Set `BIGIP_LIVE_HOST` and `BIGIP_LIVE_*` credentials, then
`pytest tests/live`. Runbook: `docs/bigip-precheck/LIVE-TESTING.md`. The operator's wrapper
script (`run-live-f5.sh`) is **not committed**; it exists only on the lab host.

## 7. CI/CD & GitHub Pages topology

- **A repository has exactly one Pages site.** One artifact, two sections:
  `/` ← `scripts/build_hero.py`, `/docs/` ← `scripts/build_docs.py`.
- `docs.yml` is the **sole deployer** (`environment: github-pages`, `concurrency: pages`).
  It is **path-filtered** (docs, README, build scripts, branding, workflow). A change that
  touches only `src/` does **not** redeploy; trigger it with `workflow_dispatch` (the hero
  reads versions from source).
- **Never re-add `jekyll-gh-pages.yml`.** It races `docs.yml` for the same site, runs on every
  push, and would publish a Jekyll render of the repo root over the hero page. This happened
  once already (re-added in `2dae283`, removed in #11).
- **Pages source must be "GitHub Actions"**, not "Deploy from a branch". (A run named
  "pages build and deployment" means branch mode is on.)
- `ci.yml` asserts the built layout and that every hero link resolves to a built file.
- `site/` is gitignored; do not commit build output.

## 8. Environment & access facts

- **Repo moved** from the `willyd61` user to the `Lipford-Dutch` org. GitHub tooling scoped to
  the old owner still works through redirects; cross-owner `add_repo` is blocked by the platform.
- **Cloud sandbox cannot reach the private lab.** The agent proxy returns `403 ... private/reserved
  range` for RFC1918 destinations. A TCP/TLS connect can *appear* to succeed — **always verify
  with a real HTTP request**, never a port probe.
- **GitHub API from an agent:** use `gh api` (REST) against the *old* name
  `repos/willyd61/f5-staging-precheck`, which redirects. GraphQL and `gh` porcelain commands
  (`gh pr`, `gh release list`, …) are refused; the built-in GitHub MCP tools were retired.
- **Git tag pushes are refused** by the agent git proxy (`unexpected disconnect`) even though
  branch pushes work. Create tags server-side through the releases API instead (§9).
- Without the Claude GitHub App installed, PR webhooks don't wake an agent — schedule check-ins.
- Conventions: **squash-merge**, title `Title (#N)`, PRs opened as **draft**, commits end with the
  attribution footer the session specifies. Historically merges required an explicit request.

## 9. Releases

`v1.0.0-alpha` is published as a **pre-release** from `main`. The old `ALPHA` tag (stale, with the
redaction leak) was deleted; its commit `0ceba32` remains in history.

To cut the next release:

1. Merge everything to `main` with CI green; move `CHANGELOG.md` `[Unreleased]` items into a new
   version section and update the compare links at the bottom of the file.
2. Bump `version` in `pyproject.toml` and `__version__` in `src/bigip_precheck/__init__.py`
   (PEP 440, e.g. `1.0.0a1` or `1.0.0`); bump `check_multi`'s version only if it changed.
3. Create the release and its tag in one server-side call (an agent cannot push tags):

```bash
gh api -X POST repos/willyd61/f5-staging-precheck/releases \
  -f tag_name=v1.0.0 -f target_commitish=main -f name="f5-staging-precheck 1.0.0" \
  -F prerelease=false -F draft=false -f body="$(cat notes.md)"
```

4. If `README.md` did not change, dispatch `docs.yml` so the hero page shows the new version.

## 10. Gotchas## 10. Gotchas & lessons learned

- `pytestmark` in a `conftest.py` does **not** propagate to tests — use an **autouse fixture** to
  gate live tests (the original attempt made them try real connections).
- `Settings.backoff_base_s` must be `> 0` (pydantic `gt=0`); tests use `0.001`.
- Circular import `clients` ↔ `core` is avoided with a `TYPE_CHECKING` guard in `core/context.py`
  and a lazy `__getattr__` in `core/__init__.py`. Don't "simplify" those away.
- PEP 440: the package version is `1.0.0a0`; the human-facing release/tag is `1.0.0-alpha`
  (equivalent).
- Fixture dates must be **relative to today** (`datetime.now(UTC) + timedelta(...)`), never
  literal: a hard-coded licence date aged into the expiry-warning window and broke CI.
- Typer's `Option(...)` defaults trip ruff B008 — ignored per-file by design.
- The first live run against real hardware found the 404 bug that 129 offline tests could not.
  Real-device captures are worth more than synthesized fixtures.
- `README.md` fence balance matters for the docs build; check fence count is even after edits.

## 11. Security constraints (non-negotiable)

- **Read-only.** No code path may modify a BIG-IP.
- **No real lab IPs, hostnames, usernames, or credentials in the repo** — fixtures use RFC 5737
  (`192.0.2.x`) and `example.com`. The repo is public.
- Secrets are resolved from environment variables at runtime; never stored in config models.
- `capture` scrubs secrets, `registrationKey`, and host/IP and **aborts on any detected leak**.
- No customer branding (the repo was sanitized to Generals of Chaos in #10).

## 12. Decision log

| Date | Decision | Why |
|---|---|---|
| 2026-07 | Coexist with `check_multi`; phased PRs; synthesized fixtures; package `bigip-precheck` | Lowest risk; incremental review. |
| 2026-08-11 | 404 → `NotFound` → INFO | Found on a real LTM-only VE; GTM 404s wrongly produced NO-GO. |
| 2026-08-11 | Redact entire `Authorization` value | `\S+` matched only the scheme, leaking base64. |
| 2026-09-02 | One Pages site, two sections | Two workflows were racing one site. |
| 2026-11-02 | Removed Jekyll workflow again (#11) | Re-added by mistake; reintroduced the race. |
| 2026-11-02 | Version `1.0.0a0` ↔ tag `v1.0.0-alpha`; do not reuse tag `ALPHA` | `ALPHA` is stale and contains the redaction leak. |
| 2026-12-24 | Published `v1.0.0-alpha` as a pre-release; deleted the `ALPHA` tag | Alpha, not production; the old tag pointed at vulnerable code. |
| 2026-12-24 | Enter maintenance mode | Development paused until a later date or a transfer of ownership. |

## 13. First actions for the next agent

1. `git fetch && git checkout main && git log --oneline -5` — confirm HEAD ≥ `ed6585e`.
2. Run the §6 checks; all must be green before any change.
3. Ask the owner whether the licence (§2 P0) is resolved and the lab credential is rotated.
4. Pick **P1 real captures** or **PR C (SNMP)**. Open work as a draft PR from a `claude/*` branch.
5. Before touching Pages: read §7. Before touching REST error handling: read the 404 row in §4.

## 14. Maintenance mode & transfer checklist

The project is **paused, not abandoned**: everything needed to resume or hand over is in the
repository.

**State on entering maintenance mode (2026-12-24)**
- Release `v1.0.0-alpha` published; `main` green on every CI job; docs site live.
- Only `main` remains; no open pull requests; issues and discussions are disabled.
- Private vulnerability reporting is **on** (the channel `SECURITY.md` points to).
- Recommended repository settings for the owner to apply (an agent's proxy refuses settings
  writes): Settings → General → *Automatically delete head branches*; turn off the unused
  **Wiki**; allow **squash merging only**. Settings → Code security → **Dependabot alerts** and
  **Dependabot security updates**. Optionally a branch ruleset on `main` requiring the CI checks.

**Resuming development**
1. Follow §13, then work through §2 from the top.
2. Re-run the live suite against a lab BIG-IP before trusting a new TMOS version (§6).

**Transferring ownership (due-diligence notes for a buyer)**
- *What is included:* two tools with tests (129 Python, 44 Bash), CI, a generated docs site,
  a demo kit (`demo-assets/`), and a QA report (`qa-report/PRODUCTION_READINESS.md`).
- *Licence:* resolve §2 P0 **before** any transfer; today the licence text and the public
  repository contradict each other, and no copyright holder is named.
- *Third-party dependencies:* Python packages in `pyproject.toml` (Typer, Rich, Pydantic,
  httpx, PyYAML) and Bash tools listed in `README.md` → Requirements.
- *Branding:* Generals of Chaos marks are in `demo-assets/branding/` and the hero page; replace
  them if the new owner rebrands.
- *Not in the repository:* lab access details, the operator's live-test wrapper script, and
  real device captures (all kept off the public repo on purpose).
- *Transfer mechanics:* GitHub → Settings → General → Transfer ownership. Pages, Actions
  history, releases and redirects move with the repository; the Pages URL changes with the
  new owner name, so update `REPO_URL` in `scripts/build_docs.py`, links in `README.md`,
  `SECURITY.md`, `pyproject.toml` and this file.
