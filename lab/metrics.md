# Metrics

RoadRunner offers metrics plugin, which provides an embedded metrics server based
on [Prometheus](https://prometheus.io/). The metrics plugin allows users to monitor the performance and health of their
applications and servers by collecting and displaying various metrics.

## Observing Application Server Metrics

To observe application server metrics, you can enable the metrics plugin by adding a `metrics` section to your
configuration file.

**Here is an example:**

{% code title=".rr.yaml" %}

```yaml
version: "3"

metrics:
  address: 127.0.0.1:2112
```

{% endcode %}

After enabling the metrics plugin, you can access the Prometheus metrics by visiting the `http://127.0.0.1:2112/metrics` URL. `metrics.address` accepts a single address string or a list of addresses. The metrics plugin provides several general metrics that apply to all plugins and specific metrics for each supported plugin.

### General Metrics

The general metrics provided by the metrics plugin include:

- `{{plugin}}_total_workers` - Total number of workers used by the plugin.
- `{{plugin}}_worker_memory_bytes` - Single worker's memory usage.
- `{{plugin}}_workers_memory_bytes` - Total worker's memory usage.
- `{{plugin}}_worker_state` - Worker's current state.
- `{{plugin}}_workers_ready` - Number of workers currently in ready state.
- `{{plugin}}_workers_working` - Number of workers currently in working state.
- `{{plugin}}_workers_invalid` - Number of workers currently in invalid, killing, destroyed, errored, inactive states.

{% hint style="info" %}
`{{plugin}}` is the concatenation of the rr + plugin name. For example, for the `jobs` plugin, the metric would
be `rr_jobs_total_workers`.
{% endhint %}

Per-worker memory metrics have a `pid` label. Worker-state metrics have `pid` and `state` labels. Pool totals have no plugin-defined labels.

The `http`, `grpc`, `jobs`, `temporal`, and `centrifuge` plugins export the general metrics. The `centrifuge` plugin uses the `rr_centrifugo` prefix, for example `rr_centrifugo_total_workers`.

The general metrics count all workers in the plugin, including dynamically allocated workers from [automatic scaling](../php/auto-scaling.md). No metric reports the dynamic worker count separately. For a single pool, compare `{{plugin}}_total_workers` with `num_workers` to see the scaled-up workers. When `num_workers` is `0`, the base pool size equals the host logical CPU count. When `jobs.pools` defines named pools, `rr_jobs_total_workers` sums all pools without a pool label. For Temporal, `rr_temporal_total_workers` counts both the workflow worker and the activity worker pool.

### Runtime Metrics

The metrics plugin registers the Go runtime and process collectors from the Prometheus client library. They export `go_*` and `process_*` metrics on the same endpoint. The [Grafana dashboards](dashboards/dashboards.md) use `process_start_time_seconds`, `go_memstats_heap_inuse_bytes`, and `go_goroutines`.

### Prefix and Labels

When several services run RoadRunner, add a prefix or constant labels to the metrics that the RoadRunner plugins provide, such as `rr_jobs_total_workers` or `rr_http_request_total`.

{% code title=".rr.yaml" %}

```yaml
version: "3"

metrics:
  address: 127.0.0.1:2112
  # Prefix added to metric names without a separator. Include a trailing underscore if needed.
  prefix: "myapp_"
  # Added as constant labels to each metric.
  labels:
    service: my-microservice
```

{% endcode %}

With this configuration, the metrics plugin exposes `rr_jobs_total_workers` as `myapp_rr_jobs_total_workers{service="my-microservice"}`.

Both options apply to RoadRunner plugin metrics on `metrics.address`: [general](#general-metrics), HTTP, gRPC, Redis, and JOBS metrics. The [runtime metrics](#runtime-metrics) and the [application metrics](#application-metrics) keep their names and labels. The Temporal SDK metrics use a separate endpoint and their own `prefix`. See [Temporal Metrics](#temporal-metrics).

{% hint style="warning" %}
A label name that a plugin metric already uses, such as `pid`, `state`, `status`, `grpc_method`, `driver`, `job`, or `source`, causes a registration error. RoadRunner reports the error at startup and stops.
{% endhint %}

### HTTP Metrics

{% hint style="info" %}
To enable specific HTTP metrics, you need to add an HTTP middleware called `http_metrics` to the `http.middleware`
section of your configuration file.

**Here is an example:**

{% code title=".rr.yaml" %}

```yaml
http:
  middleware: [ "http_metrics" ]
```

{% endcode %}

{% endhint %}

The HTTP metrics provided by the metrics plugin include:

- `rr_http_request_total` - Total number of handled HTTP requests after server restart.
- `rr_http_request_duration_seconds` - HTTP request duration.
- `rr_http_requests_queue` - Requests currently inside the metrics middleware, including requests waiting for a worker and requests being processed.
- `rr_http_uptime_seconds` - Plugin uptime in seconds.
- `rr_http_no_free_workers_total` - Total number of NoFreeWorkers errors.

The request counter and duration histogram have a `status` label. A response body written without an explicit status records `status="200"`. The duration histogram has finite buckets from `0.005` through `60` seconds, including `20`, `30`, and `60` for slow requests.

The duration histogram includes downstream request execution. The `http_metrics` and `http_metrics:post` spans described in [OpenTelemetry](otel.md) measure work before and after the downstream handler. Their duration does not change histogram duration.

With the [dynamic allocator](../php/auto-scaling.md), a request that gets a worker after a scale-up does not increment `rr_http_no_free_workers_total`. The counter increments when a scale-up attempt adds no worker, or when the retry after a scale-up also times out.

### gRPC Metrics

The gRPC metrics provided by the metrics plugin include:

- `rr_grpc_requests_queue` - Requests currently inside the gRPC interceptor, including requests waiting for a worker and requests being processed.
- `rr_grpc_request_total` - Total number of handled gRPC requests after server restart.
- `rr_grpc_request_duration_seconds` - gRPC request duration.

The request counter has `grpc_method` and `status_code` labels. The duration histogram has a `grpc_method` label. The status value is the gRPC code name, such as `OK` or `Internal`.

### Redis Metrics

The Redis metrics provided by the redis plugin include:

- `rr_redis_pool_conn_idle_current` - Current number of idle connections in the pool.
- `rr_redis_pool_conn_stale_total` - Number of times a connection was removed from the pool because it was stale.
- `rr_redis_pool_conn_total_current` - Current number of connections in the pool.
- `rr_redis_pool_hit_total` - Number of times a connection was found in the pool.
- `rr_redis_pool_miss_total` - Number of times a connection was not found in the pool.
- `rr_redis_pool_timeout_total` - Number of times a timeout occurred when looking for a connection in the pool.

### JOBS Metrics

The JOBS metrics provided by the metrics plugin include:

- `rr_jobs_jobs_err` - Number of jobs that failed while processing in the worker.
- `rr_jobs_jobs_ok` - Number of successfully processed jobs.
- `rr_jobs_jobs_requeue` - Number of jobs requeued by worker responses.
- `rr_jobs_push_ok` - Number of successful job pushes.
- `rr_jobs_push_err` - Number of jobs that failed to push.
- `rr_jobs_requests_total` - Job push attempts for an existing pipeline.
- `rr_jobs_push_latency_bucket` - Histogram buckets for successful job push duration, in seconds.
- `rr_jobs_push_latency_sum` - Total duration of successful job pushes, in seconds.
- `rr_jobs_push_latency_count` - Number of successful job pushes observed by the histogram.

The push request counter and latency histogram have `driver`, `job`, and `source` labels. `job` is the pipeline name. `source` is `single` or `batch`. Each job in a batch is counted separately. The outcome counters have no plugin-defined labels.

The v6 Jobs plugin exports `rr_jobs_jobs_ok`, `rr_jobs_jobs_err`, `rr_jobs_push_ok`, and `rr_jobs_push_err` as counters instead of gauges. Their names do not change. Use `rate()` or `increase()` for dashboards that measure changes over time.

Failed and requeued worker responses no longer increment `rr_jobs_jobs_ok`. They increment `rr_jobs_jobs_err` or the new `rr_jobs_jobs_requeue` counter instead. Update success-rate queries to keep these outcomes separate. The job outcome counters measure processing attempts, not unique jobs.

For example, compare processing rates with these PromQL queries:

```promql
rate(rr_jobs_jobs_ok[5m])
rate(rr_jobs_jobs_err[5m])
rate(rr_jobs_jobs_requeue[5m])
```

### Kafka Metrics

Kafka consumer pipelines export Prometheus consumer poll and partition metrics on `metrics.address`. Producer-only pipelines do not emit consumer metrics.

| Metric | Type | Labels | Description |
| --- | --- | --- | --- |
| `rr_kafka_consumer_last_poll_timestamp_seconds` | Gauge | `pipeline` | Unix timestamp in seconds of the last completed Kafka consumer poll. |
| `rr_kafka_consumer_polls_total` | Counter | `pipeline` | Total number of completed Kafka consumer polls. |
| `rr_kafka_consumer_assigned_partitions` | Gauge | `pipeline` | Number of Kafka partitions currently assigned to the consumer. |
| `rr_kafka_consumer_partition_offset` | Gauge | `pipeline`, `topic`, `partition` | Last fetched record offset for a Kafka partition. |
| `rr_kafka_consumer_partition_committed_offset` | Gauge | `pipeline`, `topic`, `partition` | Latest committed offset for a Kafka partition (emitted only when `group_options` is set). |
| `rr_kafka_consumer_partition_high_watermark` | Gauge | `pipeline`, `topic`, `partition` | Latest observed high watermark offset for a Kafka partition. |
| `rr_kafka_consumer_nack_requeues_total` | Counter | `pipeline` | Total number of Kafka records requeued after Nack. |
| `rr_kafka_consumer_nack_dropped_total` | Counter | `pipeline` | Total number of Kafka records dropped after exhausting Nack retries. |

See [Kafka](../queues/kafka.md#metrics) for consumer configuration details.

### Temporal Metrics

The Temporal plugin exports two groups of metrics on two endpoints.

The RoadRunner worker metrics cover both the single workflow worker and the activity worker pool. They are the [general metrics](#general-metrics) with the `rr_temporal` prefix, for example `rr_temporal_total_workers`. The metrics plugin serves them on `metrics.address`.

The Temporal Go SDK metrics describe workflows, activities, pollers, and requests to the Temporal server. Examples are `temporal_request`, `temporal_workflow_completed`, and `temporal_workflow_task_execution_latency`. The plugin passes them through [Tally](https://github.com/uber-go/tally) to a separate Prometheus endpoint on `temporal.metrics.prometheus.address`, or to StatsD. The full list is in the [SDK metrics reference](https://docs.temporal.io/references/sdk-metrics).

The plugin adds two gauges to the SDK metrics:

- `rr_activities_pool_queue_size` - Active `Exec` calls in the activity worker pool, including calls waiting for a worker and calls executing a request. The plugin samples the value when an activity starts and when it ends.
- `rr_workflows_pool_queue_size` - Active `Exec` calls in the workflow worker pool. The plugin samples the value when it sends a batch of workflow commands to a worker and when the worker replies.

`temporal.metrics.prometheus.prefix` applies to the SDK metrics and to these two gauges. With `prefix: "foobar"`, the gauge name is `foobar_rr_activities_pool_queue_size`.

The SDK metric names do not have the `_total` and `_seconds` suffixes. `temporal.metrics.prometheus.type` selects the Prometheus type for SDK timers. The default `summary` exports `_sum`, `_count`, and `quantile` series. Set `histogram` to export `_bucket` series for `histogram_quantile()` queries. See [Temporal dashboard](dashboards/dashboards.md#temporal-dashboard) for the effect on the official Temporal SDK dashboard.

```yaml
version: "3"

temporal:
  address: 127.0.0.1:7233
  namespace: default

  # Temporal metrics
  #
  # Optional section
  metrics:

    # Metrics driver to use
    # Optional, default: prometheus. Available values: prometheus, statsd
    driver: prometheus

    # ---- Prometheus
    prometheus:
      # Server metrics address
      # Required for the production. Default: 127.0.0.1:9091, for the metrics 127.0.0.1:9091/metrics
      address: 127.0.0.1:9091
      # Prometheus type for SDK timers
      # Optional, default: summary. Available values: summary, histogram
      type: "summary"
      # Temporal metrics prefix
      # Default: (empty)
      prefix: "foobar"
```

#### Temporal StatsD

Set `temporal.metrics.driver` to `statsd` to send Temporal SDK metrics and the pool queue gauges to a StatsD server. Configure the StatsD options under `temporal.metrics.statsd`:

- `host_port` - StatsD server address and UDP port. Default: `127.0.0.1:8125`.
- `prefix` - Prefix prepended once as `<prefix>.` to every emitted metric name. Default: empty.
- `flush_interval` - Maximum interval between buffered UDP packet flushes. Default: `300ms`.
- `flush_bytes` - Maximum UDP packet size in bytes before flushing. Default: `1432`.
- `tag_format` - Wire format for StatsD tags: `datadog` (`|#key:value`), `influxdb` (`,key=value`), or `graphite` (`;key=value`).
- `tag_separator` - Legacy separator that appends tags as `<separator>key=value` to the metric name when `tag_format` is not set. Do not set `tag_format` and `tag_separator` together.
- `tags` - Map of static key-value tags sent with every metric. Values support `${ENV_VAR}` environment variable expansion.

When `tag_format` and `tag_separator` are both omitted, the plugin embeds sorted tags into the metric name separated by dots (`.key.value`).

```yaml
version: "3"

temporal:
  address: 127.0.0.1:7233
  namespace: default

  metrics:
    driver: statsd
    statsd:
      host_port: "127.0.0.1:8125"
      prefix: "samples"
      flush_interval: 300ms
      flush_bytes: 1432
      tag_format: "datadog"
      tags:
        env: "${ENVIRONMENT}"
```

## Application Metrics

The RoadRunner metrics plugin also allows you to publish application metrics to the server via RPC and collect them in
Prometheus. To do this, you need to register collectors in your configuration file.

**Here is an example:**

{% code title=".rr.yaml" %}

```yaml
version: "3"

rpc:
  listen: tcp://127.0.0.1:6001

metrics:
  address: 127.0.0.1:2112
  collect:
    registered_users:
      type: counter
      help: "Total registered users."
```

{% endcode %}

{% hint style="info" %}
Supported types for collectors include `gauge`, `counter`, `summary`, and `histogram`.
{% endhint %}

### Tagged metrics

You can also use tagged (labels) metrics to group values:

{% code title=".rr.yaml" %}

```yaml
version: "3"

rpc:
  listen: tcp://127.0.0.1:6001

metrics:
  address: 127.0.0.1:2112
  collect:
    registered_users:
      type: counter
      help: "Total registered users."
      labels: [ "type", "is_admin" ]
```

{% endcode %}

Choose either the basic configuration or this labeled configuration for `registered_users`. Every update to the labeled collector must include two label values, in the order `type`, `is_admin`.

### PHP client

The RoadRunner metrics plugin comes with a convenient PHP package that simplifies the process of integrating the plugin
with your PHP application.

#### Installation

To get started, you can install the package via Composer using the following command:

{% code %}

```bash
composer require spiral/roadrunner-metrics
```

{% endcode %}

#### Usage

After the installation, you can create an instance of the `Spiral\RoadRunner\Metrics\Metrics` class, which will allow
you to use the available class methods.

Use the [basic configuration](#application-metrics) for this example. Its collector has no labels:

{% code title="metrics.php" %}

```php
use Spiral\RoadRunner\Metrics\Metrics;
use Spiral\Goridge\RPC\RPC;

$metrics = new Metrics(RPC::create('tcp://127.0.0.1:6001'));

$metrics->add('registered_users', 1);
```

{% endcode %}

#### Labels

Using labeled metrics allows you to attach additional metadata to your metrics, which can be useful for filtering,
grouping, and aggregating the data.

**Some benefits of using labeled metrics include:**

- **Increased granularity:** You can attach multiple labels to a metric, allowing you to slice and dice the data in
  various ways.
- **Better organization:** Labels can help you group and organize your metrics, making it easier to find and understand
  the data you are looking for.
- **Simplified querying:** You can use labels to filter and aggregate your metric data, making it easier to extract
  meaningful insights from the data.

Use the [tagged configuration](#tagged-metrics) for this call. Pass one value for `type` and one for `is_admin`, in that order:

{% code title="metrics.php" %}

```php
// ...

$labels = ['guest', 'false'];

$metrics->add('registered_users', 1, $labels);
```

{% endcode %}

#### Declare metrics

In addition to sending metrics to the server, you can also declare metrics from your PHP application. This can be useful
if you want to dynamically declare custom metrics in your application.

**Here is an example of how to declare a custom metric:**

{% code title="metrics.php" %}

```php
use Spiral\RoadRunner\Metrics\Collector;

$metrics->declare(
    'earned_money',
    Collector::counter()->withHelp('Total earned money.'),
);

$metrics->add('earned_money', 100_000_000);
```

{% endcode %}

You can also declare the labeled collector in PHP instead of YAML. For this example, remove `registered_users` from `metrics.collect` before starting RoadRunner. A declaration does not change the labels of an existing collector. Use the two-label `add()` call above after this declaration:

{% code title="metrics.php" %}

```php
$metrics->declare(
    'registered_users',
    Collector::counter()->withHelp('Total registered users counter.')
        ->withLabels('type', 'is_admin'),
);
```

{% endcode %}

## API

### RPC API

RoadRunner provides an RPC API, which allows you to manage metrics in your applications using remote
procedure calls. The RPC API provides a set of methods that map to the available methods of
the `Spiral\RoadRunner\Metrics\Metrics` class in PHP.

#### Add

Add a value to a declared gauge or counter. A negative counter increment returns an RPC error. Use a gauge for values that must decrease.

{% code %}

```go
func (r *rpc) Add(m *Metric, ok *bool) error {}
```

{% endcode %}

#### Sub

Method is used to subtract a value from a declared metric (for gauge metrics only).

{% code %}

```go
func (r *rpc) Sub(m *Metric, ok *bool) error {}
```

{% endcode %}

#### Set

Method is used to set the value of a metric (for gauge metrics only).

{% code %}

```go
func (r *rpc) Set(m *Metric, ok *bool) (err error) {}
```

{% endcode %}

#### Declare

Method is used to register a new collector in Prometheus.

{% code %}

```go
func (r *rpc) Declare(nc *NamedCollector, ok *bool) error {}
```

{% endcode %}

#### Unregister

Method is used to remove a collector from the Prometheus registry.

{% code %}

```go
func (r *rpc) Unregister(name string, ok *bool) error {}
```

{% endcode %}

#### Observe

Method is used to observe the value of a metric (for histogram and summary metrics only).

{% code %}

```go
func (r *rpc) Observe(m *Metric, ok *bool) error {}
```

{% endcode %}
