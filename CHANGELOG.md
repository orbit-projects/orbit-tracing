# Changelog

All notable changes to Orbit Tracing are recorded here.

## [Unreleased]

### Fixed

- Serialize manual trace flush and provider shutdown, including cancellation while an exporter call
  is still running.
- Construct Core control action results using the keyword-only `summary` field so the tracing
  exporter flush action works with current Core releases.
