# Automatic worker scaling

This page describes automatic scaling in RoadRunner v3, using [pool/v2](https://github.com/roadrunner-server/pool).

## Introduction

Automatic scaling has been available since RoadRunner `2024.3`. It adds workers when the pool cannot supply a free worker before the allocation timeout. It removes extra workers when allocation pressure stops.

### Supported plugins

- `http`, `jobs`, `centrifuge`, and `temporal` (activity workers only).

### Limitations

- This feature is unavailable when running RoadRunner in debug mode (`*.pool.debug=true`).
- The `grpc` plugin ignores `pool.dynamic_allocator`.
- This feature scales only Temporal activity workers. It does not scale Temporal workflow workers.
- The initial `num_workers` value cannot exceed 500. The combined base and additional worker count cannot exceed 2048.

### How it works

If no worker becomes free within `pool.allocate_timeout`, RoadRunner attempts to add up to `spawn_rate` workers. It does not exceed `max_workers` additional workers or the combined pool limit.

Only one allocation batch can run at a time. Concurrent triggers do not each start a batch. The next batch can start after a one-second cooldown once the previous batch finishes.

After a batch adds workers, the request retries worker acquisition. A concurrent request that cannot start a batch because of the cooldown also retries. Each retry waits up to `allocate_timeout`, subject to the caller's context deadline. The total wait can include the initial timeout, worker startup, and the retry timeout.

If a batch adds no workers because the pool is at its limit or worker startup fails, the request returns `NoFreeWorkers`. A batch that adds at least one worker still permits the retry, even if a later worker fails to start.

Idle checks start with the first automatic allocation attempt. After an `idle_timeout` interval without allocation triggers, the allocator removes up to `spawn_rate` extra workers per tick. Recent allocation triggers postpone removal, including triggers rejected by the cooldown. This is not a separate idle timer for each worker.

A removal batch is limited to the number of workers that are free at the start of the check. Each removal attempt waits up to 500 ms for a free worker. If none becomes free, the allocator stops that batch. It does not interrupt a busy worker to scale down. Stopping a selected worker can take longer than the 500 ms wait.

The allocator counts all workers above the base `num_workers` value. This includes workers added through [manual scaling](manual-scaling.md). Worker resets preserve the current pool size; extra workers remain subject to idle removal.

### Tuning allocation timeout

`pool.allocate_timeout` controls both worker startup (process creation and initial Goridge handshake) and the wait duration before a saturated pool adds workers. Automatic scaling uses this single timeout and does not have a separate scale-up threshold setting.

Automatic scaling is reactive: RoadRunner adds workers only after a queued request waits for the full `allocate_timeout` duration without getting a free worker. If queued requests finish in less than `allocate_timeout`, the wait timer does not expire and RoadRunner adds no workers. For example, with `num_workers: 1` and `allocate_timeout: 1s`, short concurrent requests queue on the single worker and finish in milliseconds, which lowers throughput compared to a static pool without triggering scale-up. When requests do wait long enough to trigger scale-up, they pay both `allocate_timeout` and the new worker's startup time before execution starts.

Follow these guidelines when configuring `allocate_timeout` with `dynamic_allocator`:

- Measure your worst-case PHP worker startup and handshake time, and set `allocate_timeout` above that value with a safety margin. A smaller value causes initial startup, respawns, and dynamic scale-up batches to fail.
- Lower `allocate_timeout` from the `60s` default to a value close to that safe startup margin (for example, `2s` to `5s` when workers start in under one second) so scale-up triggers sooner under sustained load.
- Set `num_workers` high enough to handle normal concurrent traffic without waiting for `allocate_timeout`. Use `dynamic_allocator` to absorb sustained spikes above that baseline rather than starting from a single worker for latency-sensitive workloads.
- If your PHP worker needs several seconds to initialize and your service requires low latency during sudden bursts, allocate a larger static `num_workers` pool instead of relying on `dynamic_allocator`.

### Usage

Configure the allocator in the plugin's `pool` section:

{% code title=".rr.yaml" %}

```yaml
version: '3'

rpc:
  listen: tcp://127.0.0.1:6002

server:
  command: "php worker.php"

http:
  address: 127.0.0.1:10085
  pool:
    num_workers: 2
    allocate_timeout: 5s
    destroy_timeout: 1s
    dynamic_allocator:
        max_workers: 25
        spawn_rate: 10
        idle_timeout: 10s

logs:
  mode: development
  level: debug
```

{% endcode %}

### Configuration

| Option | Meaning | Default and limit |
| --- | --- | --- |
| `max_workers` | Maximum additional worker count, not the total pool size. | Default: 10. Reduced if necessary so `num_workers + max_workers` does not exceed 2048. |
| `spawn_rate` | Maximum number of workers added per allocation batch or removed per idle tick. | Default: 5. Maximum: 100. |
| `idle_timeout` | Interval for idle checks and minimum time without allocation triggers before removal. | Default: `1m`. Values below `1s` use the default. |

### Observability

No metric reports the dynamic worker count separately. Use these signals from the [metrics plugin](../lab/metrics.md) and server logs:

- `{{plugin}}_total_workers`, for example `rr_http_total_workers`, counts all workers, including dynamically allocated workers. For a single pool, values above `num_workers` (or above the host logical CPU count when `num_workers` is `0`) are the scaled-up workers. When `jobs.pools` defines named pools, `rr_jobs_total_workers` sums all pools without a pool label. For Temporal, `rr_temporal_total_workers` includes both the single workflow worker and the activity worker pool. The [Grafana dashboards](../lab/dashboards/dashboards.md) plot `{{plugin}}_total_workers` over time next to `{{plugin}}_workers_ready` and `{{plugin}}_workers_working`.
- `rr_http_no_free_workers_total` (exported by the `http_metrics` middleware) increments when a scale-up attempt adds no worker, or when the retry after a scale-up also times out. A request that gets a worker after a scale-up does not increment it.
- At log level `debug`, the allocator logs each added and removed worker with the current dynamic worker count. At log level `warn`, it logs when an allocation trigger hits the one-second cooldown or when the pool reaches `max_workers`.
