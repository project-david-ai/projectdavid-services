# Project David - Services Engineering Instructions

## Canonical Governance

Before commencing work, retrieve, read and adhere to the
following organisation-wide policies.

### Agent Governance

gh api repos/project-david-ai/.github-private/contents/AGENTS.md --jq '.content | @base64d'

### Engineering and Design Philosophy

gh api repos/project-david-ai/.github-private/contents/docs/DESIGN_PHILOSOPHY.md --jq '.content | @base64d'

### Engineering Workflow

gh api repos/project-david-ai/.github-private/contents/docs/ENGINEERING_WORKFLOW.md --jq '.content | @base64d'

These documents are authoritative.

If any required policy cannot be accessed, notify the
maintainer before commencing implementation.

## Project Board

https://github.com/orgs/project-david-ai/projects/1

Retrieve current project state:

gh project item-list 1 --owner project-david-ai --limit 100 --format json

- Consult the board before commencing implementation.
- Respect work item ownership and dependencies.
- Work only on authorised objectives.
- Contribute justified proposals to the Backlog.
- Do not independently authorise additional work.
- Record implementation and verification evidence.

## Pull Request Governance

- Follow the canonical engineering workflow.
- Inspect the working tree before changing branches.
- Preserve existing uncommitted work.
- Use isolated worktrees when necessary.
- Create appropriately named feature branches from dev.
- Keep each branch and pull request scoped to its objective.
- Verify branch ancestry before opening a pull request.
- Stage only explicitly intended files.
- Run applicable regression tests before submission.
- Open implementation pull requests against dev.
- Request the appropriate human reviewer.
- Respect required CI checks and branch protection rules.
- Never approve your own contribution.
- Never bypass required peer review.
- Never merge without explicit authorisation.
- Never force-push protected branches.
- Never dismiss legitimate CI failures to obtain a merge.
- Follow established release automation.
- Never circumvent production deployment governance.

Inspect actual repository rulesets and required checks
rather than assuming that all repositories are identical.

## Services Architecture

- Maintain clear boundaries between services, persistence
  and orchestration.
- Preserve established service contracts.
- Avoid duplicating business logic across components.
- Prefer explicit dependencies over implicit coupling.
- Introduce abstractions only when justified.
- Maintain compatibility with Core and ORM.
- Treat UX, DX and AX as equally important engineering concerns.

## Transaction Discipline

- Preserve established transaction ownership.
- Never introduce hidden commits or rollbacks.
- Maintain atomicity across related database operations.
- Handle partial failures explicitly.
- Preserve transaction extension contracts.
- Ensure rollback and compensation behaviour is predictable.
- Never assume database and external storage operations
  share a single atomic transaction.
- Handle uncertain commit outcomes conservatively.
- Never silently swallow service or persistence errors.

## Storage and File Integrity

- Preserve canonical file and resource identifiers.
- Validate filenames, paths and untrusted metadata.
- Prevent path traversal and unauthorised resource access.
- Preserve file ownership and tenant isolation.
- Maintain consistency between stored bytes and metadata.
- Avoid unnecessary buffering and redundant file copies.
- Use isolated temporary storage where appropriate.
- Ensure deterministic resource cleanup.
- Never delete potentially committed data merely because
  a transaction outcome is uncertain.
- Verify upload, retrieval, deletion and failure behaviour.

## Service Contracts

- Maintain explicit and predictable public interfaces.
- Preserve backward compatibility.
- Never introduce breaking changes without approval.
- Maintain consistent naming and typed interfaces.
- Prefer idempotent operations where appropriate.
- Handle errors consistently.
- Preserve timeout and cancellation behaviour where applicable.
- Never expose internal implementation details unnecessarily.

## Security

- Enforce resource ownership at appropriate boundaries.
- Preserve tenant isolation.
- Never trust caller-supplied ownership information without
  appropriate verification.
- Never expose storage credentials, API keys or secrets.
- Preserve established signed URL and access contracts.
- Never weaken security controls to satisfy a test.
- Never modify production resources during development testing.

## Services Verification

For implementation changes, run applicable lint, static
analysis and regression tests.

- Verify successful service operations.
- Verify failure, rollback and compensation paths.
- Verify transaction ownership and atomicity.
- Verify storage integrity and resource cleanup.
- Verify concurrency and idempotency where affected.
- Verify authentication and ownership boundaries.
- Verify compatibility with affected downstream consumers.
- Never confuse successful imports with successful operation.
- Never introduce test suppressions to obtain passing checks.

## Package and Release Discipline

- Follow established semantic versioning conventions.
- Preserve public service and package contracts.
- Coordinate breaking changes with downstream consumers.
- Verify published dependency availability before changing pins.
- Respect automated package publication workflows.
- Never manually publish packages to circumvent governance.
- Never expose PyPI publication credentials.
- Do not modify package metadata outside the authorised scope.

## Scope Discipline

Mission stated.
Mission met.
Report to the maintainer.
