# KafScale

> **Start here: [github.com/KafScale/platform](https://github.com/KafScale/platform)** is the main KafScale repository. Star it, browse the code, and open [issues](https://github.com/KafScale/platform/issues) or [discussions](https://github.com/KafScale/platform/discussions) there.
>
> Website and docs: **[kafscale.io](https://kafscale.io/)**

**An open streamhouse on S3 and Cloudflare R2. Apache 2.0, stateless Go brokers on Kubernetes, standard Kafka clients.**

[![Release](https://img.shields.io/github/v/release/KafScale/platform?sort=semver)](https://github.com/KafScale/platform/releases)
[![Coverage](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/KafScale/platform/gh-pages/badges/coverage.json)](https://github.com/KafScale/platform/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/KafScale/platform/blob/main/LICENSE)

KafScale is an Apache 2.0 open streamhouse: Kafka on S3 or Cloudflare R2, running in your own Kubernetes cluster. Brokers are stateless Go processes that keep no local disks. Every acknowledged record lives in object storage, and the built-in Iceberg and SQL processors read those segments straight from the bucket, without going through the brokers. The `.kfs` segment format is documented, so anything that can read S3 can read your data. Your existing Kafka clients and tools keep working.

If you run WarpStream and want a self-hosted, Apache 2.0 alternative with no vendor control plane, see [Migrate from WarpStream](https://kafscale.io/migrate-from-warpstream/) and the [comparison](https://kafscale.io/comparison/).

## How it works

- **Stateless brokers.** Brokers handle Kafka traffic and buffer segments in memory. Scale them up and down without moving data or rebalancing partitions.
- **Object storage as the log.** Immutable segments and index files go straight to S3, Cloudflare R2 or another S3-compatible store.
- **etcd for metadata.** Topics, offsets and consumer group state live in etcd in your cluster.
- **One endpoint.** A proxy rewrites Kafka metadata responses, so clients see one DNS name while brokers scale behind it.
- **Processors that skip the broker.** The Iceberg and SQL processors read finished segments from the bucket directly, so analytics never competes with streaming.
- **Kubernetes operator.** Install the operator, define a topic, produce with the Kafka tools you already use.

## When it fits, and when it does not

KafScale fits ETL, logs, telemetry, analytics, async events, backup and long retention, where S3 write latency is fine and you want to run it yourself without managing disks.

It is not for you if you need sub-10 ms latency, Kafka transactions and exactly-once, compacted topics, or a fully managed service.

## Get started

- Try it on your laptop with Docker Compose: [local quickstart](https://kafscale.io/local-quickstart/)
- Run it on Kubernetes with Helm: [quickstart on Kubernetes](https://kafscale.io/quickstart/)
- Run it on Cloudflare R2: [Cloudflare R2 how-to](https://kafscale.io/howto/cloudflare-r2/)

The [platform README](https://github.com/KafScale/platform#readme) walks through backing up an existing Kafka cluster to S3 with kaf-mirror in about ten minutes.

## Demo videos

From the [Scalytics YouTube channel](https://www.youtube.com/@scalytics):

- [Build a planet scale data lake with KafScale on Cloudflare](https://www.youtube.com/watch?v=L26q8q1wZL8): full walkthrough
- [KafScale, SQL Processor and Iceberg Processor in parallel in Cloudflare](https://www.youtube.com/watch?v=2dVxc2X9YAE): 1 minute clip
- [Kpow on KafScale: a Kafka management UI, unchanged](https://www.youtube.com/watch?v=RFkGc_4IKPY)
- [KafScale v2.3.0: Post-quantum TLS](https://www.youtube.com/watch?v=GGNzwf3ffk0)

More demos are on [kafscale.io/demos](https://kafscale.io/demos/).

## Links

- Website and docs: [kafscale.io](https://kafscale.io/) and [kafscale.io/docs](https://kafscale.io/docs/)
- Architecture: [kafscale.io/architecture](https://kafscale.io/architecture/)
- Comparison with other Kafka-compatible platforms: [kafscale.io/comparison](https://kafscale.io/comparison/)
- Latency and batching: [kafscale.io/latency](https://kafscale.io/latency/)
- Releases: [GitHub releases](https://github.com/KafScale/platform/releases) and [release notes](https://kafscale.io/releases/)
- Questions and ideas: [Discussions](https://github.com/KafScale/platform/discussions)

## Repositories

| Repo | What it is |
|---|---|
| [platform](https://github.com/KafScale/platform) | Broker, proxy, operator, processors, console, Helm chart and docs |
| [onboarding-tutorials](https://github.com/KafScale/onboarding-tutorials) | Examples for developers, including Spring Boot, Flink and Spark |
| [k6suite](https://github.com/KafScale/k6suite) | k6 load and stress tests for KafScale |
| [kaf-mirror](https://github.com/KafScale/kaf-mirror) | Kafka-to-Kafka replication on franz-go with a web dashboard, REST API and CLI. Fork of [scalytics/kaf-mirror](https://github.com/scalytics/kaf-mirror) |

The latest release is [v2.3.1](https://github.com/KafScale/platform/releases/tag/v2.3.1).

## Related: KafClaw

[KafClaw](https://github.com/KafClaw) is our sister project: agents for your data streaming. [KafClaw](https://github.com/KafClaw/KafClaw) is a compact agent runtime written in Go. It uses Kafka topics to connect agents into groups and swarms, and works with KafScale as the event transport. Docs are at [kafclaw.scalytics.io](https://kafclaw.scalytics.io).

More open source from the same team is listed at [scalytics.io/open-source](https://www.scalytics.io/open-source). Why KafScale exists, in the words of its author: [KafScale on novatechflow](https://www.novatechflow.com/p/kafscale.html).

## Get involved

Bugs and feature requests go to [platform issues](https://github.com/KafScale/platform/issues). Pull requests are welcome, and no CLA is required. Read [CONTRIBUTING](https://github.com/KafScale/platform/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/KafScale/platform/blob/main/CODE_OF_CONDUCT.md) first. Report security problems as described in the [security policy](https://github.com/KafScale/platform/blob/main/SECURITY.md), not in public issues.

KafScale is Apache 2.0 licensed and sponsored by [Scalytics, Inc.](https://www.scalytics.io) Need it run or supported for you? See [Lascaris](https://www.scalytics.io/lascaris).
