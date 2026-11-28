> **Draft:** this describes the profile after my backend curriculum is finished. Much of it is not built yet.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:191724,50:31748f,100:c4a7e7&height=200&section=header&text=Rahul%20Nayak&fontSize=56&fontColor=e0def4&animation=fadeIn&fontAlignY=36&desc=Backend%20%E2%80%A2%20Distributed%20Systems%20%E2%80%A2%20AI%20Infrastructure&descAlignY=58&descSize=18" width="100%" alt="Rahul Nayak" />

<a href="https://github.com/prometheus-97">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=800&color=C4A7E7&center=true&vCenter=true&width=640&lines=B.Tech+CSE+%40+NIT+Rourkela;Building+fault-tolerant+backend+systems;Durable+execution+%E2%80%A2+Queues+%E2%80%A2+Crash+recovery;Open+to+backend+and+infrastructure+internships" alt="Introduction" />
</a>

</div>

---

### About

I am a Computer Science undergraduate at **NIT Rourkela** (B.Tech, class of 2029) with a focus on backend engineering and distributed systems.

I learn by building production-style systems end to end, with particular attention to how they behave under failure: delivery guarantees, retries, idempotency, leases, and crash recovery. Significant design decisions in my projects are recorded as Architecture Decision Records, documenting the alternatives considered and the trade-offs accepted.

- Built **Sendwright**, a multi-tenant webhook delivery platform in TypeScript
- Built a **distributed CI execution platform** in Go
- Currently building **Helmrun**, a distributed platform for executing AI agents reliably
- Practising data structures and algorithms consistently alongside project work

---

### Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### Sendwright &nbsp;<sub>`Webhook delivery platform`</sub>

A multi-tenant service that accepts events and delivers them to customer endpoints, built so that accepted events survive crashes and failed deliveries can be inspected and replayed.

**Architecture highlights**
- Idempotent ingestion and a transactional outbox to Amazon SQS
- Leases, fencing and reconciliation for crash recovery
- Retries with backoff and jitter, dead-letter handling, manual replay
- HMAC-signed requests and SSRF-hardened delivery
- Per-tenant and per-endpoint rate limits

`TypeScript` `Express` `PostgreSQL` `Redis` `SQS` `AWS`

</td>
<td width="50%" valign="top">

#### Distributed CI Execution Platform &nbsp;<sub>`Go`</sub>

A CI system of cooperating services that turns repository events into pipeline runs and executes trusted workloads in containers.

**Architecture highlights**
- GitHub App triggers and YAML pipelines validated as a DAG
- Custom scheduler with PostgreSQL leases and fencing
- Docker and Kubernetes Job runners with BuildKit caching
- Durable logs streamed over WebSockets, artifacts in S3
- GitOps deployment with Argo CD and OpenTelemetry tracing

`Go` `gRPC` `PostgreSQL` `Kubernetes` `Argo CD` `S3`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### Helmrun &nbsp;<sub>`In development` · `Private`</sub>

A distributed platform for executing AI agents, featuring asynchronous scheduling, multi-provider LLM support, MCP and tool integration, isolated runtimes, durable run state, retries, cancellation, checkpointing, and crash recovery.

**Architecture highlights**
- PostgreSQL as the single source of truth
- Amazon SQS behind a transactional outbox for at-least-once delivery
- One isolated Kubernetes Job per execution attempt
- SSRF-hardened HTTP tooling
- End-to-end tracing with OpenTelemetry

`TypeScript` `Node.js` `PostgreSQL` `SQS` `Kubernetes` `Redis`

</td>
<td width="50%" valign="top">

#### Tessera &nbsp;<sub>`Design phase`</sub>

A distributed video processing platform that accepts large uploads, transcodes them into multiple quality levels, and prepares them for reliable streaming through horizontally scalable background workers.

**Focus areas**
- Resumable uploads
- Job pipelines and background processing
- Adaptive bitrate streaming
- Horizontally scalable workers

`Distributed Systems` `Background Jobs` `Video Streaming`

</td>
</tr>
</table>

---

### Systems Labs

Smaller builds, each focused on one failure-prone problem.

| Lab | Focus |
|---|---|
| HTTP/1.1 server over raw TCP | Incremental parsing, framing, limits, timeouts |
| Reservation system | Transactions, locking, no overselling under concurrency |
| Distributed rate limiter | Atomic Redis Lua scripts across multiple instances |
| Reliable job processor | Outbox, retries, leases, fencing, crash recovery |

---

### Tech Stack

<div align="center">

**Languages and Runtime**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=ts&theme=dark" height="48" alt="TypeScript" /><br/><sub>TypeScript</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=go&theme=dark" height="48" alt="Go" /><br/><sub>Go</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=js&theme=dark" height="48" alt="JavaScript" /><br/><sub>JavaScript</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=nodejs&theme=dark" height="48" alt="Node.js" /><br/><sub>Node.js</sub></td>
</tr>
</table>

**Backend and APIs**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=express&theme=dark" height="48" alt="Express" /><br/><sub>Express</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=nextjs&theme=dark" height="48" alt="Next.js" /><br/><sub>Next.js</sub></td>
<td align="center" width="96"><img src="https://github.com/grpc.png?size=96" height="48" alt="gRPC" /><br/><sub>gRPC</sub></td>
<td align="center" width="96"><img src="https://github.com/protocolbuffers.png?size=96" height="48" alt="Protobuf" /><br/><sub>Protobuf</sub></td>
</tr>
</table>

