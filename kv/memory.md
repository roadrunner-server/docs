# Memory Driver

This type of driver is already supported by the RoadRunner and does not require any additional installations.

{% hint style="warning" %}
Restarting RoadRunner removes all data from this storage. For persistent values, see [BoltDB](./boltdb.md#persistence), which does not persist expiration metadata.
{% endhint %}

## Configuration

The complete memory driver configuration:

{% code title=".rr.yaml" %}

```yaml
version: "3"

kv:
  # User defined name of the storage.
  memory:
    # Required section.
    # Should be "memory" for the memory driver.
    driver: memory
    config: {}
```

{% endcode %}

There are no additional configuration options for this driver. The `memory` driver manages item expiration automatically using per-item timers.

## Expiration

Both `kv.Set` and `kv.MExpire` take an absolute RFC 3339 `timeout` timestamp and preserve sub-second remaining duration without truncating to whole seconds.

- `kv.Set`: An empty `timeout` stores a permanent entry and cancels any previous TTL on that key. A `timeout` in the past or at the current time deletes any existing entry and does not store the item.
- `kv.MExpire`: Updates the expiration deadline of an existing live key while preserving its stored value. A `timeout` in the past or at the current time deletes the key immediately. Missing or already-expired keys are ignored.
- Reads (`kv.Has`, `kv.MGet`, `kv.TTL`) treat items at or past their deadline as expired immediately.
