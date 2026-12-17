# Shared AI engineering standard

Applies to ChatGPT, Codex, Copilot, other AI coding agents and human contributors. Repository-specific instructions and approved business rules may add constraints; never weaken security or privacy. Read relevant existing documentation and code before making changes.

## Before starting
- Confirm repository, exact approved base branch and commit, issue scope, acceptance criteria, owner and reviewer. The default branch may not be the maintained development branch.
- Check for overlapping work. Use one task and its own branch; do not overwrite other work, force-push, auto-merge or deploy.
- Cloud-agent execution requires owner authorization for the repository, provider and scope, verified secret/record clearance (including history and configuration), and an approved spending limit. If a sensitive value or record is suspected, stop immediately; report only path/category, not values.
- Identify the actual language, project structure, tooling, build/test commands and compatibility requirements rather than assuming a uniform stack.

## Engineering safeguards
- Never expose credentials, tokens, private keys, connection strings with real secrets, identifiable health/research records, internal exports or confidential logs in tasks, fixtures, prompts, screenshots, PRs or artifacts. Use synthetic fixtures. No production access, live SQL, deployments, service restarts or live migrations. Do not grant agent permissions or enable external providers.
- Preserve least privilege and server-side authorization, especially site/tenant/context and function rights where applicable. Deny by default; hiding UI is not access control.
- Preserve existing contracts and business semantics. Parameterize SQL, avoid destructive migration, validate schema and row identity, preserve late arrivals, retries/idempotency, error handling, transactions, audit and safe rollback as applicable. Never silently discard data.
- Keep UI responsive, avoid expensive eager queries, preserve cancellation and stale-response behavior. For analytics, verify denominator, null/unknown/missing values, deduplication, and scope against approved rules.
- Discover existing CI and build/test commands; verify configuration and test isolation before running. Run only approved local/synthetic checks. Do not bypass or disable failing required checks, change test assertions to make them pass, or claim tests were run when they were not.

## Delivery and allocation
- Prefer small tasks with independent review. Lead scopes an issue; approved implementer works on separate branch; independent reviewer examines change; owner authorizes merge and separately authorizes deployment.
- Select a specialist under .github/agents based on the task, and coordinate scope in the issue. Profiles are reusable roles, not separate subscriptions or active agents. Do not auto-dispatch.
- Record issue, approved base/head SHA, changed files, actual build/test results, security/privacy and compatibility impact, rollout and rollback considerations. Mark blocked checks explicitly.
- For documentation-only rollout, do not touch application code, deployments, existing CI, secrets, data or dependency versions.
