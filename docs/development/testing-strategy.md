# Novera Testing Strategy

**Document version:** 0.1  
**Status:** Proposed specification aligned with approved testing principles; required gates and supported hardware matrix require review.

## Purpose

Ensure Novera components are tested at the appropriate level and that claims of completion reflect observed results.

## Architecture and functionality

Testing should cover unit behavior, component integration, service/D-Bus contracts, package transactions, and end-to-end installation and boot. Feature tests should include permission denial, service failure, recovery, and other relevant negative paths. Desktop components require accessibility and resource-use checks. Installation, boot, updates, and recovery are explicit project testing requirements. Test environments must distinguish simulated behavior from real hardware/service integration; mocks may aid unit tests but are not substitutes for real implementation testing.

## Dependencies and integrations

Integrates with component-specific test runners, Arch package builds, disposable VMs or hardware test systems, and release review. Exact CI tooling, required checks, and supported-device coverage are not yet selected.

## Security and performance

Use disposable systems for destructive storage and package tests; never use personal data or production credentials. Test least-privilege denial paths and hardware-safety invariants. Measure performance with defined workloads and avoid reporting unsupported improvements.

## Testing requirements

Every change should have a test scope and recorded result. Release candidates must exercise installation, boot, updates, and recovery on supported configurations, plus relevant failure cases. Document unavailable hardware coverage and known limitations.

## Implementation stages

1. Approve test levels, required gates, and target matrix.
2. Add focused tests alongside component interfaces.
3. Establish disposable system and integration environments.
4. Define release evidence and limitation reporting.