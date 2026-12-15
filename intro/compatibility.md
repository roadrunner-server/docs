# Upgrade and Compatibility

These reference pages describe RoadRunner v3 and its v6 plugins. Use the [2025 to v3 upgrade guide](v3-migration.md) when updating an existing application. See the [v3 release notes](../releases/v3-0-0.md) for the major changes.

## Configuration Version

| RoadRunner release | `.rr.yaml` version | Go plugin modules |
| --- | --- | --- |
| v2025 | `"3"` | `/v5` |
| v3 | `"3"` | `/v6` |

Keep `version: "3"` at the root of `.rr.yaml`. The configuration version is separate from the RoadRunner release and the Go plugin versions.

## HTTP and Jobs upgrade

- Replace `gzip` and `zstd` in `http.middleware` with one `compression` entry. The default build skips the old names. To keep the same encodings, set [`http.compression.encodings`](../http/compression.md#migration-from-gzip-and-zstd).
- Keep `driver: amqp` for AMQP 0.9.1. Use [`driver: amqp1`](../queues/amqp1.md) for AMQP 1.0.
- For a custom build, update the [Velox plugin list](../customization/build.md#compression-and-amqp-plugins).

See the [v3.5.0 release notes](../releases/v3-5-0.md) for details about the upgrade from v3.4 to v3.5.

## PHP Applications

Use compatible RoadRunner PHP packages for each enabled plugin. The [RPC reference](../php/rpc.md) describes codec compatibility. The [plugin API reference](../customization/plugin.md#dto-compatibility) describes changes to generated DTOs.

## Custom Builds

Build custom Go plugins with the v6 interfaces and module paths. See [Writing a Plugin](../customization/plugin.md) and [Building RR with a Custom Plugin](../customization/build.md). Check the [Go version for your source build](install.md#requirements).
