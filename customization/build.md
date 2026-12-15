# Building a Server

Velox builds a RoadRunner binary from the plugins listed in `velox.toml`. Use it to select plugins or build with a custom plugin or fork.

{% hint style="info" %}
This guide uses Velox v3 to build RoadRunner v3 with v6 plugins.
{% endhint %}

## Configuration

This TOML configuration selects a minimal HTTP server. Keep all RoadRunner plugins on the `/v6` module line. Use exact plugin tags and an RR commit SHA when you need repeatable builds.

{% code title="velox.toml" %}

```toml
[roadrunner]
ref = "v3.5.0"

[github]
base_url = "https://github.com"

[github.token]
token = "${GITHUB_TOKEN}"

[plugins.logger]
module_name = "github.com/roadrunner-server/logger/v6"
tag = "latest"

[plugins.server]
module_name = "github.com/roadrunner-server/server/v6"
tag = "latest"

[plugins.rpc]
module_name = "github.com/roadrunner-server/rpc/v6"
tag = "latest"

[plugins.http]
module_name = "github.com/roadrunner-server/http/v6"
tag = "latest"

[log]
level = "info"
mode = "production"
```

{% endcode %}

Velox includes `informer` and `resetter` automatically from the downloaded RR `go.mod`. Do not add them to `[plugins]`. Velox warns and ignores those entries.

List each plugin module once. Custom plugins must export a `Plugin` type from the module root.

### Compression and AMQP plugins

The full Velox v3.5.0 sample includes [HTTP compression](../http/compression.md) and [AMQP 1.0](../queues/amqp1.md). To add both to the minimal HTTP build above, append these sections to `velox.toml`.

```toml
[plugins.compression]
module_name = "github.com/roadrunner-server/compression/v6"
tag = "latest"

[plugins.jobs]
module_name = "github.com/roadrunner-server/jobs/v6"
tag = "latest"

[plugins.amqp1]
module_name = "github.com/roadrunner-server/amqp1/v6"
tag = "latest"
```

In an existing build, remove `[plugins.gzip]` and `[plugins.zstd]`. Use `[plugins.compression]` and update [the middleware list](../http/compression.md#migration-from-gzip-and-zstd). Keep `[plugins.amqp]` if you use AMQP 0.9.1.

### Options

| Key | Meaning |
| --- | --- |
| `roadrunner.ref` | RR semver tag, branch, or 40-character hexadecimal commit SHA. Defaults to `master`. |
| `plugins.<name>.module_name` | Full Go module path, including its major-version suffix. |
| `plugins.<name>.tag` | Plugin version or ref. Use an exact semver tag to enable version checks. |
| `target_platform.os` | Target `GOOS`. Defaults to the host OS. |
| `target_platform.arch` | Target `GOARCH`. Defaults to the host architecture. |
| `debug.enabled` | Set to `true` to disable optimization and inlining, retain debug symbols, and enable the `debug` build tag. Defaults to `false`. |
| `debug.race` | Set to `true` to build with `-race` and `CGO_ENABLED=1`. Defaults to `false`. |

Each missing target platform value defaults independently. Race builds need a C compiler and C libraries for the target platform. Without `debug.race`, Velox sets `CGO_ENABLED=0`.

### Module replacements

Append `[[replaces]]` and `[[excludes]]` sections when you need Go module overrides. This example uses a compatible local HTTP fork at `../http` and excludes one dependency version:

{% code title="velox.toml" %}

```toml
[[replaces]]
new = "../http"
old = "github.com/roadrunner-server/http/v6"

[[excludes]]
module = "github.com/redis/go-redis/v9"
version = "v9.15.0"
```

{% endcode %}

Relative replacement paths resolve against the working directory of `vx`, not the configuration file or downloaded RR directory. A container build must mount the local module at a path available inside the container.

For a remote replacement, use `module@version` in `new`. The `old` value can include `@version` to restrict the replacement to that version. A local path must not have a version suffix. Each `old` value must be unique.

An excluded version must be canonical semver and match the module path major. Velox applies these directives before Go resolves dependencies. It retains the downloaded RR `go.mod` as the starting point.

### Older configuration

Velox v3 ignores the old `[github.plugins.*]` and `[gitlab.*]` tables. It does not convert them. Move plugin entries to `[plugins.<name>]` with `module_name` and `tag`.

The old per-plugin `ref`, `owner`, `repository`, `folder`, and inline `replace` fields are also ignored. Use the module path declared in the plugin's `go.mod`, including for plugins in repository subdirectories. Move inline replacements to `[[replaces]]`.

The `build_args` setting is removed. Use `debug.enabled`, `debug.race`, and `target_platform` for build options. Velox sets version metadata from `roadrunner.ref` and the build timestamp.

### Private repositories

Go downloads plugin modules, including modules hosted on GitLab. Configure SSH or HTTPS credentials for Go module downloads. Set `GOPRIVATE` for your private module prefixes. Replace the organization names in this example:

```bash
export GOPRIVATE="github.com/your-org/*,gitlab.com/your-org/*"
```

Velox inherits the Go environment, including `GOPRIVATE`, `GOPROXY`, and `GOFLAGS`. The GitHub archive token does not authenticate plugin module downloads.

### RR archive access

The `[github.token]` section is optional for public RR source. Its `token` value expands environment variables and is sent as a bearer token on the archive request. With the example above, export `GITHUB_TOKEN` when authentication is needed. Exporting the variable without the token configuration does not enable authentication.

To download from GitHub Enterprise, set `[github] base_url` to your host, such as `https://ghe.example.com`. The RR mirror must be at `<base_url>/roadrunner-server/roadrunner`. This setting does not change plugin module hosts. Archive downloads accept redirects and direct HTTP 200 responses.

## Building

Use Go `1.27.5` or later for this example. Install Velox v3 with the following command.

{% code title="go install" %}

```bash
go install github.com/roadrunner-server/velox/v3/cmd/vx@latest
```

{% endcode %}

Add the Go binary installation directory to `PATH`. Build from the directory that contains `velox.toml`:

{% code title="vx build" %}

```bash
vx build -c velox.toml -o .
```

{% endcode %}

| Option | Meaning |
| --- | --- |
| `-c`, `--config` | Configuration file. Defaults to `velox.toml`. |
| `-o`, `--out` | Output directory. Defaults to the current directory. |

The command produces `./rr`. When the target matches the host OS and architecture, Velox checks `rr --version` before it replaces the output binary. For a cross-build, run that check on the target system. The output directory can be on another filesystem, including a container volume mount.

Build errors include the last 8 KB of the Go command's standard error output. Set `log.level = "debug"` to see that output while the command runs.

### Reproducible builds

`SOURCE_DATE_EPOCH` sets the binary build timestamp in Unix seconds. Without a valid value, Velox uses the current time. The reported binary version comes from `roadrunner.ref`; the old `VERSION` and `TIME` environment variables are not used.

Keep the Velox revision, RR commit, plugin tags, Go toolchain, target platform, build flags, and environment fixed for repeated builds. Keep local replacement contents fixed.

After Go resolves dependencies, Velox checks semver plugin pins. A different resolved version causes the build to fail. Use `[[replaces]]` to force a version only after you check its compatibility.

Non-semver plugin refs, including `latest`, branch names, and commit SHAs, skip this version comparison. A same-module replacement compares its replacement version with the requested plugin tag. Local and different-module replacements skip the comparison.

## Known limitations

- Windows targets are rejected, including `target_platform.os = "windows"`.
- The Connect/gRPC build server, `vx server`, and `--address`/`-a` are removed. Use `vx build`.
