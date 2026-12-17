# Shared AI engineering workflow

This is a project-agnostic standard. Adapt it to the actual repository without weakening existing security instructions. Agent files define reusable roles with restricted tool aliases; they do not activate external providers, grant access or launch tasks.

| Specialist | Responsibilities |
|---|---|
| DBA specialist | Review database and query design, schema safety, data integrity and performance. |
| Security reviewer | Independently review authorization, privacy, secrets and secure design. |
| QA specialist | Add focused synthetic regression tests and record verified test results. |
| UI/UX specialist | Improve approved interface, navigation, accessibility and responsiveness. |
| Integration specialist | Design and implement approved reliable interfaces and data synchronization. |
| Performance reviewer | Review resource usage, responsiveness and query efficiency. |
| DevOps reviewer | Review CI, build, packaging, release and rollback readiness. |
| Documentation specialist | Maintain approved documentation and usage guidance. |
| Research and standards reviewer | Evaluate research questions and technical standards from approved material. |

## Coordination

Owner approves provider/repository scope, data clearance, budget and task baseline. Lead creates scoped issue. Implementer works on separate branch. Reviewer checks the change independently; CI evidence and owner approval precede merge. Deployment always requires separate authorization. Do not default to a stale default branch. Cloud agent readiness is not inferred from installing profiles.

New repositories: copy this standard from an approved clean source, inspect and preserve repo-specific instructions, commit only the metadata, and validate discovery in the client. User-level Copilot CLI profiles can be installed under ~/.copilot/agents with user-level instructions in ~/.copilot/copilot-instructions.md. This local setup must be performed per workstation. Personal GitHub accounts do not gain organization-wide cloud agent inheritance simply by making a repository named .github.

Dependency automation and GitHub Actions are repository-specific; inspect package ecosystems, update policies, workflows, secrets and deployment triggers before enabling. Do not install a one-size-fits-all workflow or Dependabot schedule.
