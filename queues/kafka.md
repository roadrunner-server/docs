# Kafka driver

The Kafka driver is supported since RoadRunner version `2.11.0`. The Kafka driver has been reworked in `v2023.1.0`.
Apache Kafka is a distributed streaming system used for event stream processing, real-time data pipelines, and
large-scale stream processing.
Originally developed and open-sourced at LinkedIn in 2011, Kafka has quickly evolved from a messaging queue to a
full-fledged event streaming platform.
Now used by 80% of the Fortune 500, Kafka brings numerous benefits to virtually every industry and opens up countless
new use cases, large and small.

Version `2023.2.0` update:

- Added new `SCRAM-SHA-256` and `SCRAM-SHA-512` authentication mechanisms.

## Configuration

For direct partition consumption, use the [direct partitions example](#direct-partitions).

{% code title=".rr.yaml" %}

```yaml
# Kafka jobs driver
#
# This option is required to use the Kafka driver. Addrs can contain any number of addresses separated by commas (127.0.0.1:9092,127.0.0.1:9093,...)
# Kafka jobs driver
#
# This option is required to use the Kafka driver.
kafka:

  # Kafka broker addresses
  #
  # Required to use the Kafka driver
  brokers: [ "127.0.0.1:9092", "127.0.0.1:9002" ]

  # Ping to test the connection to Kafka
  #
  # Examples: "2s", "5m"
  # Optional, default: "10s"
  ping:
    timeout: "10s"

  # SSL/TLS configuration
  #
  # Optional, default: empty
  tls:
    # Secure connection timeout
    #
    # Examples: "2s", "5m"
    # Optional, default: "10s"
    timeout: "10s"
    
    # Path to the key file
    #
    # This option is required
    key: ""

    # Path to the certificate
    #
    # This option is required
    cert: ""

    # Path to the CA certificate, which defines the set of root certificate authorities that servers use, if required, to verify a client certificate. Used with the `client_auth_type` option.
    #
    # This option is optional
    root_ca: ""

    # Client auth type.
    #
    # This option is optional. Default value: no_client_certs. Possible values: request_client_cert, require_any_client_cert, verify_client_cert_if_given, require_and_verify_client_cert, no_client_certs
    client_auth_type: no_client_certs

  # SASL authentication options to use for all connections. Depending on the auth type, plain or aws_msk_plain sections might be removed.
  #
  # Optional, default: empty
  sasl:

    # ----------- 1. PLAIN and SCRAM auth section ---------------

    # Mechanism used for authentication
    #
    # Required for this section. Can be: 'aws_msk_iam', 'plain', 'SCRAM-SHA-256', 'SCRAM-SHA-512'
    mechanism: plain

    # Username to use for authentication.
    #
    # Required for the plain auth mechanism.
    username: foo

    # Password to use for authentication.
    #
    # Required for the plain auth mechanism.
    password: bar

    # Nonce.
    #
    # Optional for the SHA auth types. Empty by default.
    nonce: "foo"

    # If true, suffixes the "tokenauth=true" extra attribute to the initial authentication message.
    # Set this to true if the user and pass are from a delegation token.
    # Optional for the SHA auth types. Empty by default.
    is_token: false

    # Zid is an optional authorization ID to use for authentication.
    #
    # Optional, default: empty.
    zid: "foo"

    # -------------- 2. AWS_MSK_IAM auth section ------------------

    # AWS access key ID.
    #
    # Required
    access_key: foo

    # AWS secret access key.
    #
    #
    secret_key: bar

    # SessionToken, if non-empty, is a session/security token to use for authentication.
    # See the following link for more details:
    #
    # https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html
    session_token: bar

    # UserAgent is the user agent for the client to use when connecting
    # to Kafka, overriding the default "franz-go/<runtime.Version()>/<hostname>".
    # Setting a UserAgent allows authorizing based on the aws:UserAgent
    # condition key; see the following link for more details:
    #     https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-useragent
    user_agent: baz

jobs:
  pipeline_size: 100000
  pool:
    num_workers: 10
    max_jobs: 0
    allocate_timeout: 60s
    destroy_timeout: 60s

  pipelines:
    test-local-6:
      # Driver name
      #
      # This option is required
      driver: kafka

      # Driver's configuration
      #
      # Should not be empty
      config:

        # Pipeline priority
        #
        # If the job has priority set to 0, it will inherit the pipeline's priority. Default: 10.
        priority: 1


        # Auto-create topics for the consumer/producer
        #
        # Optional, default: false
        auto_create_topics_enable: false

        # Kafka producer options
        #
        # Optional; required only if Push/PushBatch is used.
        producer_options:

          # Kafka partitioning strategy
          # One of: Manual | Uniform | RoundRobin | LeastBackup | Sticky
          # Applies to records without a key; if a key is set, Kafka
          # uses key hashing for partition selection regardless of strategy.
          # Default: Uniform
          #
          # Manual: use an explicitly provided partition (e.g., message options);
          #         producing without a partition will fail.
          # Uniform: random, even distribution across partitions.
          # RoundRobin: sequentially cycle through partitions.
          # LeastBackup: choose the partition with the fewest buffered records.
          # Sticky: stick to a single partition for a short time to maximize batching.
          partitioning_strategy: Uniform

          # disable_idempotent disables idempotent produce requests, opting out of
          # Kafka server-side deduplication in the face of reissued requests due to
          # transient network problems.
          # Idempotent production is strictly a win, but does require the IDEMPOTENT_WRITE permission on CLUSTER
          # (pre-Kafka 3.0), and not all clients can have that permission.
          #
          # Optional, default: false
          disable_idempotent: false

          # required_acks sets the required acks for produced records.
          #
          # Optional, default: AllISRAcks. Possible values: NoAck, LeaderAck, AllISRAck
          required_acks: AllISRAck

          # max_message_bytes sets an upper bound on the size of a record batch, overriding the default 1,000,012 bytes.
          # This mirrors Kafka's max.message.bytes.
          #
          # Optional, default: 1000012
          max_message_bytes: 1000012

          # request_timeout sets how long Kafka brokers are allowed to respond to produce requests, overriding the default 10s.
          # If a broker exceeds this duration, it will reply with a request timeout error.
          #
          # Optional, default: 10s. Possible values: 10s, 10m.
          request_timeout: 10s

          # delivery_timeout sets a rough time of how long a record can sit around in a batch before timing out,
          # overriding the unlimited default. If idempotency is enabled (as it is by default), this option is only
          # enforced if it is safe to do so without creating invalid sequence numbers.
          #
          # Optional; default: Kafka's delivery.timeout.ms option. Possible values: 10s, 10m.
          delivery_timeout: 100s

          # transaction_timeout sets the timeout for a transaction, overriding the default 40s. It is a good idea to
          # keep this less than a group's session timeout.
          #
          # Optional, default: 40s. Possible values: 10s, 10m.
          transaction_timeout: 100s

          # compression_codec sets the compression codec to use for producing records.
          #
          # Optional; the default is chosen in the order preferred based on broker support. Possible values: gzip, snappy, lz4, zstd.
          compression_codec: gzip

        # Kafka consumer options. Needed to consume messages from the Kafka cluster.
        #
        # Optional, needed only if `consume` is used.
        consumer_options:

          # topics: adds topics to consume
          #
          # Default: empty. Required unless consume_partitions is set.
          # Regex is supported when consume_regexp is true.
          topics: [ "foo", "bar", "^[a-zA-Z0-9._-]+$" ]

          # consume_regexp sets the client to parse all topics passed to `topics` as regular expressions.
          # When consuming via regex, every metadata request loads *all* topics, so that all topics can be passed to
          # any regular expressions. Every topic is evaluated only once ever across all regular expressions; either it
          # permanently is known to match, or is permanently known to not match.
          #
          # Optional, default: false.
          consume_regexp: true

          # max_fetch_message_size sets the maximum number of bytes a broker will try to send during a fetch, overriding the default 50MiB.
          # Note that brokers may not obey this limit if it has records larger than this limit.
          # Also note that this client sends a fetch to each broker concurrently, meaning the client will
          # buffer up to <brokers * max bytes> in memory. This corresponds to the Java fetch.max.bytes setting.
          #
          # Optional, default: 50000
          max_fetch_message_size: 50000

          # min_fetch_message_size sets the minimum number of bytes a broker will try to send during a fetch,
          # overriding the default 1 byte. With the default of 1, data is sent as soon as it is available.
          # This corresponds to the Java fetch.min.bytes setting.
          #
          # Optional, default: 1.
          min_fetch_message_size: 1

          # pipelining_strategy sets how many records of one partition the driver keeps in the jobs pipeline at a time.
          # FanOut inserts every fetched record at once. Serial keeps one record per partition in the pipeline at a time.
          # See "Partition Ordering" below for the release condition and worker-failure behavior.
          #
          # Optional, default: FanOut. Possible values: FanOut, Serial
          pipelining_strategy: FanOut

          # consumer_offset sets the offset to start consuming from, or, if OffsetOutOfRange is seen while fetching,
          # to restart consuming from.
          #
          # Optional, default: AtStart
          consumer_offset:

            # Partition offset.
            #
            # Optional, default: AtStart. Possible values: AtEnd, At, AfterMilli, AtStart, Relative, WithEpoch
            type: AtStart

            # Value for the At, AfterMilli, Relative, and WithEpoch offsets.
            #
            # Optional, default: 0.
            value: 1

          # max_poll_interval bounds poll calls and enables optional consumer poll health checks on /health and /ready.
          # Zero disables poll timeout monitoring. Negative values fail validation.
          #
          # Optional, default: 0s.
          max_poll_interval: 0s

        # group_options sets the consumer group for the client to join and consume within.
        # This option is required if using any other group options.
        #
        # Default: empty.
        group_options:

          # group_id sets the group to consume in.
          #
          # Required if using group consumer.
          group_id: foo

          # block_rebalance_on_poll switches the client to block rebalances whenever you poll.
          #
          # Optional, default: false.
          block_rebalance_on_poll: true

          # instance_id sets an instance ID to use for the consumer group.
          # This is used for static group membership (KIP-345).
          #
          # Optional, default: empty.
          instance_id: ""

          # session_timeout sets how long the coordinator waits without heartbeats before removing a consumer.
          # Values below 100ms fail validation.
          #
          # Optional, default: 45s.
          session_timeout: 45s

          # rebalance_timeout sets the maximum time allowed for a consumer group rebalance to complete.
          # Values below 100ms fail validation.
          #
          # Optional, default: 60s.
          rebalance_timeout: 60s

          # heartbeat_interval sets how often the consumer sends heartbeats to the coordinator.
          # Must not exceed session_timeout.
          #
          # Optional, default: 3s.
          heartbeat_interval: 3s

          # balancers lists partition assignment strategies in preference order.
          # Allowed values: range, roundrobin, sticky, cooperative_sticky. Empty list [] fails validation.
          #
          # Optional, default: ["cooperative_sticky"].
          balancers: [ "cooperative_sticky" ]
```

{% endcode %}

## Acknowledgments

Pipelines with `group_options.group_id` set mark acknowledged records for automatic offset commits and also flush marked offsets when partitions are revoked. A commit advances the consumer group's position for a partition. RR does not wait for all earlier records in that partition to complete.

{% hint style="warning" %}
Workers can complete jobs out of order. If offset `101` is acknowledged while offset `100` is unfinished in the same partition, a commit can advance the group to `102`. After a crash, the group then skips offset `100`, although that job was not acknowledged. Do not assume that every unacknowledged job will be delivered again. Set `consumer_options.pipelining_strategy: Serial` to keep one record per partition in the jobs pipeline and avoid out-of-order commits.
{% endhint %}

Direct partition consumption without `group_options` does not use these consumer-group commits.

## Partition Ordering

Kafka keeps the order of records inside a partition. The default `FanOut` pipelining inserts every fetched record into the jobs priority queue at once, and the workers process them in parallel. Records of one partition can then complete out of order.

Set `consumer_options.pipelining_strategy: Serial` for topics that need the partition order, for example change data capture or command streams. The driver then keeps one record per partition in the jobs pipeline. The driver still consumes partitions in parallel, and other pipelines keep their behavior.

The next record of a partition enters the pipeline after the previous record settles. A record settles when PHP acknowledges it, rejects it without requeue, or when Jobs calls `Nack()` after a worker failure. A requeue keeps the partition blocked until a retry settles, so the retry is always the next record of its partition. A requeue with a delay blocks the partition for that delay. A record that the worker always requeues blocks its partition, and after the current batch it blocks the other partitions of the pipeline. Nack the record without requeue to skip it.

`Serial` preserves partition order, but it does not guarantee redelivery after a worker failure. By default, if a PHP worker exits while processing offset `100`, Jobs calls `Nack()` without a PHP reply, which admits offset `101`. If PHP acknowledges `101` and the consumer group commits offset `102`, the group does not replay offset `100` on restart. Configure [`consumer_options.retry_on_fail`](#retry-on-failure) to retry protocol-level `Nack()` failures in memory before dropping the record.

The driver polls the next batch after the workers reply to every record of the current batch. The slowest partition limits the throughput of a `Serial` pipeline. Use one pipeline for the ordered topics and another pipeline with the default `FanOut` strategy for the topics that do not need the order.

With a consumer group, set `group_options.block_rebalance_on_poll: true` for a `Serial` pipeline. This setting stops a rebalance from moving a partition while one of its records is in the pipeline.

With `block_rebalance_on_poll: true`, the driver blocks a group rebalance until workers finish the current batch, including any requeue delay. The `group_options.rebalance_timeout` timer (`60s` by default) starts only when a rebalance begins, not per job or per batch in a stable group. The group coordinator does not remove a healthy consumer in a stable group when a batch or delayed retry takes longer than `rebalance_timeout`. During a rebalance, the group coordinator removes the member if the current batch does not finish within `rebalance_timeout`. Keep batch processing time and requeue delays below `group_options.rebalance_timeout`.

Use this `jobs` section with `version: "3"`, a PHP worker command in `server.command`, and [Kafka broker addresses](#configuration) in `kafka.brokers`.

{% code title=".rr.yaml fragment" %}

```yaml
jobs:
  pool:
    num_workers: 10

  pipelines:
    facts:
      driver: kafka
      config:
        group_options:
          group_id: my-service
          block_rebalance_on_poll: true
        consumer_options:
          consume_regexp: true
          topics: [ "^my-org\\.fct\\..*" ]

    commands:
      driver: kafka
      config:
        group_options:
          group_id: my-service
          block_rebalance_on_poll: true
        consumer_options:
          consume_regexp: true
          topics: [ "^my-org\\.cdc\\..*", "^my-org\\.cmd\\..*" ]
          pipelining_strategy: Serial

  consume: [ "facts", "commands" ]
```

{% endcode %}

## Retry on Failure

By default, a protocol-level `Nack()` call (for example, when a PHP worker crashes or exits without a reply) skips the Kafka record. Set `consumer_options.retry_on_fail` to retry those records in memory before dropping them.

{% code title=".rr.yaml fragment" %}

```yaml
jobs:
  pipelines:
    events:
      driver: kafka
      config:
        group_options:
          group_id: my-service
          block_rebalance_on_poll: true
        consumer_options:
          topics: [ "events" ]
          pipelining_strategy: Serial
          retry_on_fail:
            max_retries: 3
            delay: 5s
```

{% endcode %}

Options under `consumer_options.retry_on_fail`:

- `max_retries` (`int`, required): Maximum number of retries after the initial failure. Must be `1` or greater.
- `delay` (`duration`, optional, default `5s`): Delay before each retry. Negative values fail startup, and positive values below `100ms` fail startup.

Behavior and safeguards:

- Only protocol-level `Nack()` calls use `retry_on_fail`. Explicit PHP `NackWithOptions(false, ...)` calls still drop the record immediately without retrying.
- Retries stay in memory and stop after `max_retries` attempts. When retries are exhausted, the driver drops the record and increments `rr_kafka_consumer_nack_dropped_total`.
- When partitions are revoked (`OnPartitionsRevoked`, `OnPartitionsLost`) or the driver stops, partition leases cancel pending retry timers and reject late `Ack()`, `Requeue()`, `Nack()`, and `NackWithOptions()` calls so offsets are not committed for revoked partitions.
- RoadRunner logs startup warnings when `retry_on_fail` is used with `FanOut` pipelining (it does not prevent offset skips on restart or rebalance), when the total retry budget exceeds `consumer_options.max_poll_interval` in `Serial` mode, or when the total retry budget exceeds `group_options.rebalance_timeout` with `block_rebalance_on_poll: true` in `Serial` mode.

## Direct Partitions

Use `consumer_options.consume_partitions` to select topic partitions and starting offsets without a consumer group.

A nonempty `consumer_options.topics` list takes precedence: RR ignores `consume_partitions` in that case. For direct partition consumption, omit `topics` and `group_options`. Leave `consume_regexp` unset or `false`.

This example consumes partition `0` of the existing `orders` topic, starting at offset `100`:

{% code title=".rr.yaml" %}

```yaml
version: "3"

server:
  command: php consumer.php
  relay: pipes

kafka:
  brokers: ["127.0.0.1:9092"]

jobs:
  pool:
    num_workers: 2
  consume: ["orders"]
  pipelines:
    orders:
      driver: kafka
      config:
        consumer_options:
          consume_partitions:
            orders:
              0:
                type: At
                value: 100
```

{% endcode %}

Each topic maps partition numbers to offsets. The offset `type` is required: `At`, `AfterMilli`, `AtEnd`, `AtStart`, `Relative` or `WithEpoch`. The `value` defaults to `0` and is used by `At`, `AfterMilli`, `Relative` and `WithEpoch`.

## Consumer Recovery

When a Kafka client closes unexpectedly or reports a non-retriable broker error, the driver asks the Jobs plugin to recreate the pipeline. The driver releases blocked group rebalances when its listener exits. Check the logs if pipeline recreation fails. A broker error that remains, such as denied topic access, still requires operator action.

## Health Check

Set `consumer_options.max_poll_interval` to a positive duration to enable consumer poll health monitoring for `/health`, `/ready`, and `/jobs` pipeline state (`ready: false` when unhealthy). If the consumer has no running listener or has not completed a poll within `max_poll_interval` while active, `/health` and `/ready` return HTTP `503`. Stopped, paused, and unstarted pipelines return healthy, and consumer-group pipelines with zero assigned partitions are treated as healthy while waiting for partition assignment.

## Metrics

When the [Metrics plugin](../lab/metrics.md#kafka-metrics) is enabled, Kafka consumer pipelines export these Prometheus metrics under `metrics.address` (producer-only pipelines emit no consumer metrics):

- `rr_kafka_consumer_last_poll_timestamp_seconds` (`pipeline`): Gauge with the Unix timestamp in seconds of the last completed consumer poll.
- `rr_kafka_consumer_polls_total` (`pipeline`): Counter of completed consumer polls.
- `rr_kafka_consumer_assigned_partitions` (`pipeline`): Gauge with the number of partitions currently assigned to the consumer.
- `rr_kafka_consumer_partition_offset` (`pipeline`, `topic`, `partition`): Gauge with the last fetched record offset.
- `rr_kafka_consumer_partition_committed_offset` (`pipeline`, `topic`, `partition`): Gauge with the latest committed offset (emitted only when `group_options` is set).
- `rr_kafka_consumer_partition_high_watermark` (`pipeline`, `topic`, `partition`): Gauge with the latest observed high watermark offset.
- `rr_kafka_consumer_nack_requeues_total` (`pipeline`): Counter with the total number of Kafka records requeued after `Nack`.
- `rr_kafka_consumer_nack_dropped_total` (`pipeline`): Counter with the total number of Kafka records dropped after exhausting `Nack` retries.
