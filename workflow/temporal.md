# About Temporal.IO
Temporal runs durable workflows and activities for long-running business operations.

Read more at [official website](https://docs.temporal.io/).

RoadRunner includes a plugin to execute Temporal workflows and activities. Configure a [Temporal worker](worker.md).

Activate plugin via config:

```yaml
rpc:
  listen: tcp://127.0.0.1:6001

server:
  command: "php worker.php"

temporal:
  address: "127.0.0.1:7233"
  worker_heartbeat_interval: 10s
  activities:
    num_workers: 10

logs:
  level: debug
  channels:
    temporal:
      level: error
```

## Worker Heartbeats

The `temporal.worker_heartbeat_interval` option sets how often SDK workers report their state to the Temporal server. Use a duration from `1s` through `60s`. If the option is omitted or set to `0s`, the SDK uses its default of `60s`.

Positive intervals below `1s` are clamped to `1s`. Intervals above `60s` are clamped to `60s`. The plugin logs a warning when it clamps a value.

The plugin supplies host CPU and memory usage and the PHP SDK identity for these heartbeats. This option does not control activity heartbeats or the activity heartbeat timeout.

## Activity Heartbeats

In RoadRunner v3.2, `temporal.RecordActivityHeartbeat` returns `"reset": true` when the Temporal server resets a running activity. A cancellation sets `canceled`, and a pause sets `paused`.

With [Temporal PHP SDK 2.19](https://github.com/temporalio/sdk-php/releases/tag/v2.19) or later, `Activity::heartbeat($progress)` throws `Temporal\Exception\Client\ActivityResetException` for a reset. A cancellation throws `ActivityCanceledException`, and a pause throws `ActivityPausedException`.

## Custom Payload Converters

The plugin collects Go implementations of Temporal's `converter.PayloadConverter` interface from a [custom RoadRunner build](../customization/build.md). Use `data_converters` to select converters by their `Encoding()` value and set their order:

{% code title=".rr.yaml fragment" %}

```yaml
temporal:
  address: "127.0.0.1:7233"
  data_converters:
    - "json/custom"
```

{% endcode %}

This example requires a registered converter with the encoding `json/custom`. An unknown encoding fails initialization. If the list is empty or omitted, the plugin uses all registered converters. Set the list when converter order matters.

The composite converter tries the standard nil, byte, and Protobuf converters first. It then tries the selected custom converters, followed by the standard JSON converter. See the [payload converter example](https://github.com/roadrunner-server/data-converter-example).

## External Payload Storage

The `temporal.external_storage` section moves large payloads from Temporal workflow history to external object storage. The worker resolves payload references before payloads reach PHP. Workflow replay RPC methods (`ReplayWorkflow`, `ReplayFromJSON`, and `ReplayWorkflowHistory`) use the same storage configuration. See [external payload storage PR #874](https://github.com/temporalio/roadrunner-temporal/pull/874).

{% code title=".rr.yaml fragment" %}

```yaml
temporal:
  address: "127.0.0.1:7233"
  external_storage:
    driver: "s3"
    payload_size_threshold: 262144
    s3:
      driver_name: "aws.s3driver"
      bucket: "temporal-payloads"
      region: "us-east-1"
      endpoint: "http://127.0.0.1:9000"
      force_path_style: true
      key: "${AWS_ACCESS_KEY_ID}"
      secret: "${AWS_SECRET_ACCESS_KEY}"
```

{% endcode %}

Common `external_storage` options:

- `driver` (`string`, default `"s3"`): Storage driver name. Use `"s3"` for the built-in S3 driver. For a custom plugin, set the `Name()` value of a plugin that implements `api.StorageDriver`.
- `payload_size_threshold` (`int`, optional): Minimum serialized payload size in bytes to store externally. Set to `0` or omit this option to use the Temporal Go SDK default of `262144` bytes (256 KiB). Negative values fail startup.
- `s3` (`object`): S3 configuration object. Set this section when `driver` is `"s3"`. Do not set `s3` when `driver` uses another driver name.

Built-in S3 driver options under `external_storage.s3`:

- `bucket` (`string`, required): Target S3 bucket name.
- `driver_name` (`string`, default `"aws.s3driver"`): Driver name written into each payload reference. Use the same name across all Temporal clients and workers. Changing this value breaks retrieval of stored payloads.
- `region` (`string`, optional): AWS region. When omitted, the default AWS SDK v2 configuration chain supplies the region (`AWS_REGION`, `AWS_DEFAULT_REGION`, shared config files, or EC2 instance metadata). Startup fails when no region is available.
- `endpoint` (`string`, optional): Custom S3 endpoint URL such as MinIO or LocalStack. Set an absolute `http` or `https` URL. This setting applies only to the S3 client so AWS STS and SSO credential calls continue using default AWS endpoints.
- `force_path_style` (`bool`, default `false`): Enables path-style bucket addressing. Set to `true` for S3-compatible services such as MinIO.
- `key` (`string`, optional) and `secret` (`string`, optional): Static AWS access key ID and secret access key. Set both together, or omit both to use the default AWS credentials chain.

The built-in S3 driver uses the `s3driver` default maximum payload size limit of 50 MiB.

To use a custom storage driver plugin, register an `api.StorageDriver` plugin (`StorageDriver() converter.StorageDriver` and `Name() string`) in a [custom RoadRunner build](../customization/build.md). Set `external_storage.driver` to that plugin name. Omit `external_storage.s3`:

{% code title=".rr.yaml fragment" %}

```yaml
temporal:
  address: "127.0.0.1:7233"
  external_storage:
    driver: "custom-storage"
    payload_size_threshold: 1024
```

{% endcode %}

## AWS Lambda Mode

The Temporal plugin answers the AWS Lambda Runtime API directly when `AWS_LAMBDA_RUNTIME_API` is non-empty. No separate configuration flag enables this mode. See [AWS Lambda Runtime API PR #876](https://github.com/temporalio/roadrunner-temporal/pull/876).

At cold start, RoadRunner starts the PHP workflow and activity pools and creates the Temporal client. It does not start Temporal task-queue polling until an invocation arrives. On each Lambda invocation, the plugin starts Temporal workers and polls task queues until `deadline - shutdown_buffer`. It then stops all Temporal workers concurrently before returning the Runtime API response. The PHP worker pools stay running across invocations.

Invocations run sequentially, require a deadline from the Runtime API, and require at least `1s` of polling time after reserving `shutdown_buffer`. If a workflow worker exits in Lambda mode, the pool replaces that worker. During an active invocation, the plugin purges the sticky workflow cache instead of stopping active Temporal workers.

{% code title=".rr.yaml fragment" %}

```yaml
temporal:
  address: "127.0.0.1:7233"
  lambda:
    graceful_timeout: 5s
    shutdown_buffer: 6s
```

{% endcode %}

Options under `temporal.lambda`:

- `graceful_timeout` (`duration`, default `5s`): Maximum time each Temporal worker waits for in-flight tasks to finish when an invocation ends. Must not be negative. The plugin clamps any larger `WorkerStopTimeout` set by PHP to `graceful_timeout` and logs a warning. An unset `WorkerStopTimeout` defaults to `graceful_timeout`.
- `shutdown_buffer` (`duration`, default `graceful_timeout + 1s`, or `6s` with defaults): Time reserved before the Lambda invocation deadline to stop workers, drain in-flight tasks, and send the Runtime API response. Must not be negative and must exceed `graceful_timeout`.

## Nexus

RoadRunner Temporal supports calling Nexus operations from workflows and hosting Nexus service handlers on PHP workers. This feature requires matching Nexus support in the Temporal PHP SDK. See [Nexus PR #804](https://github.com/temporalio/roadrunner-temporal/pull/804).

Nexus handlers use the standard `temporal.address` configuration and do not require extra keys in `.rr.yaml`. PHP workers register Nexus service implementations during worker initialization and report their service and operation names to RoadRunner. RoadRunner runs Nexus `Start` and `Cancel` handler tasks on the activity worker pool.

{% hint style="warning" %}
Setting `temporal.disable_activity_workers: true` skips Nexus service registration and logs a warning because Nexus handlers execute on the activity worker pool.
{% endhint %}

Handler workers support synchronous results, asynchronous operation tokens, Nexus links, callback headers, request headers, `OperationError` failures, `Canceled` errors, and `HandlerError` failures. Call `temporal.GetNexusServiceNames` over [RPC](../php/rpc.md) to list the registered Nexus service names.

Workflow callers support `scheduleToCloseTimeout`, `scheduleToStartTimeout`, `startToCloseTimeout`, `cancellationType` (`Abandon` abandons without server-side cancellation; other types request cancellation), `summary`, and `nexusHeaders`. The `scheduleToStartTimeout` and `startToCloseTimeout` options require Temporal Server `1.31.0` or later.

## Workflow Cancellation Reason

RoadRunner forwards workflow cancellation reasons between Temporal Server and PHP workflows. See [cancellation reason PR #881](https://github.com/temporalio/roadrunner-temporal/pull/881).

- When Temporal Server cancels a workflow, RoadRunner sends the `cause` string to the PHP workflow.
- When a PHP workflow cancels an external workflow, RoadRunner passes the `reason` string to Temporal Server.
- Canceling a child workflow does not forward the parent workflow's cancellation reason.

## TLS and Configuration Validation

Configure TLS settings under `temporal.tls`:

- `key` (`string`, optional) and `cert` (`string`, optional): Paths to the client private key and certificate PEM files. Set both together or omit both.
- `root_ca` (`string`, optional): Path to a custom root CA PEM file.
- `server_name` (`string`, optional): Hostname used to verify the server certificate.
- `use_h2c` (`bool`, default `false`): Enables TLS without mTLS client certificates by skipping client certificate loading.

RoadRunner validates Temporal configuration strictly at startup and rejects invalid TLS PEM files, unmatched `tls.key` and `tls.cert` pairs, negative `cache_size`, `metrics.statsd.flush_interval`, or `metrics.statsd.flush_bytes` values, and unsupported `metrics.driver` or `metrics.prometheus.type` values. When `metrics.statsd.flush_interval` is omitted or zero, the StatsD client defaults to `300ms`.

## Example
Integrated workflow server provides the ability to create very complex, long-running activities.

```php
class SubscriptionWorkflow implements SubscriptionWorkflowInterface
{
    private $account;

    public function __construct()
    {
        $this->account = Workflow::newActivityStub(
            AccountActivityInterface::class,
            ActivityOptions::new()
                ->withScheduleToCloseTimeout(DateInterval::createFromDateString('2 seconds'))
        );
    }

    public function subscribe(string $userID)
    {
        yield $this->account->sendWelcomeEmail($userID);

        try {
            $trialPeriod = true;
            while (true) {
                // Lower period duration to observe workflow behavior
                yield Workflow::timer(DateInterval::createFromDateString('30 days'));
                yield $this->account->chargeMonthlyFee($userID);

                if ($trialPeriod) {
                    yield $this->account->sendEndOfTrialEmail($userID);
                    $trialPeriod = false;
                    continue;
                }

                yield $this->account->sendMonthlyChargeEmail($userID);
            }
        } catch (CanceledFailure $e) {
            yield Workflow::asyncDetached(
                function () use ($userID) {
                    yield $this->account->processSubscriptionCancellation($userID);
                    yield $this->account->sendSorryToSeeYouGoEmail($userID);
                }
            );
        }
    }
}
```

> Read more at [official website](https://docs.temporal.io/develop/php/).
