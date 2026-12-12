# Novera Performance Monitoring

**Document version:** 0.1  
**Status:** Proposed specification; system and gaming status interfaces are in the architecture baseline, while metrics and sampling policy require review.

## Purpose

Expose useful system and gaming performance information without duplicating kernel/service telemetry or creating unnecessary monitoring overhead.

## Architecture and functionality

A Novera System API monitoring interface may present selected CPU, GPU, memory, storage, temperature, and pressure information where available. PSI is listed as a planned gaming/performance technology, not an approved telemetry contract. Metric definitions, sampling intervals, history, and user-facing placement are decisions for review. Monitoring must distinguish unavailable data from zero and must not infer device capabilities from missing readings.

## Dependencies and integrations

Use standard Linux interfaces and existing device/service telemetry; integrate with the Novera System API and, if approved, Novera System Monitor and Gaming Service. Avoid a separate always-on daemon unless justified.

## Security and performance

Do not expose another user's processes or sensitive command-line data. Limit access to per-process details, redact sensitive fields, and retain no history by default until retention is approved. Use event-driven or bounded-rate sampling, with monitoring disabled or reduced when not visible where practical.

## Testing requirements

Test missing sensors, permission restrictions, metric units and freshness, high load, service loss, multiple devices, data redaction, and measured CPU/memory overhead.

## Implementation stages

1. Select metrics and document their source and units.
2. Implement read-only, permission-aware collection.
3. Add UI consumers and optional sampling controls.
4. Measure overhead and verify data minimization.