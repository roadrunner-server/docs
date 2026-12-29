# Table of contents

## 😃 General

- [What is RoadRunner?](intro/about.md)
- [Features](README.md)
- [Quick Start](intro/quick-start.md)
- [Installation](intro/install.md)
- [Configuration](intro/config.md)
- [Privacy Statement](intro/privacy.md)
- [Contributing](intro/contributing.md)
- [Upgrade and Compatibility](intro/compatibility.md)
- [Upgrade from v2025 to v3](intro/v3-migration.md)

## 👷 PHP Worker

- [Worker](php/worker.md)
- [Workers pool](php/pool.md)
- [Developer mode](php/developer.md)
- [Code Coverage](php/codecoverage.md)
- [Debugging](php/debugging.md)
- [Environment](php/environment.md)
- [Manual workers scaling](php/manual-scaling.md)
- [Auto workers scaling](php/auto-scaling.md)
- [RPC](php/rpc.md)

## 🚀 Customization

- [Building RR with a custom plugin](customization/build.md)
- [Integrating with Golang Apps](customization/embedding.md)
- [Writing a Middleware](customization/middleware.md)
- [Writing a Jobs Driver](customization/jobs-driver.md)
- [Writing a Plugin](customization/plugin.md)
- [Events Bus](customization/events-bus.md)

## 🔌 Plugins

- [Intro into Plugins](plugins/intro.md)
- [Centrifuge (WebSockets)](plugins/centrifuge.md)
- [Service (Systemd)](plugins/service.md)
- [Configuration](plugins/config.md)
- [Server](plugins/server.md)
- [Locks](plugins/locks.md)
- [Redis](plugins/redis.md)
- [TCP](plugins/tcp.md)

## 🌐 Community Plugins

- [Intro into Community Plugins](community-plugins/intro.md)
- [Circuit Breaker](community-plugins/circuit-breaker.md)
- [SendRemoteFile](community-plugins/sendremotefile.md)
- [RFC 7234 Cache](community-plugins/cache.md)

## 📡 App Server

- [Production Usage](app-server/production.md)
- [RoadRunner with NGINX](app-server/nginx-with-rr.md)
- [RR as AWS Lambda](app-server/aws-lambda.md)
- [Docker Images](app-server/docker.md)
- [Kubernetes + Argo CD](app-server/kubernetes-argocd.md)
- [CLI Commands](app-server/cli.md)
- [Systemd](app-server/systemd.md)

## 🔐 Key-Value

- [Intro into KV](kv/overview-kv.md)
- [Memcached](kv/memcached.md)
- [In-Memory](kv/memory.md)
- [BoltDB](kv/boltdb.md)
- [Redis](kv/redis.md)

## 📦 Queues and Jobs

- [Intro into Jobs](queues/overview-queues.md)
- [Google Pub/Sub](queues/google-pub-sub.md)
- [Beanstalk](queues/beanstalk.md)
- [In-Memory](queues/memory.md)
- [RabbitMQ](queues/amqp.md)
- [AMQP 1.0](queues/amqp1.md)
- [Redis](queues/redis.md)
- [BoltDB](queues/boltdb.md)
- [Kafka](queues/kafka.md)
- [NATS](queues/nats.md)
- [NSQ](queues/nsq.md)
- [SQS](queues/sqs.md)

## 🕸️ HTTP

- [Intro into HTTP](http/http.md)
- [Headers and CORS](http/headers.md)
- [Proxy IP parser](http/proxy.md)
- [Rate limiter](http/rate-limiter.md)
- [JWT authentication](http/jwt.md)
- [Static files](http/static.md)
- [X-Sendfile](http/sendfile.md)
- [Streaming](http/resp-streaming.md)
- [Response compression](http/compression.md)

## ⚡️ gRPC

- [Intro into gRPC](grpc/grpc.md)
- [Interceptors](grpc/interceptors.md)
- [Protoreg](grpc/protoreg.md)

## 📈 Logging and Observability

- [OpenTelemetry](lab/otel.md)
- [HealthChecks](lab/health.md)
- [Access Logs](lab/accesslogs.md)
- [AppLogger](lab/applogger.md)
- [Metrics](lab/metrics.md)
- [Grafana](lab/dashboards/dashboards.md)
- [Logger](lab/logger.md)

## 🔀 Workflow Engine

- [Temporal.io](workflow/temporal.md)
- [Worker](workflow/worker.md)

## 🧩 Integrations

- [Spiral Framework](integration/spiral.md)
- [Yii](integration/yii.md)
- [Symfony](integration/symfony.md)
- [Laravel](integration/laravel.md)
- [ChubbyPHP](integration/chubbyphp.md)

## 🧪 Experimental Features

- [List of the Experimental Features](experimental/experimental.md)

## 🚨 Error codes

- [CRC validation failed](known-issues/stdout-crc.md)
- [Allocate Timeout](known-issues/allocate-timeout.md)

## 📚 Releases

- [v3.6.0](releases/v3-6-0.md)
- [v3.5.1](releases/v3-5-1.md)
- [v3.5.0](releases/v3-5-0.md)
- [v3.4.0](releases/v3-4-0.md)
- [v3.3.2](releases/v3-3-2.md)
- [v3.3.1](releases/v3-3-1.md)
- [v3.3.0](releases/v3-3-0.md)
- [v3.2.0](releases/v3-2-0.md)
- [v3.0.1](releases/v3-0-1.md)
- [v3.0.0](releases/v3-0-0.md)
