# SAST Scanning

VoteChain runs static application security testing (SAST) across both languages in the
repository, using the tool best suited to each:

## TypeScript / JavaScript — CodeQL

`.github/workflows/codeql.yml` runs GitHub CodeQL's `javascript-typescript` analysis with the
`security-extended` query pack. The job declares no `paths`/`paths-ignore` filter, so it analyses
every TypeScript/JavaScript source tree in the repository, not just `backend/` and `frontend/` —
this also covers `sdk/` (`sdk/src/*.ts`) and `bots/governance-alerts/index.ts`, both of which exist
in-tree and previously weren't called out here.

- **Triggers:** every push to `main`, every pull request targeting `main`, and a weekly scheduled
  run (`0 8 * * 1`, Mondays 08:00 UTC) to catch newly published CodeQL queries against unchanged
  code.
- **Results:** SARIF output is uploaded automatically by `github/codeql-action/analyze` and appears
  under the repository's **Security → Code scanning alerts** tab.
- **PR gate:** the `enforce-severity-gate` job queries the code scanning alerts API for the PR's
  ref after analysis completes and fails the workflow if any **open alert with `critical` or
  `high` security severity** exists. This is a required status check, so such PRs cannot merge
  until the finding is fixed or dismissed.

## Rust — cargo-audit + Clippy (CodeQL alternative)

CodeQL's Rust support does not have a stable, general-purpose query pack (unlike its
JavaScript/TypeScript, Python, Go, Java, C/C++, C#, and Ruby support), so running it against
`contracts/`, `indexer/`, and `api/` would give a false sense of coverage. Instead, Rust SAST is
covered by two tools already wired into CI:

| Concern | Tool | Where |
|---------|------|-------|
| Known-vulnerable dependencies (CVE/RUSTSEC advisories) | `cargo audit --deny warnings` | `.github/workflows/audit.yml` (dedicated job) and `ci.yml`'s `security-audit` job, both on every push/PR, plus scheduled runs |
| Common bug patterns, unsafe idioms, correctness lints | `cargo clippy --all-targets -- -D warnings` | `.github/workflows/ci.yml`'s `lint` job, on every push/PR |

Both are required status checks — a warning from either tool fails the workflow, which has the
same blocking effect on PRs that CodeQL's severity gate has for the TypeScript side.

If CodeQL later ships first-class Rust support, this document should be revisited and the
`analyze` job's `languages` matrix expanded to include `rust` again.

## Semgrep baseline (issue #649)

To catch new findings without re-litigating the whole repository on every PR, CI also runs
[Semgrep](https://semgrep.dev) with a **committed baseline** of pre-existing findings.

- **Where:** the `semgrep-baseline` job in `.github/workflows/ci.yml`, on every push to `main` and
  every pull request targeting `main`.
- **Rulesets:** `p/typescript`, `p/javascript`, `p/rust`, and `p/secrets` (the `p/secrets` ruleset
  is what catches accidentally committed credentials, which CodeQL's query packs do not cover).
- **Baseline file:** `.semgrep-baseline.json`, committed at the repository root. It is the JSON
  output of a full scan of the tree and records the fingerprints of every finding that existed
  when the baseline was last refreshed.
- **Gate:** the job runs `semgrep --config ... --baseline-commit`-style diffing via
  `semgrep ci --baseline-ref`/`semgrep scan --baseline-commit` against the committed baseline and
  **fails only when a finding is not present in the baseline**. Pre-existing findings are reported
  as informational and do not block the PR. This job is a required status check.

### Generating / refreshing the baseline

A maintainer refreshes the baseline when a batch of findings has been fixed (so the baseline
shrinks) or when a new ruleset is added (so the baseline grows):

```bash
# from the repository root, on an up-to-date main
semgrep scan \
  --config p/typescript --config p/javascript --config p/rust --config p/secrets \
  --json --output .semgrep-baseline.json
git add .semgrep-baseline.json
git commit -m "chore(security): refresh Semgrep baseline"
```

Refresh it in its own PR with no source changes, so the diff of the baseline file is reviewable on
its own. Never refresh the baseline in the same PR that introduces new code — that would silently
absorb the new findings.

### Triaging baseline findings

Every finding recorded in `.semgrep-baseline.json` must be triaged rather than left to rot:

1. Run the scan command above and list the findings (or read the `semgrep-baseline` job's
   informational output on a PR).
2. For each finding, decide **fix**, **false positive**, or **accepted risk**.
3. File a GitHub issue for each real finding, labelled `security` and `sast-baseline`, with the
   rule id, file path, line, and a suggested owner (the CODEOWNERS entry for that path, or the
   team that owns the crate/package). Link the issue from the triage table below.
4. When the fix lands, refresh the baseline (see above) so the finding drops out of it.
5. False positives and accepted risks are recorded in the triage table with the reason, and stay
   in the baseline so they keep being ignored by the gate.

| # | Rule | Path | Disposition | Issue / owner |
|---|------|------|-------------|---------------|
| — | — | — | — | _to be filled in by the triage pass_ |

The CodeQL `enforce-severity-gate` described above **remains in place** and is unaffected by the
Semgrep baseline: a `critical`/`high` CodeQL alert still blocks merge even if Semgrep reports
nothing new.

## Existing findings triage (issue #310 acceptance criterion)
=======

As of this writing, triaging **existing** open code-scanning alerts in the GitHub Security tab
requires `security_events`/code-scanning read access on the repository, which is outside what a
contributor PR can grant itself (the alert API returns `403` for accounts without that repo-level
permission — confirmed while preparing this change). A maintainer with admin or security-manager
access on `veracindarella/votechain-contracts` should run:

```
gh api repos/veracindarella/votechain-contracts/code-scanning/alerts --jq \
  '.[] | select(.state=="open") | {number, severity: .rule.security_severity_level, rule: .rule.id, path: .most_recent_instance.location.path}'
```

and either fix or dismiss (with a documented reason, e.g. "false positive" or "won't fix: accepted
risk") every alert with `security_severity_level` of `critical` or `high`, since those already
block merges via `enforce-severity-gate`. This section exists so that triage step isn't silently
skipped — it should be marked done here once a maintainer completes it, or converted into a
dedicated `SEC-0NN` finding if any alert turns out to be a real, unresolved vulnerability.

## Scan Frequency Summary

| Language | Trigger | Blocks PR on critical/high? |
|----------|---------|------------------------------|
| TypeScript/JavaScript | push to `main`, PR to `main`, weekly (Mon 08:00 UTC) | Yes — `enforce-severity-gate` |
| Rust | push to `main`, PR to `main` (via `ci.yml`/`audit.yml`) | Yes — any `clippy`/`cargo audit` failure blocks the required checks |
| TypeScript/JavaScript/Rust (Semgrep) | push to `main`, PR to `main` | Yes — any finding **not** in `.semgrep-baseline.json` fails `semgrep-baseline` |
