# Changelog

All notable changes to Orbit Tracing are recorded here.

## [Unreleased]

### Documentation

- Replace workspace checkout commands and current publication-status text in public guides.

### Fixed

- Reject invalid Unicode in service names, span names, and attributes before SDK export.
- Serialize manual trace flush and provider shutdown, including cancellation while an exporter call
  is still running.
- Construct Core control action results using the keyword-only `summary` field so the tracing
  exporter flush action works with current Core releases.
