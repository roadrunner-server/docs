# Jobs (Queue) plugin

The Jobs plugin sends tasks to queues and runs them in PHP workers. A producer sends tasks. A consumer receives and processes them.

The RoadRunner PHP library provides APIs for both producers and consumers.

Use [`amqp`](amqp.md) for AMQP 0.9.1 and [`amqp1`](amqp1.md) for AMQP 1.0. In `spiral/roadrunner-jobs` v4.8.0, `getDriver()` returns `Driver::Unknown` for AMQP 1.0 tasks. Use `getPipeline()` to identify the pipeline.

![RR queue](https://github.com/roadrunner-server/roadrunner-docs/assets/773481/31f7aed2-efae-4088-8f46-b67b8c04a3dd)

## Configuration

After installing all the required dependencies, you need to configure this plugin. To enable it add `jobs` section to
your configuration.

**Here is an example of configuration:**

{% code title=".rr.yaml" %}

```yaml .rr.yaml
version: "3"

rpc:
  listen: tcp://127.0.0.1:6001

server:
  command: php consumer.php
  relay: pipes

jobs:
  # List of RoadRunner queues that can be processed by
  # the consumer specified in the "server" section. 
  consume: [ "test" ]
  pipelines:
    test: # RoadRunner queue identifier
      driver: memory    # - Queue driver name
      config:
        priority: 10
        prefetch: 10
```

{% endcode %}

- The `rpc` section is responsible for client settings. It is at this address that we will connect, *dispatching tasks*
  to the queue.

- The `server` section is responsible for configuring the server. Previously, we have already met with its description
  when setting up the [PHP Worker](../php/worker.md).

- And finally, the `jobs` section is responsible for the work of the queues themselves. It contains information on how
  the RoadRunner should work with connections to drivers, what can be handled by the consumer, and other queue-specific
  settings.

### Common Configuration

Let's now focus on the common settings of the queue server. In full, it may look like this:

{% code title=".rr.yaml" %}

```yaml
version: "3"

jobs:
  timeout: 60
  pipeline_size: 100000
  options:
    parallelism: 10

  pool:
    num_workers: 10
    allocate_timeout: 60s
    destroy_timeout: 60s

  consume: [ "queue-name" ]
  pipelines:
    queue-name:
      driver: # "[DRIVER_NAME]"
      config: # NEW in 2.7
      # And driver-specific configuration below...
```

{% endcode %}

Common Jobs settings:

- `num_pollers`: RR derives the number of queue pollers from the worker count and ignores this setting. A single pool uses `num_workers + 2` pollers. If `num_workers` is omitted or zero, RR uses the default worker count of the pool. Named pools use the total worker count plus two.

- `timeout`: The internal Golang context timeouts (in seconds). For
  example, if the connection was disconnected or your push was in the middle of a
  redial state with a timeout of 10 minutes (but our timeout is e.g. 1 minute),
  or the queue is full. If the timeout is exceeded, your call will be rejected with an
  error. Default: 60 (seconds).

- `options.parallelism`: Limits concurrent pipeline initialization and destruction. Default: `10` when `options` is omitted; `5` when `options.parallelism` is zero.

- `pipeline_size`: The size of the priority queue (PQ). All pipelines share one PQ. The PQ stores jobs in order of priority, and jobs with the same priority leave the PQ in the order they arrived. The priority can be set for the job or inherited by the pipeline. When the workers are slower than the drivers, the PQ fills up to `pipeline_size`. After that, each driver waits for a free slot before it adds the next job. Default: `100000`. **Lower number means higher priority.**

{% hint style="info" %}
A full PQ blocks further inserts. Publishing can continue if the driver has capacity.

A job can wait in the PQ for about `pipeline_size` multiplied by the average job time, divided by the number of workers. Keep this time shorter than the acknowledgment deadline of the broker, for example the beanstalk TTR, the SQS visibility timeout or the NATS `ack_wait`. If the wait is longer, the broker can deliver the job again while it is in the PQ.

The PQ does not guarantee recovery after a crash. Recovery depends on the driver's persistence, broker retention, and acknowledgment settings. The memory driver loses jobs when RoadRunner stops. Auto-ack can acknowledge a job before PHP processes it.

Kafka pipelines with a configured consumer group use partition offset commits. A later acknowledgment can cause unfinished earlier records in the same partition to be skipped after a crash. See [Kafka acknowledgments](./kafka.md#acknowledgments).
{% endhint %}

- `pool`: A single [worker pool](../php/pool.md) for all consumed pipelines.

- `pools`: Named worker pools. Configure either `pool` or `pools`. See [Named Worker Pools](#named-worker-pools).

- `consume`: Pipeline names to start consuming when RoadRunner starts. Pipelines outside this list are available for publishing. Use `jobs.Resume` to start consumption later.

- `pipelines`: This section contains a list of all queues created in the
  RoadRunner. The key is a unique *queue identifier*, and the value is an object of the
  driver-specific configuration (we will talk about this later).

### Named Worker Pools

Named pools let you assign worker capacity and worker settings to different pipelines. Configure them under `jobs.pools`. Setting both `jobs.pool` and a nonempty `jobs.pools` is an error.

Set each pipeline's `pool` to a configured pool name:

{% code title=".rr.yaml" %}

```yaml
version: "3"

rpc:
  listen: tcp://127.0.0.1:6001

server:
  command: php consumer.php
  relay: pipes

jobs:
  pools:
    default:
      num_workers: 4
    reports:
      num_workers: 1
  consume: ["emails", "reports"]
  pipelines:
    emails:
      driver: memory
      pool: default
      config:
        prefetch: 10
    reports:
      driver: memory
      pool: reports
      config:
        prefetch: 10
```

{% endcode %}

Each pool accepts the [worker pool settings](../php/pool.md), including `command` to select a different PHP worker command. Jobs worker metrics include workers from all pools. A jobs reset resets all pools. Worker add and remove operations apply to each pool.

On `jobs.Push` and `jobs.PushBatch`, RR copies a nonempty pipeline `pool` setting into the lowercase `pool` job header. This replaces any existing value. The consumer selects the named pool from the first header value.

Treat `pool` as a reserved header. An unknown pool name causes a negative acknowledgment, even in single-pool mode. In multi-pool mode, a missing or empty `pool` header also causes a negative acknowledgment. A pool named `default` is not an automatic fallback.

Producers that publish directly to a broker must supply the `pool` header in the driver's job format. The pipeline setting alone does not route incoming jobs. Process existing jobs without this header before switching to named pools. Producer and consumer instances must agree on pool names.

{% hint style="warning" %}
BoltDB does not preserve the `pool` header in stored jobs. Use a single `jobs.pool` when consuming BoltDB pipelines. This also affects newly published jobs.
{% endhint %}

### Producer-only Pipelines

Omit a pipeline from `jobs.consume` to use it only for publishing on that RoadRunner instance. Set `consume: []` to start no consumers. Driver connections and pipeline setup still run at startup.

The Jobs plugin still creates PHP worker pools with this configuration. A `num_workers` value of `0` selects the default worker count. See the [AMQP example](amqp.md#pipeline-configuration) for a pipeline that publishes without a queue name.

## PHP Client (Producer)

### Installation

To get access from the PHP code, you should put the corresponding dependency
using [the Composer](https://getcomposer.org/).

{% code %}

```bash
composer require spiral/roadrunner-jobs
```

{% endcode %}

Now that we have the server configured, we can start writing our first code to send the task to the queue. But before we
do that, we need to connect to our server. And to do that, it is enough to create a `Jobs` instance.

{% code title="connect.php" %}

```php
use Spiral\RoadRunner\Jobs\Jobs;

// Server Connection
$jobs = new Spiral\RoadRunner\Jobs\Jobs();
```

{% endcode %}

{% hint style="info" %}
In this case we did not specify any connection settings. And this is really not necessary if this code is
executed in a RoadRunner environment. However, in case you need to connect from a third-party application (e.g. a CLI
command), you need to specify the settings explicitly.
{% endhint %}

{% code title="connect.php" %}

```php
use Spiral\RoadRunner\Jobs\Jobs;
use Spiral\Goridge\RPC\RPC;

$jobs = new Jobs(
    // Expects RPC connection
    RPC::create('tcp://127.0.0.1:6001')
);
```

{% endcode %}

{% hint style="warning" %}
To interact with the RoadRunner jobs plugin, you will need to have the RPC defined in the rpc configuration
section. You can refer to the documentation page [here](../php/rpc.md) to learn more about the configuration and
installation.
{% endhint %}

When the connection is created, and the availability of the functionality is checked, we can connect to the queue we
need using `connect()` method.

{% code title="connect.php" %}

```php
$queue = $jobs->connect('queue-name');
```

{% endcode %}

### Task Creation

Before submitting a task to the queue, you should create this task. To create a task, it is enough to call the
corresponding `create()` method.

{% code title="create.php" %}

```php
$task = $queue->create(SendEmailTask::class);
// Expected:
// object(Spiral\RoadRunner\Jobs\Task\PreparedTaskInterface)
```

{% endcode %}

{% hint style="info" %}
The name of the task does not have to be a class. Here we are using `SendEmailTask` just for convenience.
{% endhint %}

Also, this method takes an additional second argument with additional data to complete this task.

{% code title="create.php" %}

```php
$task = $queue->create(
  SendEmailTask::class, 
  payload: \json_encode(['email' => 'dev@null.pipe'])
);
```

{% endcode %}

{% hint style="warning" %}
The payload must be any string. You need to serialize the data yourself. The RoadRunner does not provide any
serialization tools.
{% endhint %}

In addition, the method takes an additional third argument with `Spiral\RoadRunner\Jobs\OptionsInterface` where you can
pass object with predefined options.

{% code title="create.php" %}

```php
$options = new \Spiral\RoadRunner\Jobs\Options(autoAck: true);

$task = $queue->create(
  SendEmailTask::class, 
  options: $options->withDelay(10)
);
```

{% endcode %}

You can also redefine options for created task.

{% code title="create.php" %}

```php
$options = new \Spiral\RoadRunner\Jobs\Options(autoAck: true);

$task = $queue->create(SendEmailTask::class);

$task = $task->withOptions($options);
```

{% endcode %}

### Task creation for Kafka driver

Please note, a queue with Kafka driver requires a task with specified `topic`. In this case you have to use
`Spiral\RoadRunner\Jobs\KafkaOptionsInterface`, because it has all required methods for working with Kafka driver.
Connect to queue using `Spiral\RoadRunner\Jobs\KafkaOptionsInterface`. To redefine this options for a particular
message, simply pass another `Spiral\RoadRunner\Jobs\KafkaOptionsInterface` implementation as a third parameter of
the `create` method.

{% code title="kafka.php" %}

```php
$options = new \Spiral\RoadRunner\Jobs\KafkaOptions(topic: 'topic_name');

$queue = $jobs->connect('queue_name', $options);

$task = $queue->create(
  SendEmailTask::class,
  options: $options->withPartition(10)->withOffset(1)->withMetadata('foo=bar')
);
```

{% endcode %}

As noted above, we use interfaces everywhere to configure task options, and developers can create their own
implementations of those interfaces.

### Task Dispatching

And to send tasks to the queue, we can use different methods: `dispatch()` and `dispatchMany()`. The difference between
these two implementations is that the first one sends a task to the queue, returning a dispatched task object, while the
second one dispatches multiple tasks, returning an array. Moreover, the second method provides one-time delivery of all
tasks in the array, as opposed to sending each task separately.

{% code title="dispatch.php" %}

```php
$a = $queue->create(SendEmailTask::class, \json_encode(['email' => 'john.doe@example.com']));
$b = $queue->create(SendEmailTask::class, \json_encode(['email' => 'john.snow@the-wall.north']));

foreach ([$a, $b] as $task) {
    $result = $queue->dispatch($task);
    // Expected:
    // object(Spiral\RoadRunner\Jobs\Task\QueuedTaskInterface)
}

// Using a batching send
$result = $queue->dispatchMany($a, $b);
// Expected:
// array(2) {
//    object(Spiral\RoadRunner\Jobs\Task\QueuedTaskInterface),
//    object(Spiral\RoadRunner\Jobs\Task\QueuedTaskInterface)
// }
```

{% endcode %}

### Task Immediately Dispatching

In the case that you do not want to create a new task and then immediately dispatch it, you can simplify the work by
using the `push` method. However, this functionality has a number of limitations. In case of creating a new task:

- You can flexibly configure additional task capabilities using a convenient
  fluent interface.
- You can prepare a common task for several others and use it as a basis to
  create several alternative tasks.
- You can create several different tasks and collect them into one collection
  and send them to the queue at once (using the so-called batching).

In the case of immediate dispatch, you will have access to only the basic features: The `push()` method accepts
two required arguments. The first argument is the name of the task to be executed. The second argument is the payload data
for the task. In addition, the method takes an additional third argument with `Spiral\RoadRunner\Jobs\OptionsInterface` where you can
pass object with predefined options. Moreover, this method is designed to send only one
task.

{% code title="dispatch.php" %}

```php
use Spiral\RoadRunner\Jobs\Options;

$payload = \json_encode(['email' => $email, 'message' => $message]);

$task = $queue->push(SendEmailTask::class, $payload, new Options(
    delay: 60 // in seconds
));
```

{% endcode %}

### Task Headers

In addition to the data itself, we can send additional metadata that is not related to the payload of the task, that is,
headers. In them, we can pass any additional information, for example: Encoding of messages, their format, the server's
IP address, the user's token or session id, etc.

Headers can only contain string values and are not serialized in any way during transmission, so be careful when
specifying them.

The lowercase `pool` header is [reserved for worker-pool routing](#named-worker-pools).

In the case to add a new header to the task, you can use methods [similar to PSR-7](https://www.php-fig.org/psr/psr-7/).

**That is:**

- `withHeader(string, iterable<string>|string): self` - Return an instance with the provided value replacing the
  specified header.
- `withAddedHeader(string, iterable<string>|string): self` - Return an instance with the specified header appended with
  the given value.
- `withoutHeader(string): self` - Return an instance without the specified header.

{% code title="headers.php" %}

```php
$task = $queue->create(RestartServer::class, payload: \json_encode(['server' => 'web-1']))
    ->withAddedHeader('access-token', 'IDDQD');

$queue->dispatch($task);
```

{% endcode %}

### Trace Context

Enable the [OpenTelemetry plugin](../lab/otel.md) to export job traces. Put the producer's `traceparent` and optional `tracestate` values in the task headers to continue its trace. The `jobs.Push` RPC handler extracts this context before it starts the push span. Without valid trace context, RR starts a new trace.

`jobs.PushBatch` uses the first valid trace context in the batch as the parent of its push span. Submit jobs from separate traces in separate calls when their trace boundaries must remain separate.

Trace propagation through storage depends on the driver. BoltDB does not store job headers. Beanstalk jobs written by v5 also lack stored headers.

### Task Delayed Dispatching

If you want to specify that a job should not be immediately available for processing by a jobs worker, you can use the
delayed job option. For example, let's specify that a job shouldn't be available for processing until 42 minutes after
it has been dispatched:

{% code title="delay.php" %}

```php
$task = $queue->create(SendEmailTask::class)
    ->withDelay(42 * 60); // 42 min * 60 sec
```

{% endcode %}

## Consumer Usage

You probably already noticed that when setting up a jobs consumer, the `"server"` configuration section is used in which
a PHP file-handler is defined. Exactly the same one we used earlier to write a [HTTP Worker](../php/worker.md).

Does this mean that if we want to use the Jobs Worker, then we can no longer use the HTTP Worker?
No it does not!

During the launch of the RoadRunner, it spawns several workers defined in the `"server"` config section (by default,
the number of workers is equal to the number of CPU cores). At the same time, during the spawn of the workers, it
transmits in advance to each of them information about the *mode* in which this worker will be used. The information
about the *mode* itself is contained in the environment variable `RR_ENV` and for the HTTP worker the value will
correspond to the `"http"`, and for the Jobs worker the value of `"jobs"` will be stored there.

![queue-mode](https://user-images.githubusercontent.com/2461257/128106755-cb0d3cb7-3f98-433e-a1c7-1ed92839376a.png)

There are several ways to check the operating mode from the code:

- By getting the value of the env variable.
- Or using the appropriate API method (from the `spiral/roadrunner-worker` package).

The second choice may be more preferable in cases where you need to change the RoadRunner's mode, for example, in tests.

{% code title="consumer.php" %}

```php
use Spiral\RoadRunner\Environment;
use Spiral\RoadRunner\Environment\Mode;

// 1. Using global env variable
$isJobsMode = $_SERVER['RR_MODE'] === 'jobs';

// 2. Using RoadRunner's API
$env = Environment::fromGlobals();

$isJobsMode = $env->getMode() === Mode::MODE_JOBS;
```

{% endcode %}

After we are convinced of the specialization of the worker, we can write the corresponding code for processing tasks.
To get information about the available task in the worker, use the `$consumer->waitTask(): ReceivedTaskInterface`
method.

{% code title="consumer.php" %}

```php
use Spiral\RoadRunner\Jobs\Consumer;
use Spiral\RoadRunner\Jobs\Task\ReceivedTaskInterface;

$consumer = new Consumer();

/** @var Spiral\RoadRunner\Jobs\Task\ReceivedTaskInterface $task */
while ($task = $consumer->waitTask()) {
    var_dump($task);
}
```

{% endcode %}

After you receive the task from the queue, you can start processing it in accordance with the requirements. Don't worry
about how much memory or time this execution takes - the RoadRunner takes over the tasks of managing and distributing
tasks among the workers.

After you have processed the incoming task, you can execute the `complete(): void` method. After that, you tell the
RoadRunner that you are ready to handle the next task.

{% code title="consumer.php" %}

```php
$consumer = new Spiral\RoadRunner\Jobs\Consumer();

while ($task = $consumer->waitTask()) {
    //
    // Task handler code
    //
   
    $task->complete();
}
```

{% endcode %}

We got acquainted with the possibilities of receiving and processing tasks, but we do not yet know what the received
task is. Let's see what data it contains.

### Task Failing

In some cases, an error may occur during task processing. In this case, you should use the `fail()` method, informing
the RoadRunner about it. The method takes two arguments. The first argument is required and expects any string or
string-like (instance of `Stringable`, for example any exception) value with an error message. The second is optional
and tells the server to restart this task.

{% code title="consumer.php" %}

```php
$consumer = new Spiral\RoadRunner\Jobs\Consumer();
$shouldBeRestarted = false;

while ($task = $consumer->waitTask()) {
    try {
        //
        // Do something...
        //
        $task->complete();
    } catch (\Throwable $e) {
        $task->fail($e, $shouldBeRestarted);
    }
}
```

{% endcode %}

In the case that the next time you restart the task, you should update the headers, you can use the appropriate method
by adding or changing the headers of the received task.

{% code title="consumer.php" %}

```php
$task
    ->withHeader('attempts', (int)$task->getHeaderLine('attempts') - 1)
    ->withHeader('retry-delay', (int)$task->getHeaderLine('retry-delay') * 2)
    ->fail('Something went wrong', requeue: true)
;
```

{% endcode %}

In addition, you can re-specify the task execution delay. For example, in the code above, you may have noticed the use
of a custom header `"retry-delay"`, the value of which doubled after each restart, so this value can be used to specify
the delay in the next task execution.

{% code title="consumer.php" %}

```php
$task
    ->withDelay((int)$task->getHeaderLine('retry-delay'))
    ->fail('Something went wrong', true)
;
```

{% endcode %}

### Received Task ID

Each task in the queue has a **unique** identifier. This allows you to unambiguously identify the task among all
existing tasks in all queues, no matter what name it was received from.

In addition, it is worth paying attention to the fact that the identifier is not a sequential number that increases
indefinitely. It means that there is still a chance of an identifier collision, but it is about 1/2.71 quintillion.
Even if you send 1 billion tasks per second, it will take you about 85 years for an ID collision to occur.

{% code title="script.php" %}

```php
echo $task->getId(); 
// Expected Result
// string(36) "88ca6810-eab9-473d-a8fd-4b4ae457b7dc"
```

{% endcode %}

In the case that you want to store this identifier in the database, it is recommended to use a binary representation
(16 bytes long if your DB requires blob sizes).

{% code title="script.php" %}

```php
$binary = hex2bin(str_replace('-', '', $task->getId()));
// Expected Result
// string(16) b"ˆÊh\x10ê¹G=¨ýKJäW·Ü"
```

{% endcode %}

### Received Task Queue

Since a worker can process several different queues at once, you may need to somehow determine from which queue the
task came. To get the name of the queue, use the `getQueue(): string` method.

{% code title="script.php" %}

```php
echo $task->getQueue();
// Expected
// string(13) "example-queue"
```

{% endcode %}

For example, you can select different task handlers based on different types of queues.

{% code title="script.php" %}

```php
// This is just an example of a handler
$handler = $container->get(match($task->getQueue()) {
    'emails'  => 'email-handler',
    'billing' => 'billing-handler',
    default   => throw new InvalidArgumentException('Unprocessable queue [' . $task->getQueue() . ']')
});

$handler->process($task);
```

{% endcode %}

### Task auto acknowledge

Automatic task acknowledgment has been supported since RoadRunner `v2.10.0`. This option acknowledges a task as soon as RR receives it from the queue. Use it for tasks that can be lost if processing fails.

To use this option you may update the Options:

{% code title="options.php" %}

```php
// Create with default values
$options = new Options(
     Options::DEFAULT_DELAY,
     Options::DEFAULT_PRIORITY,
     Options::DEFAULT_AUTO_ACK, // false by default
);
```

{% endcode %}

Or manage that manually per every `Task`:

{% code title="task.php" %}

```php
use Spiral\RoadRunner\Jobs\Queue\MemoryCreateInfo;
use Spiral\RoadRunner\Jobs\Options;
use Spiral\RoadRunner\Jobs\Jobs;

$options = new Options();

// Jobs service
$jobs = new Jobs(RPC::create('tcp://127.0.0.1:6001'));

// Select "test" queue from jobs
$queue = $jobs->connect('test');

// or create a new queue
$queue = $jobs->create(new MemoryCreateInfo('local'));

// Set default auto ack for all tasks
$queue = $queue->withDefaultOptions(
     $options->withAutoAck(true)
);

// Create a new task with custom auto ack
$task = $queue->push('task_name', \json_encode(['foo' => 'bar']), (new Options())->withAutoAck(false));

// or change auto ack for created task
$task = $queue->create('task_name', \json_encode(['foo' => 'bar']))->withAutoAck(false);
$queue->dispatch($task);
```

{% endcode %}

### Received Task Name

The task name is some identifier associated with a specific type of task. For example, it may contain the name of the
task class so that in the future we can create an object of this task by passing the required data there. To get the
name of the task, use the `getName(): string` method.

{% code title="script.php" %}

```php
echo $task->getName();
// Expected
// string(21) "App\\Queue\\Task\\EmailTask"
```

{% endcode %}

Thus, we can implement the creation of a specific task with certain data for this task.

{% code title="script.php" %}

```php
$class = $task->getName();

if (!class_exists($class)) {
    throw new InvalidArgumentException("Unprocessable task [$class]");
}

$handler->process($class::fromTask($task));
```

{% endcode %}

### Received Task Payload

Each task contains a set of arbitrary user data to be processed within the task. To obtain this data, you can use one
of the available methods:

#### getPayload

Also, you can get payload data in `string` format using the `getPayload` method. This method may be useful to you in
cases of transferring all data to the DTO.

{% code title="script.php" %}

```php
$class = $task->getName();
$payload = $task->getPayload();

$dto = new $class($payload);
```

{% endcode %}

### Received Task Headers

In the case that you need to get any additional information that is not related to the task, then for this you should
use the functionality of headers.

For example, headers can convey information about the serializer, encoding, or other metadata.

{% code title="script.php" %}

```php
$message = $task->getPayload();
$encoding = $task->getHeaderLine('encoding');

if (strtolower($encoding) !== 'utf-8') {
    $message = iconv($encoding, 'utf-8', $message);
}
```

{% endcode %}

The interface for receiving headers is completely similar to [PSR-7](https://www.php-fig.org/psr/psr-7/), so methods
are available to you:

- `getHeaders(): array<string, array<string, string>>` - Retrieves all task header values.
- `hasHeader(string): bool` - Checks if a header exists by the given name.
- `getHeader(string): array<string, string>` - Retrieves a message header value by the given name.
- `getHeaderLine(string): string` - Retrieves a comma-separated string of the values for a single header by the given
  name.

We got acquainted with the data and capabilities that we have in the consumer. Let's now get down to the basics -
sending these messages.

## Advanced Functionality

In addition to the main functionality of queues for sending and processing in API has additional functionality that is
not directly related to these tasks. After we have examined the main functionality, it's time to disassemble the
advanced features.

### Creating A New Queue

In the very [first chapter](./overview-queues.md), we got acquainted with the queue settings and drivers for them. In
approximately the same way, we can do almost the same thing with the help of the PHP code using `create()` method
through `Jobs` instance.

To create a new queue, the following types of DTO are available to you:

- `Spiral\RoadRunner\Jobs\Queue\AMQPCreateInfo` for AMQP 0.9.1 queues. For AMQP 1.0, use [`jobs.Declare`](amqp1.md#runtime-declaration).
- `Spiral\RoadRunner\Jobs\Queue\BeanstalkCreateInfo` for Beanstalk queues.
- `Spiral\RoadRunner\Jobs\Queue\MemoryCreateInfo` for in-memory queues.
- `Spiral\RoadRunner\Jobs\Queue\SQSCreateInfo` for SQS queues.
- `Spiral\RoadRunner\Jobs\Queue\KafkaCreateInfo` for Kafka queues.
- `Spiral\RoadRunner\Jobs\Queue\BoltdbCreateInfo` for Boltdb queues.

Such a DTO with the appropriate settings should be passed to the `create()` method to create the corresponding queue:

{% code title="create.php" %}

```php
use Spiral\RoadRunner\Jobs\Jobs;
use Spiral\RoadRunner\Jobs\Queue\MemoryCreateInfo;

$jobs = new Jobs();

//
// Create a new "example" in-memory queue
//
$queue = $jobs->create(new MemoryCreateInfo(
    name: 'example',
    priority: 42,
    prefetch: 10,
));
```

{% endcode %}

### Getting A List Of Queues

In that case, to get a list of all available queues, you just need to use the standard functionality of the `foreach`
operator. Each element of this collection will correspond to a specific queue registered in the RoadRunner. And to
simply get the number of all available queues, you can pass a `Job` object to the `count()` function.

{% code title="list.php" %}

```php
$jobs = new Spiral\RoadRunner\Jobs\Jobs();

foreach ($jobs as $queue) {
    var_dump($queue->getName()); 
    // Expects name of the queue
}

$count = count($jobs);
// Expects the number of a queues
```

{% endcode %}

### Pausing A Queue

In addition to the ability to create new queues, there may be times when a queue needs to be suspended for processing.
Such cases can arise, for example, in the case of deploying a new application, when the processing of tasks should be
suspended during the deployment of new application code.

In this case, the code will be pretty simple. It is enough to call the `pause()` method, passing the names of the queues
there. In order to start the work of queues further (unpause), you need to call a similar `resume()` method.

{% code title="pause.php" %}

```php
$jobs = new Spiral\RoadRunner\Jobs\Jobs();

// Pause "emails", "billing" and "backups" queues.
$jobs->pause('emails', 'billing', 'backups');

// Resuming only "emails" and "billing".
$jobs->resume('emails', 'billing');
```

{% endcode %}

## Metrics

Enable the [Metrics plugin](../lab/metrics.md) to export these Prometheus counters:

| Metric | Meaning |
| --- | --- |
| `rr_jobs_jobs_ok` | Successfully acknowledged processing attempts. |
| `rr_jobs_jobs_err` | Failed processing attempts, including worker, routing, and response errors. |
| `rr_jobs_jobs_requeue` | Attempts that the worker response handler successfully requeues. |
| `rr_jobs_push_ok` | Successful job pushes to drivers. |
| `rr_jobs_push_err` | Failed driver push calls. |

A successful requeue increments `rr_jobs_jobs_requeue` without incrementing `rr_jobs_jobs_ok`. A failed requeue increments `rr_jobs_jobs_err`. A later successful attempt increments `rr_jobs_jobs_ok`. Broker redelivery without a worker requeue response does not increment the requeue counter.

These metrics count attempts across all pipelines and pools. They are counters and reset when RoadRunner restarts. Use Prometheus `rate()` or `increase()` to measure activity over time.

Individual queue drivers can also export driver-specific metrics (see [Kafka metrics](../lab/metrics.md#kafka-metrics)) and report active pipeline health through `/health` and `/ready` (see [HealthChecks](../lab/health.md)).

## RPC Interface

PHP communicates with the Jobs plugin through Goridge RPC with [jobs/v1 Protobuf messages](https://github.com/roadrunner-server/api/blob/master/roadrunner/api/jobs/v1/jobs.proto). The statistics method is `jobs.Stat`.

- `Push(in *jobsv1.PushRequest, out *jobsv1.Empty) error` - The arguments: the first argument is a `PushRequest`, which
  contains one field of the `Job` being sent to the queue; the second argument is `Empty`, which means that the function
  does not return a result (returns nothing). The error returned if the request fails.

- `PushBatch(in *jobsv1.PushBatchRequest, out *jobsv1.Empty) error` - The arguments: the first argument is
  a `PushBatchRequest`, which contains one repeated (list) field of the `Job` being sent to the queue; the second
  argument is `Empty`, which means that the function does not return a result. The error returned if the request fails.

- `Pause(in *jobsv1.Pipelines, out *jobsv1.Empty) error` - The arguments: the first argument is a `Pipelines`, which
  contains one repeated (list) field with the `string` names of the queues to be paused; the second argument is `Empty`,
  which means that the function does not return a result. The error returned if the request fails.

- `Resume(in *jobsv1.Pipelines, out *jobsv1.Empty) error` - The arguments: the first argument is a `Pipelines`, which
  contains one repeated (list) field with the `string` names of the queues to be resumed; the second argument
  is `Empty`, which means that the function does not return a result. The error returned if the request fails.

- `List(in *jobsv1.Empty, out *jobsv1.Pipelines) error` - The arguments: the first argument is an `Empty`, meaning that
  the function does not accept anything (from the point of view of the PHP API, an empty string should be passed); the
  second argument is `Pipelines`, which contains one repeated (list) field with the `string` names of the all available
  queues. The error returned if the request fails.

- `Declare(in *jobsv1.DeclareRequest, out *jobsv1.Empty) error` - The arguments: the first argument is
  an `DeclareRequest`, which contains one `map<string, string>` pipeline field of queue configuration; the second
  argument is `Empty`, which means that the function does not return a result. The error returned if the request fails.

- `Stat(in *jobsv1.Empty, out *jobsv1.Stats) error` - The arguments: the first argument is an `Empty`, meaning
  that the function does not accept anything (from the point of view of the PHP API, an empty string should be passed);
  the second argument is `Stats`, which contains one repeated (list) field named `Stats` of type `Stat`. The error
  returned if the request fails.

From the PHP point of view, such requests (`List` for example) are as follows:

{% code title="rpc.php" %}

```php
use Spiral\Goridge\RPC\RPC;
use Spiral\Goridge\RPC\Codec\ProtobufCodec;
use Spiral\RoadRunner\Jobs\DTO\V1\Maintenance;

$response = RPC::create('tcp://127.0.0.1:6001')
    ->withServicePrefix('jobs')
    ->withCodec(new ProtobufCodec())
    ->call('List', '', Maintenance::class);
```

{% endcode %}
