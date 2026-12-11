# Allocate timeout error

An allocate timeout error occurs in two situations: when RoadRunner cannot start a PHP worker process and complete the initial Goridge PID handshake within `pool.allocate_timeout`, or when all workers stay busy and an incoming request waits longer than `pool.allocate_timeout` for a free worker (`NoFreeWorkers`).

## What `pool.allocate_timeout` controls

`pool.allocate_timeout` (default `60s`; `0` also uses `60s`) controls three pool operations:

- **Worker startup and respawn**: RoadRunner starts PHP workers as OS processes (via `fork` and `exec`) and connects them over pipes, TCP, or Unix sockets. Each worker has up to `allocate_timeout` to start and finish the initial Goridge PID handshake. This applies to initial pool startup, `reset`, respawns after a worker exits or hits supervisor limits, per-request workers in `pool.debug` mode, and manual or dynamic scale-up. On respawns and scale-up, RoadRunner retries a failed spawn once per second until `allocate_timeout` elapses.
- **Waiting for a free worker**: When all workers are busy, each incoming request waits concurrently up to `allocate_timeout` for a worker in the `Ready` state. Without `dynamic_allocator`, the pool returns `NoFreeWorkers` when the wait expires.
- **Automatic scale-up trigger**: With `dynamic_allocator`, RoadRunner starts a scale-up batch only after a wait for a free worker reaches `allocate_timeout`. After adding workers, the request waits again for up to `allocate_timeout`.

`allocate_timeout` does not limit PHP request execution time. Use `supervisor.exec_ttl` to limit execution time. See [Worker pool timeouts and admission](../php/pool.md#timeouts-and-admission) and [Tuning allocation timeout](../php/auto-scaling.md#tuning-allocation-timeout).

## How to fix it

1. Check the `pool.allocate_timeout` value and duration unit. Always include a unit such as `5s` or `1m`, and set the value higher than your worst-case PHP worker startup and handshake time.
2. Check whether `xdebug` or another PHP extension blocks worker startup. See [Debugging](../php/debugging.md).
3. Check worker standard output and startup logs. Stray output written to `stdout` before the Goridge handshake, or a fatal PHP error during bootstrap, prevents the handshake from completing before `allocate_timeout`.
4. Verify your `server.relay` configuration (`pipes`, `tcp://`, or `unix://`). When you use `tcp://` or `unix://` relays, the PHP worker must connect to the configured relay address and finish the PID handshake within both `pool.allocate_timeout` and the 60-second socket read deadline.
5. If logs report `no free workers in the pool, wait timeout exceed` under load, increase `pool.num_workers`, optimize slow handlers, or set `supervisor.exec_ttl` to stop stuck PHP requests. If you use `dynamic_allocator`, review [Tuning allocation timeout](../php/auto-scaling.md#tuning-allocation-timeout) so `allocate_timeout` balances worker startup time against scale-up latency.
