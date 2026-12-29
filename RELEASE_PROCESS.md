# Release and maintenance checklist

This is the recommended maintainer workflow for the projects linked from [PROJECTS.md](PROJECTS.md). Apply it according to each project's maturity.

## Before merging

- Create a focused branch and a pull request describing intent, scope, validation, and migration impact.
- Use a reproducible lockfile and the repository's supported runtime. Run the project's actual lint, test, build and dependency security checks.
- Resolve high or critical dependency findings before releasing. Review any major upgrade and validate its migration rather than forcing an automated fix.
- Keep secret values in local ignored environment files or an approved secret store. Commit only placeholder examples. Revoke and rotate any credentials previously committed; deleting a file from the current branch does not erase Git history.
- Review changes to configuration, authorization, data storage and public APIs. Check documentation and rollback instructions.

## Versioning

Use Semantic Versioning (MAJOR.MINOR.PATCH) for projects with an established release contract. Increment PATCH for compatible fixes, MINOR for backward-compatible features, and MAJOR for breaking changes. Use a prerelease (for example, `v0.1.0-beta.1`) when the application is not yet stable.

## Publishing

1. Verify the intended default-branch commit and all required CI results.
2. Review changes since the previous tag. Write release notes covering user-facing changes, security fixes, breaking changes, known limitations and verification.
3. Tag the verified commit with the appropriate version and publish a GitHub release. Never create an empty release merely to increase activity.
4. If a deployment is required, configure secrets at the deployment provider and perform smoke checks using non-production test data.
5. Keep the previous known-good version available. If an issue is detected, stop rollout, restore that version when safe, document findings and ship a follow-up fix.

## Recurring maintenance

- Review automated dependency update proposals, security alerts and failed workflows regularly.
- Triage issues by impact; prefer small, reviewable fixes over sweeping unrelated changes.
- Update setup instructions, architecture notes, and examples when behavior changes.
- Keep commit history truthful. Use clear Conventional Commit-style titles (e.g. `fix(auth): validate token expiry`, `docs: clarify local setup`, `ci: validate pull requests`).

This document defines a process. It does not claim that every project is production-ready or that a release has been published.
