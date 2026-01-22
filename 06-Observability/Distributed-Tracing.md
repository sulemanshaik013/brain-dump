# Distributed tracing

Correlating a request across services: trace/span propagation and exporting trace ids through logs.

## Source code and examples

- [LogTraceReporter (demo-tracing-through-logs)](https://github.com/KrzysztofKowalczyk/demo-tracing-through-logs/blob/master/tracing-with-logback-json-classic/src/main/groovy/demo/export/LogTraceReporter.groovy) - emitting trace ids into structured logs with Logback.
