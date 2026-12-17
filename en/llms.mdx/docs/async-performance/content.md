# Async and performance

- URL: https://revetw.github.io/cga-docs/en/docs/async-performance
- Summary: Redis caching, the asynchronous write worker, schedules and serverless deployment: when to use them, how to turn them on, and the trade-offs.
- Product: CodeGenApps (CGA)

## Overview [#overview]

When a project's traffic or data volume grows, the default settings alone may no longer be enough. This page introduces the mechanisms CGA provides for performance and scalability, explaining the problem each solves, how to turn it on, and what to watch when using it. All of them are platform-level settings and do not change your table structure or annotations.

| Capability | What it solves | How to turn it on |
| --- | --- | --- |
| Redis cache | Repeated reads slowing down the database | `scaffold gencode --redis` |
| Asynchronous write worker | Heavy writes overwhelming the database | `--redis --queue-provider=redis\|sqs` |
| Schedules | Running flows on a timer | Set Cron when creating a [workflow](/docs/workflow) |
| Serverless deployment | Avoiding compute cost while idle | The default form of cloud deployment |

## Redis cache [#redis-cache]

With `--redis`, a **two-layer cache** is enabled:

| Layer | Content |
| --- | --- |
| Model cache | High-frequency reads of the repository layer, such as `GetByID` / `GetByPK` and `ListByIDs` / `ListByPKs` (both single and composite primary keys are supported), wrapped in `CachedRepository` |
| Response cache | The list API is cached for **15 seconds** (the key carries a data version, and it is invalidated immediately after every successful write), keyed by the **full request URL** (including all query parameters) |

- After a write succeeds (including batch writes and writes by the asynchronous worker), the corresponding cache keys are cleared automatically.
- GraphQL's Dataloader is integrated with the cache, and nested queries take from Redis first.
- The response cache prevents identical queries (paging, sorting, filtering) from hitting the database repeatedly within a short time.
- Redis has a **circuit breaker**: when Redis does not respond while running, the API temporarily skips the cache and reads the database directly, so that not every request is stuck waiting for Redis.

<Note title="Lists have a short cache of 15 seconds">
  List responses have a short cache of 15 seconds, but it is invalidated immediately after every successful write, so a list or single-record query right after writing reads the new data.
</Note>

<Important title="Tables with @rule=hide columns do not use the model cache">
  The model cache serializes to JSON, so `@rule=hide` columns are not stored in Redis. If the model cache were still used, an update flow of "read first (hitting the cache, with the hidden column empty) and then write the whole record back" would wipe out the hidden column, for example clearing `password_hash` when admin updates a user. So such tables (like `users`) **read the database directly** and skip the model cache.
</Important>

## Asynchronous write worker [#asynchronous-write-worker]

For heavy writes, the API pushes write operations into a queue, and a separate worker writes them to the database in batches, smoothing out spikes.

### Turning it on [#turning-it-on]

```bash
scaffold gencode --project_id=<id> --env=<env> --redis --queue-provider=redis
scaffold build
scaffold build-worker   # build the worker
scaffold run-worker     # run the worker
```

`--queue-provider` supports `redis` (Redis Stream) and `sqs`, and must be used with `--redis`.

### How API behavior changes [#how-api-behavior-changes]

Once it is enabled, create, update and batch writes **do not wait for the database**, and return **`202 Accepted`** (with no response body), which means the request has been accepted and queued. Deletes do not go through the async path and still return `204` synchronously.

<Important title="Asynchronous writes are not reflected immediately">
  When `202` is returned, the data has not yet been written to the database, and a read may not see it for a while. For flows that need "read it right after writing" or that "use the result of the write in later steps" (for example checkout or stock deduction), do not use asynchronous writes.
</Important>

### How the worker operates [#how-the-worker-operates]

| Mechanism | Description |
| --- | --- |
| Double-trigger buffer | Writes every `WORKER_FLUSH_INTERVAL` (5 seconds by default), or immediately when the pending count of a table reaches `WORKER_BATCH_SIZE` (100 by default) |
| Batch merging | Grouped by column structure, several `INSERT`s are merged into one multi-row `INSERT` and several `UPDATE`s into one `UPDATE ... CASE`, and columns with no value still trigger the database defaults |
| Connection pool | An optimized connection pool is set up at startup (100 maximum connections, 25 idle) |
| Cache invalidation | After a batch update or delete succeeds, the corresponding Redis cache keys are cleared actively, to avoid reading stale data |
| Reliable acknowledgement | `XAck` is sent to the Redis Stream only after the database transaction succeeds **and** the cache has been cleared. If the worker crashes midway, the message is not lost and is processed again by another worker |
| Horizontal scaling | Using Redis Stream consumer groups, starting several worker instances raises throughput linearly without duplicate processing |

## Schedules [#schedules]

When you create a [workflow](/docs/workflow), you can set a Cron schedule, and a cloud scheduling service calls that workflow at the specified time. This makes up for the limitation that workflows can "only be triggered over HTTP", for example settling accounts at midnight every day or syncing data every hour.

See [the schedules of the workflow engine](/docs/workflow) for details.

## Serverless deployment [#serverless-deployment]

For cloud deployment, `scaffold build` produces:

| Executable | Purpose |
| --- | --- |
| The main API executable | Connects to API Gateway, handles HTTP / REST / GraphQL, and runs as a Lambda |
| `ws_main` | Built separately when `--ws` is enabled, and connects to API Gateway WebSocket (`$connect`, `$disconnect`, `$default`) |

- It runs as a Lambda, so **it incurs no compute cost while idle** (pay-as-you-go), and scales out automatically when traffic grows.
- The project's settings, workflows and WebSocket connection state are all stored in a managed database in the cloud, and do not depend on the memory of a long-running server.

<Note title="Compared with an always-on database">
  An always-on PostgreSQL and application server must be paid for even when there is no traffic. The compute part of serverless is billed by usage, which suits projects with uneven traffic or early-stage projects.
</Note>

## API rate limits by plan [#api-rate-limits-by-plan]

| Plan | API rate limit |
| --- | --- |
| Free | 10 RPS / Burst 30 |
| Hobby | 30 RPS / Burst 60 |
| Pro | 100 RPS / Burst 200 |
| Business | 10000 RPS / Burst 5000 |

Requests over the limit return `429`. There is currently no monthly request quota or overage billing.

The numbers follow the product's "Plans" page.

## Troubleshooting [#troubleshooting]

<Accordions>
<Accordion title="A write returns 202 but the data cannot be found?">

This is the normal behavior of asynchronous writes: the data is waiting in the queue for the worker to write it (at most about `WORKER_FLUSH_INTERVAL`). Check that the worker is running. For flows that need immediate consistency, turn asynchronous writes off.

</Accordion>
<Accordion title="After enabling Redis some columns were wiped?">

Redeploy the API and try again. When the "Update now" prompt appears at the top of the project page, update first.

</Accordion>
<Accordion title="The schedule did not run?">

Check that Cron was set when the workflow was created and that the Cron expression is valid. Deleting a workflow also removes its schedule.

</Accordion>
</Accordions>

## Related resources [#related-resources]

- [Workflow engine](/docs/workflow)
- [Atomic operations](/docs/atomic)
- [How it works](/docs/architecture)
