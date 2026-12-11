# AMQP 1.0 Jobs driver

Use `driver: amqp1` to publish and consume background jobs with brokers that implement [OASIS AMQP 1.0](https://docs.oasis-open.org/amqp/core/v1.0/amqp-core-overview-v1.0.html), such as [Apache ActiveMQ Artemis](https://artemis.apache.org/components/artemis/), RabbitMQ 4.x, and [Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-amqp-protocol-guide). The driver communicates over standard AMQP 1.0 sender and receiver links without broker-specific HTTP management APIs. For AMQP 0.9.1 with RabbitMQ management features, use the [AMQP driver](amqp.md).

## Named Connections

Define each named broker connection under the top-level `amqp1` section and select it from a pipeline with `config.connection`. RoadRunner rejects pipeline creation if `config.connection` is empty, references an unknown connection, or uses a connection without `addr`. There is no implicit default connection or localhost fallback, and each pipeline opens its own broker connection, session, and links. Connection names are separate from [named worker pools](overview-queues.md#named-worker-pools).

| Option | Default | Meaning |
| --- | --- | --- |
| `addr` | Required | Broker URI (`amqp://`, `amqps://`, or `amqp+ssl://`) with a non-empty host. Do not mix URI userinfo with a `sasl` block. |
| `hostname` | Empty | Hostname sent in the AMQP `Open` frame (for example `vhost:/` for RabbitMQ 4.x virtual hosts). |
| `container_id` | Empty | Container identifier sent in the AMQP `Open` frame. |
| `idle_timeout` | `1m` | AMQP connection idle timeout duration (`>= 0`). |
| `max_frame_size` | `65536` | Maximum AMQP frame size in bytes (minimum `512` when set). |
| `sasl` | None | Explicit SASL authentication options (`mechanism` and credentials). |
| `tls` | None | Client TLS options. Valid only with `amqps://` or `amqp+ssl://` addresses. |

### SASL

Configure SASL authentication under `amqp1.<name>.sasl` instead of embedding credentials in `addr`.

| Option | Default | Meaning |
| --- | --- | --- |
| `mechanism` | Required | SASL mechanism: `anonymous`, `plain`, `external`, or `xoauth2`. |
| `username` | Empty | Username for `plain` (required) or `xoauth2`. |
| `password` | Empty | Password for `plain`. |
| `identity` | Empty | Authorization identity for `external`. |
| `token` | Empty | Bearer token for `xoauth2` (required). |
| `max_frame_size` | `0` | Optional SASL maximum frame size override for `xoauth2`. |

### TLS

Configure TLS options under `amqp1.<name>.tls` when using `amqps://` or `amqp+ssl://`. RoadRunner enforces TLS 1.2 as the minimum protocol version.

| Option | Default | Meaning |
| --- | --- | --- |
| `root_ca` | Empty | Path to a PEM bundle of trusted CA certificates appended to the system certificate pool. |
| `cert` | Empty | Path to the client PEM certificate (requires `key`). |
| `key` | Empty | Path to the client PEM private key (requires `cert`). |
| `server_name` | Empty | Explicit TLS `ServerName` used for certificate verification and SNI. |
| `insecure_skip_verify` | `false` | Disables server certificate verification. Use only for local testing. |

{% hint style="info" %}
When `hostname` overrides the AMQP `Open` hostname (for example `vhost:/` on RabbitMQ 4.x) and `tls.server_name` is empty, RoadRunner preserves the host from `addr` as the TLS `ServerName` so certificate validation matches the broker host.
{% endhint %}

## Configuration

{% tabs %}

{% tab title="ActiveMQ Artemis" %}

{% code title=".rr.yaml" %}

```yaml
version: '3'
rpc:
  listen: tcp://127.0.0.1:6001
server:
  command: php consumer.php
amqp1:
  artemis:
    addr: "amqp://artemis:artemis@127.0.0.1:5672"
jobs:
  consume: ["tasks"]
  pipelines:
    tasks:
      driver: amqp1
      config:
        connection: artemis
        address: "tasks"
        priority: 10
        prefetch: 10
        redial_timeout: 60
```

{% endcode %}

{% endtab %}

{% tab title="RabbitMQ 4.x" %}

RabbitMQ 4.x uses Address Format v2 (`/queues/<queue>` and `/exchanges/<exchange>/<routing-key>`) and requires the exchange and queue to exist on the broker before RoadRunner attaches links.

{% code title=".rr.yaml" %}

```yaml
version: '3'
rpc:
  listen: tcp://127.0.0.1:6001
server:
  command: php consumer.php
amqp1:
  rabbitmq:
    addr: "amqp://guest:guest@127.0.0.1:5672"
    hostname: "vhost:/"
jobs:
  consume: ["tasks"]
  pipelines:
    tasks:
      driver: amqp1
      config:
        connection: rabbitmq
        priority: 10
        prefetch: 10
        sender:
          address: "/exchanges/app/tasks"
        receiver:
          address: "/queues/tasks"
```

{% endcode %}

{% endtab %}

{% tab title="TLS and SASL EXTERNAL" %}

{% code title=".rr.yaml" %}

```yaml
version: '3'
rpc:
  listen: tcp://127.0.0.1:6001
server:
  command: php consumer.php
amqp1:
  rabbitmq_tls:
    addr: "amqps://127.0.0.1:5671"
    hostname: "vhost:/"
    sasl:
      mechanism: external
    tls:
      root_ca: "/etc/certs/ca.pem"
      cert: "/etc/certs/client.pem"
      key: "/etc/certs/client.key"
jobs:
  consume: ["tasks"]
  pipelines:
    tasks:
      driver: amqp1
      config:
        connection: rabbitmq_tls
        sender:
          address: "/exchanges/app/tasks"
        receiver:
          address: "/queues/tasks"
```

{% endcode %}

{% endtab %}

{% endtabs %}

## Pipeline Options

Each pipeline under `jobs.pipelines.<name>.config` requires `connection` and at least one of `address`, `sender`, or `receiver`. Omitting `receiver.address` and `address` creates a publish-only pipeline (`jobs.Resume` and `jobs.Pause` return an error). Omitting `sender.address` and `address` with `sender.anonymous: false` creates a consume-only pipeline (`jobs.Push` returns an error).

| Option | Default | Meaning |
| --- | --- | --- |
| `connection` | Required | Name of a connection section under `amqp1`. |
| `address` | Empty | Shared AMQP 1.0 address for both sender and receiver links when side-specific addresses are empty. |
| `priority` | `10` | Default job priority when `rr_priority` is absent or zero in a message (`>= 0`). |
| `prefetch` | `10` | Receiver link flow credit and local queue limit (`0` uses `10`). |
| `redial_timeout` | `60` | Maximum exponential-backoff reconnect time in seconds before emitting a pipeline restart command (`0` uses `60`). |
| `sender` | Default object | Sender link configuration. |
| `receiver` | Default object | Receiver link configuration. |

### Sender

Configure outbound link behavior under `jobs.pipelines.<name>.config.sender`. RoadRunner sets `MessageHeader.Priority` explicitly to OASIS default `4` and sets `ContentType` to `application/json`.

| Option | Default | Meaning |
| --- | --- | --- |
| `address` | `config.address` | Target address for outgoing messages. Overrides top-level `address`. |
| `anonymous` | `false` | Attaches an anonymous sender (`target=""`) and routes each message using the `x-to` header or fallback `sender.address`. The `x-to` header is removed before sending. |
| `capabilities` | `["queue"]` | Target capabilities sent during attach for non-anonymous senders. Set `[]` to omit capabilities. |
| `durability` | `none` | Target terminus durability policy: `none`, `configuration`, or `unsettled_state`. |
| `durable` | `true` | Marks outbound AMQP messages as durable. |
| `ttl` | `0s` | Optional AMQP message TTL duration (`>= 0s`). |
| `delay_annotation` | `x-opt-delivery-time` | Annotation key and value encoding for delayed jobs: `x-opt-delivery-time` (`int64` UTC epoch ms), `x-opt-delivery-delay` (`int64` ms), `x-opt-scheduled-enqueue-time` (timestamp), or `none`. |

{% hint style="info" %}
Non-anonymous sender and receiver links default `capabilities` to `["queue"]` so brokers such as Apache ActiveMQ Artemis create ANYCAST point-to-point addresses by default, while RabbitMQ 4.x ignores it on explicit paths. Set `capabilities: []` on topic or multicast addresses where no capability should be sent.
{% endhint %}

### Receiver

Configure inbound link behavior under `jobs.pipelines.<name>.config.receiver`.

| Option | Default | Meaning |
| --- | --- | --- |
| `address` | `config.address` | Source address for incoming messages. Overrides top-level `address`. |
| `capabilities` | `["queue"]` | Source capabilities requested during link attach. Set `[]` to omit capabilities. |
| `durability` | `none` | Source terminus durability policy: `none`, `configuration`, or `unsettled_state`. |
| `expiry_policy` | `session_end` | Source terminus expiry policy: `link_detach`, `session_end`, `connection_close`, or `never`. |
| `link_name` | `roadrunner-<uuid>` | Receiver link name sent during AMQP attach. |
| `selector` | Empty | SQL-style AMQP 1.0 selector filter expression (`apache.org:selector-filter:string`). |
| `requeue_on_fail` | `false` | Settles worker `nack` calls with `Modified(DeliveryFailed=true)` when `true` instead of `Rejected`. |

## Delivery, Settlement, and Reconnection

With manual acknowledgment (`auto_ack: false`), deliveries remain unsettled until the worker responds:

- `Ack` settles the AMQP delivery with `Accepted`.
- `Nack` calls `NackWithOptions` using `receiver.requeue_on_fail`: it sends `Modified(DeliveryFailed=true)` when `true` and `Rejected` when `false`.
- `NackWithOptions` with `requeue: true` and a positive `delay` republishes the job with that delay and accepts the original delivery.
- `Requeue` republishes the message with updated headers and delay, then settles the original delivery with `Accepted` (falling back to `Modified(DeliveryFailed=true)` if republishing fails).

When `auto_ack: true` is set, the listener accepts the message before queuing it for PHP and skips broker disposition during worker settlement, `Pause`, and reconnection.

`jobs.Pause` detaches the receiver link, releases prefetched broker deliveries, releases unstarted manual-ack jobs in RoadRunner's local queue with `Released`, keeps unstarted `auto_ack` jobs in the local queue, and leaves the connection and sender active so `jobs.Push` keeps working. Calling `jobs.Resume` re-attaches a new receiver session and link.

When a connection or link closes unexpectedly, RoadRunner stops the active listener, drops unsettled manual-ack items bound to the closed link from its local queue so the broker redelivers them, retries connection and link setup using exponential backoff up to `redial_timeout` (with each dial attempt capped at `10s`), restores the receiver link if the pipeline was consuming, and emits a pipeline restart event if backoff expires.

When consuming messages from external AMQP 1.0 or JMS producers without `rr_*` headers, RoadRunner joins multi-chunk `Data` sections, falls back to `Value` binary or string payloads (such as JMS `TextMessage`), resolves the job ID from `rr_id`, `Properties.MessageID`, or a new UUID, defaults missing `rr_job` to `auto`, and maps standard scalar, symbol, UUID, binary, and timestamp `ApplicationProperties` into job headers.

## Runtime Declaration

You can declare `amqp1` pipelines dynamically over RPC with `jobs.Declare`. Pass `driver: "amqp1"` and flat string options (comma-separated strings for capability lists and Go durations such as `"30s"` for `sender_ttl`).

| Key | Corresponding Pipeline Option |
| --- | --- |
| `connection` | `connection` (required) |
| `address` | `address` |
| `priority` | `priority` |
| `prefetch` | `prefetch` |
| `redial_timeout` | `redial_timeout` |
| `sender_address` | `sender.address` |
| `sender_anonymous` | `sender.anonymous` |
| `sender_capabilities` | `sender.capabilities` (comma-separated, `""` for empty) |
| `sender_durability` | `sender.durability` |
| `sender_durable` | `sender.durable` |
| `sender_ttl` | `sender.ttl` |
| `delay_annotation` | `sender.delay_annotation` |
| `receiver_address` | `receiver.address` |
| `receiver_capabilities` | `receiver.capabilities` (comma-separated, `""` for empty) |
| `receiver_durability` | `receiver.durability` |
| `receiver_expiry_policy` | `receiver.expiry_policy` |
| `link_name` | `receiver.link_name` |
| `selector` | `receiver.selector` |
| `requeue_on_fail` | `receiver.requeue_on_fail` |

{% code title="declare.php" %}

```php
<?php

declare(strict_types=1);

use Spiral\Goridge\RPC\RPC;

$rpc = RPC::create('tcp://127.0.0.1:6001');
$rpc->call('jobs.Declare', [
    'driver' => 'amqp1',
    'name' => 'dynamic-tasks',
    'connection' => 'artemis',
    'address' => 'dynamic-tasks',
    'prefetch' => '10',
    'delay_annotation' => 'x-opt-delivery-time',
]);
```

{% endcode %}

## Health Check and OpenTelemetry

The `amqp1` driver implements [HealthChecks](../lab/health.md): `Status()` reports HTTP `200` when the broker connection is active and HTTP `503` when disconnected or stopped.

With [OpenTelemetry](../lab/otel.md) enabled, the driver records spans for `amqp1_push`, `amqp1_listener`, `amqp1_run`, `amqp1_pause`, `amqp1_resume`, `amqp1_state`, and `amqp1_stop`, and propagates W3C `TraceContext`, `Baggage`, and `Jaeger` headers case-insensitively across broker deliveries.
