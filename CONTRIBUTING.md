# Contribution and maintenance conventions

These conventions guide future work across the portfolio. Each project may also define its own requirements.

## Workflow

1. Read the project's README and inspect the relevant code and existing tests.
2. Create a short-lived branch (for example, `fix/auth-session` or `docs/local-setup`).
3. Make a focused change and avoid unrelated formatting or dependency churn.
4. Run the scripts declared in that project's manifests. Record actual results; if a check cannot run, explain why.
5. Review the diff for correctness, accessibility where relevant, and sensitive data.
6. Open a pull request for significant changes, with context, verification and rollback notes when appropriate.

## Commit messages

Use a concise imperative description, optionally with a scope:

| Prefix | Purpose | Example |
| --- | --- | --- |
| `feat` | New behavior | `feat(interviews): add session summary` |
| `fix` | Bug fix | `fix(auth): handle expired session` |
| `docs` | Documentation | `docs: clarify local configuration` |
| `test` | Tests | `test(api): cover validation errors` |
| `refactor` | Internal restructuring | `refactor(queue): isolate job dispatch` |
| `chore` | Maintenance | `chore: update development tooling` |
| `ci` | Automation | `ci: run build checks on pull requests` |
| `security` | Security change | `security: validate untrusted input` |

Use a body for important context, decisions and verification. Preserve actual authorship and existing history; don't manufacture commits, backdate work or rewrite shared history just for appearance.

## Repository checklist

- README describes purpose, architecture, setup and verification.
- Configuration examples contain placeholders only; use local or hosted secret storage for real credentials.
- Dependencies have a reproducible installation path and are reviewed before upgrades.
- Build, lint and test commands are documented only when present.
- Important changes include regression tests when feasible and note any migration or deployment impact.
- Use sandbox accounts and synthetic records during verification.
- Releases and changelogs describe shipped changes rather than planned or unverified capabilities.

## Security

Avoid publishing tokens, passwords, real user records or internal logs in issues, commits and screenshots. If a credential was committed, treat it as potentially exposed: revoke or rotate it first, then coordinate removal from tracking and, if necessary, history remediation separately. Report sensitive issues privately to the repository owner.

See [Release and maintenance checklist](RELEASE_PROCESS.md) for release gates, versioning and rollback guidance.
