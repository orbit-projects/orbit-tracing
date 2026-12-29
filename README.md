# Orbit Tracing

`orbit-tracing` adapts Orbit Core's provider-neutral `Tracer` contract to an isolated
OpenTelemetry SDK provider. The package is optional: Core keeps its bounded `InMemoryTracer` and
does not depend on OpenTelemetry.

Install the adapter and, for OTLP over HTTP, its optional exporter extra:

Install this adapter and Orbit Core from the package sources configured for your application.
Add the `otlp-http` extra for HTTP export.

```python
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from orbit import Application, ApplicationConfig
from orbit.runtime import Runtime
from orbit_tracing import OpenTelemetryConfig, OpenTelemetryPlugin

application = Application(ApplicationConfig(name="orders"))
tracing = OpenTelemetryPlugin(
    OpenTelemetryConfig(service_name="orders-api"),
    exporter=OTLPSpanExporter(endpoint="http://localhost:4318/v1/traces"),
)
application.register_plugin(tracing)
runtime = Runtime(application, tracer=tracing)
# Wrap outside Runtime so remote context is active before Core starts its request span.
runtime = tracing.wrap_asgi(runtime)
```

The configured exporter is owned by the plugin's SDK provider. Orbit's application lifecycle shuts
the provider down off the event loop, flushing its batch processor. The adapter never changes
OpenTelemetry's process-global provider, so applications can compose its provider explicitly.
The plugin contributes a **Flush pending traces** action to Orbit CLI. It runs the bounded SDK
flush off the event loop and reports only whether the exporter accepted the queued spans.
Span names, identifiers, statuses, and attributes are translated to the Core `Tracer`/`Span`
contract; attributes are type-checked and bounded. Exception objects and messages are deliberately
not copied into spans. Attribute integers use OpenTelemetry's signed 64-bit range, and attribute
arrays must be homogeneous primitive values. Use `orbit-tracing[otlp-grpc]` for the optional OTLP gRPC exporter, or pass
another OpenTelemetry `SpanExporter` from the application.

Inbound W3C Trace Context extraction is opt-in: `wrap_asgi()` reads one bounded, unique
`traceparent` (and optional `tracestate`) from HTTP scopes and attaches valid context while Core
handles the request. Invalid or duplicate propagation headers are ignored. The wrapper must be
outside `Runtime`; lifespan and non-HTTP ASGI scopes pass through unchanged. For an outbound request,
call `tracing.inject_context(headers)` while a span is active, then let the application-owned client
send those headers. This package does not install automatic HTTP instrumentation or choose a client.
It does not provide metrics, logs, a sampling policy, or an observability dashboard.

OpenTelemetry's [Python instrumentation guide](https://opentelemetry.io/docs/languages/python/instrumentation/)
describes tracer-provider and span setup. Its [exporter guide](https://opentelemetry.io/docs/languages/python/exporters/)
covers OTLP HTTP/gRPC exporters and batch processors. No collector or live backend is required by
the unit tests, and none was exercised for this package.

## Documentation

The package-specific guides cover [architecture](docs/architecture/overview.md), [operations and security](docs/operations/README.md), and [development](docs/development/README.md), with [security guidance](docs/security/overview.md). The [documentation index](docs/README.md) links to the full package overview and project policies.

## Development

Install Orbit Core and the `orbit-testing` development package from the package sources configured
for development. Then use:

```bash
python -m pip install -e '.[dev,otlp-http]'
pytest
ruff check src tests
mypy
```

## Status

The package supports Python 3.11 through 3.14. Keep Core API compatibility aligned with the
documented tracing contract. Licensed under Apache-2.0.

