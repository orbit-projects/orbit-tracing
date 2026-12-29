# Orbit Tracing: development

This repository adapts Core tracing interfaces to the OpenTelemetry SDK. Keep OpenTelemetry's
provider local to this plugin and preserve Core's public `Tracer`/`Span` boundary.

## Local setup and checks

Install Orbit Core and the `orbit-testing` development package from the package sources configured
for development. Then run the checks below:

```bash
python -m pip install -e '.[dev,otlp-http]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
python -m build
```

The test suite uses an in-memory OpenTelemetry exporter and Orbit's test client. It does not
require an OTLP collector, remote exporter credentials, or live ingress.

## Change guidance

- Keep one isolated `TracerProvider`; do not install a process-global provider implicitly.
- Maintain lifecycle ownership of the exporter and test shutdown after normal use and cancellation.
- Keep attribute validation aligned with the Core span protocol and OpenTelemetry primitive types;
  test signed integer limits, non-finite floats, homogeneous arrays, and size bounds.
- Validate propagation header count/size and restore attached context in `finally` blocks.
- Do not add exception messages, request bodies, credentials, or arbitrary Core data to spans.
- Update README examples and architecture, operations, and security guidance when changing limits,
  provider behavior, or propagation.

Follow the repository contribution guide, governance, code of conduct, and security policy. Keep
tests deterministic and report the exact OpenTelemetry SDK/exporter versions validated.

## Release readiness

Before publication, align the alpha version and supported Python 3.11–3.14 range across
`pyproject.toml`, `CHANGELOG.md`, and release notes. Inspect the wheel and source distribution for
the Core tracing adapter, plugin, license, typing marker, and dependency metadata. Keep OTLP HTTP
and gRPC exporters as optional extras and do not add OpenTelemetry to Orbit Core's runtime path.

Review the SDK boundary and lifecycle. Confirm the plugin creates and owns an isolated
`TracerProvider`, never installs or mutates a process-global provider, and shuts down its exporter
through the documented off-loop lifecycle. Keep CLI flush results limited to exporter acceptance;
do not equate a successful flush with backend ingestion. Validate the wrapper remains outside Core
`Runtime`, with lifespan and non-HTTP ASGI scopes passing through unchanged.

Check span attribute types and size bounds, including signed 64-bit integers, finite floats,
homogeneous primitive arrays, and rejection/sanitization of unsupported values. Preserve the rule
that exception objects/messages, request bodies, credentials, and arbitrary Core data are not
copied into spans. For W3C propagation, verify opt-in extraction, unique bounded headers, invalid or
duplicate header handling, context restoration in `finally`, and explicit application-owned
outbound injection. Do not imply automatic instrumentation, client ownership, sampling, metrics,
logs, or dashboards.

Record in-memory exporter tests and hosted CI separately from OTLP backend validation. A live
exporter release check should identify SDK/exporter versions, HTTP or gRPC transport, collector
version/configuration, TLS/auth settings, flush timeout, shutdown/cancellation behavior, and
propagation path exercised. The in-memory exporter does not establish collector acceptance or
ingestion; state external backend gaps explicitly.
