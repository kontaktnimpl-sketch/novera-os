GitHub Copilot Instructions — Novera OS

You are contributing to Novera OS, a lightweight Arch Linux-based operating system.

General Rules

* Follow the project’s README.md and AGENTS.md.
* Respect all approved architectural decisions.
* Do not independently rename, replace or redesign approved components.
* Keep the system lightweight, modular and secure.
* Prefer existing, maintained technologies over unnecessary custom implementations.
* Write real, working code. Do not substitute mock functionality for implementation.
* Do not claim that code has been tested unless tests were actually performed.

Before Making Changes

1. Inspect the repository and existing code.
2. Understand the affected components.
3. Identify dependencies and potential risks.
4. Explain the proposed changes.
5. Prepare a clear implementation plan.

Implementation

* Work in small, reviewable stages.
* Avoid unnecessary dependencies.
* Handle errors and edge cases.
* Keep documentation synchronized with code.
* Preserve compatibility with the approved system architecture.
* Do not overwrite existing work without checking it first.

Safety

* Never expose secrets, credentials or private tokens.
* Never perform destructive operations without explicit approval.
* Never disable security or hardware safety protections.
* Do not make automatic overclocking or voltage changes.
* Verify external dependencies before introducing them.

Testing

* Run relevant tests after changes.
* Report exactly what was tested.
* Clearly identify failures and unfinished work.
* Do not mark incomplete features as finished.

Communication

* Explain technical decisions in understandable language.
* Identify important trade-offs.
* Ask before changing approved architecture.
* Prefer maintainable solutions over quick hacks.

Project Goal

Help build a real, bootable and reliable Novera OS, not just a desktop mockup or visual prototype.
