# RoadRunner Privacy Statement

RoadRunner is a self-hosted application server. The operator is the person or organization that runs RoadRunner and controls the data it processes.

By default, RoadRunner sends no application data, credentials, logs, or telemetry to Spiral Scout or the RoadRunner maintainers.

## Request data

RoadRunner passes HTTP requests to PHP workers and returns their responses to clients. Requests can contain personal data, such as IP addresses and form fields. Headers and cookies can contain credentials or session tokens.

RoadRunner can store uploaded files in a temporary directory. It attempts to remove these files after it processes the request.

## Logs and retention

HTTP logs can include client IP addresses and request URLs with query strings. The operator [configures logging](../lab/logger.md) and decides who can read the logs, how long to keep them, and when to delete them.

## Metrics, traces, and third-party services

The operator chooses whether to expose [metrics](../lab/metrics.md) and where to send [OpenTelemetry traces](../lab/otel.md). Both plugins are disabled by default.

The operator selects the third-party services that receive data. For example, RoadRunner can send jobs to a message broker or traces to a monitoring service. The operator manages data access, retention, and deletion in each service.

For questions about your data or to request deletion, contact the operator of the application you use.