**Databases and Storage**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=postgres&theme=dark" height="48" alt="PostgreSQL" /><br/><sub>PostgreSQL</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=redis&theme=dark" height="48" alt="Redis" /><br/><sub>Redis</sub></td>
<td align="center" width="96"><img src="https://github.com/kysely-org.png?size=96" height="48" alt="Kysely" /><br/><sub>Kysely</sub></td>
<td align="center" width="96"><img src="https://github.com/sqlc-dev.png?size=96" height="48" alt="sqlc" /><br/><sub>sqlc</sub></td>
<td align="center" width="96"><img src="https://api.iconify.design/logos/aws-s3.svg?height=48" width="48" height="48" alt="Amazon S3" /><br/><sub>Amazon S3</sub></td>
</tr>
</table>

**Messaging and Streaming**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=kafka&theme=dark" height="48" alt="Kafka" /><br/><sub>Kafka</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=rabbitmq&theme=dark" height="48" alt="RabbitMQ" /><br/><sub>RabbitMQ</sub></td>
<td align="center" width="96"><img src="https://api.iconify.design/logos/aws-sqs.svg?height=48" width="48" height="48" alt="Amazon SQS" /><br/><sub>Amazon SQS</sub></td>
</tr>
</table>

**Cloud and Infrastructure**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=aws&theme=dark" height="48" alt="AWS" /><br/><sub>AWS</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=docker&theme=dark" height="48" alt="Docker" /><br/><sub>Docker</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=kubernetes&theme=dark" height="48" alt="Kubernetes" /><br/><sub>Kubernetes</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=terraform&theme=dark" height="48" alt="Terraform" /><br/><sub>Terraform</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=linux&theme=dark" height="48" alt="Linux" /><br/><sub>Linux</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=cloudflare&theme=dark" height="48" alt="Cloudflare" /><br/><sub>Cloudflare</sub></td>
</tr>
</table>

**Delivery and Scaling**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=githubactions&theme=dark" height="48" alt="GitHub Actions" /><br/><sub>GitHub Actions</sub></td>
<td align="center" width="96"><img src="https://github.com/helm.png?size=96" height="48" alt="Helm" /><br/><sub>Helm</sub></td>
<td align="center" width="96"><img src="https://github.com/argoproj.png?size=96" height="48" alt="Argo CD" /><br/><sub>Argo CD</sub></td>
<td align="center" width="96"><img src="https://github.com/kedacore.png?size=96" height="48" alt="KEDA" /><br/><sub>KEDA</sub></td>
</tr>
</table>

**Observability**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=prometheus&theme=dark" height="48" alt="Prometheus" /><br/><sub>Prometheus</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=grafana&theme=dark" height="48" alt="Grafana" /><br/><sub>Grafana</sub></td>
<td align="center" width="96"><img src="https://github.com/open-telemetry.png?size=96" height="48" alt="OpenTelemetry" /><br/><sub>OpenTelemetry</sub></td>
</tr>
</table>

**Testing**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=vitest&theme=dark" height="48" alt="Vitest" /><br/><sub>Vitest</sub></td>
<td align="center" width="96"><img src="https://github.com/testcontainers.png?size=96" height="48" alt="Testcontainers" /><br/><sub>Testcontainers</sub></td>
<td align="center" width="96"><img src="https://api.iconify.design/logos/playwright.svg?height=48" width="48" height="48" alt="Playwright" /><br/><sub>Playwright</sub></td>
<td align="center" width="96"><img src="https://github.com/k6io.png?size=96" height="48" alt="k6" /><br/><sub>k6</sub></td>
</tr>
</table>

**Tooling**

<table>
<tr>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=git&theme=dark" height="48" alt="Git" /><br/><sub>Git</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=pnpm&theme=dark" height="48" alt="pnpm" /><br/><sub>pnpm</sub></td>
</tr>
</table>

**Explored in Labs**

<table>
<tr>
<td align="center" width="96"><img src="https://github.com/etcd-io.png?size=96" height="48" alt="etcd" /><br/><sub>etcd</sub></td>
<td align="center" width="96"><img src="https://raft.github.io/logo/solo.svg" height="48" alt="Raft" /><br/><sub>Raft</sub></td>
<td align="center" width="96"><img src="https://github.com/temporalio.png?size=96" height="48" alt="Temporal" /><br/><sub>Temporal</sub></td>
<td align="center" width="96"><img src="https://github.com/debezium.png?size=96" height="48" alt="Debezium" /><br/><sub>Debezium</sub></td>
<td align="center" width="96"><img src="https://skillicons.dev/icons?i=elasticsearch&theme=dark" height="48" alt="Elasticsearch" /><br/><sub>Elasticsearch</sub></td>
</tr>
</table>

</div>

---

### How I Build

- Invariants and failure cases are written down before the code
- Correctness is tested against real dependencies, including concurrency and process-kill tests
- Performance claims come from reproducible benchmarks, with their limits stated
- Design decisions are recorded as Architecture Decision Records

---

### GitHub Activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=prometheus-97&show_icons=true&count_private=true&include_all_commits=true&theme=rose_pine&hide_border=true&border_radius=10" alt="GitHub statistics" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=prometheus-97&layout=compact&theme=rose_pine&hide_border=true&border_radius=10" alt="Most used languages" />

<img src="https://streak-stats.demolab.com?user=prometheus-97&theme=rose-pine&hide_border=true&border_radius=10" alt="Contribution streak" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=prometheus-97&bg_color=191724&color=c4a7e7&line=31748f&point=e0def4&area=true&hide_border=true" width="100%" alt="Contribution graph" />

</div>

---

### Connect

<div align="center">

<a href="https://github.com/prometheus-97"><img src="https://img.shields.io/badge/GitHub-prometheus--97-191724?style=for-the-badge&logo=github&logoColor=e0def4" alt="GitHub" /></a>

<sub>Open to backend and infrastructure engineering internships.</sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:c4a7e7,50:31748f,100:191724&height=110&section=footer" width="100%" alt="" />
