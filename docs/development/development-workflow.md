# Novera Development Workflow

**Document version:** 0.1  
**Status:** Proposed workflow aligned with repository collaboration principles; branch protection and required checks need review.

## Purpose

Provide a small, reviewable path from design or change proposal to tested, documented work while preserving approved architecture and existing contributions.

## Architecture and functionality

Before a major feature, contributors inspect existing project decisions, explain the proposed approach, identify dependencies and risks, prepare an implementation plan, and obtain approval when approved architecture or user data is affected. Work should be isolated in a branch and submitted for review before merging. Changes should include relevant documentation and tests, state limitations clearly, and never claim untested behavior. Exact branch naming, commit conventions, required reviews, and automated checks remain repository policy decisions.

## Dependencies and integrations

Integrates with GitHub source control and pull requests, AGENTS.md, Copilot instructions, the testing strategy, build system, and release management. No additional service is assumed.

## Security and performance

Review dependencies and scripts before adding them; never commit secrets. Do not perform destructive or data-changing operations without authorization. Keep change scope narrow and do not modify repository settings as part of ordinary contribution work.

## Testing requirements

Run relevant checks and report exact outcomes. Review diffs for unintended files, test relevant failure paths, and verify documentation paths and cross-references. Changes affecting approved architecture require explicit approval before implementation.

## Implementation stages

1. Inspect repository guidance and affected files.
2. Record design decisions, dependencies, and risks.
3. Implement in a focused branch with tests and synchronized documentation.
4. Submit for review and merge only after required approvals and checks.