# Project Context v3

**Date:** 2026-12-30 | **Replaces:** v2 (`docs/archive/PROJECT_CONTEXT_v2_pl.md`) | **Current stage:** 0 done, stage 1 next

This file is the single source of truth. If the code, a conversation or an older document disagrees with it, this file wins until a new version is written.

Decision status: **[FIXED]** agreed, **[DEFAULT]** working assumption that may be challenged, **[OPEN]** not decided.

## 1. Goal

Build a simplified flash-sale backend that survives a sudden traffic spike, and measure what each technique contributes. The author must be able to explain and defend every mechanism and design a similar system later.

In scope: backend, architecture, DevOps, cloud, QA.
Out of scope: UI, authentication, payments, shopping cart, stock reservation, message queues.

Simplicity wins: a smaller system that works beats a larger one that might not.

### What "the system survives" means [DEFAULT]

- No overselling, in any region or in total.
- No duplicate order for a retried purchase.
- No HTTP 500 caused by load. Excess traffic is rejected quickly with 429 or 503.
- Accepted requests stay within a p95 latency limit, set after the baseline measurement [OPEN].

## 2. Working agreement [FIXED]

The project is AI-assisted. The author sets the direction, questions and accepts decisions, and reviews every change. The AI assistant proposes solutions and writes code.

Every step follows the same order:

1. The assistant explains what will happen, how it works and why. No code yet.
2. The author asks questions; the assistant asks one check question.
3. Code comes only after the author confirms the step is clear: complete files with their paths, never single-line edits or archives.
4. The author reviews `git diff`, runs it and commits. One step, one commit.

At the end of every stage: a stage summary, updated study notes and an AI log entry. If a decision changed, a new version of this file is written.

Rules for the AI assistant:

- Read the current version of this file first. Ignore `docs/archive/`; it is history.
- Do not extend the scope or change a [FIXED] decision without asking.
- Code, comments, messages, commits, README and this file are in English. Conversation, study notes and the AI log are in Polish.
- Report measurements as they are, including results that contradict the expectations.

## 3. Documentation

| File | Purpose | Language |
|---|---|---|
| `README.md` | Overview for visitors | English |
| `docs/PROJECT_CONTEXT_vN.md` | Source of truth; exactly one current version | English |
| `docs/archive/` | Previous context versions, read-only | as written |
| `docs/stages/stage_N.md` | What was built, results, problems | English |
| `docs/pl/learning_notes.md` | Concepts, gaps, topics to extend | Polish |
| `docs/pl/ai_worklog.md` | How the AI was used and corrected | Polish |

To create a new version: move the current file to `docs/archive/`, create `vN+1`, add a row to section 11, and update the link in `README.md`.

## 4. Starting point

The code comes from the synchronous variant of the author's master's thesis. The two repositories are independent. Rules made for the thesis experiment (no cache, no optimisation, a single API instance) do **not** apply here.

Working: product list and details, purchase, order lookup, idempotency, atomic stock decrement, API Dockerfile, compose files, seed, correctness checks.

Known gaps:

- `docker-compose.sync.yml` has a fixed container name and host port, so the API cannot be scaled.
- The API has no health check endpoints.
- There is no metrics endpoint and no load test.
- There is no automated test for two *simultaneous* requests with the same idempotency key.
- Integration tests need a manually started database on `localhost:5432`.

Solution layout (`src/`): `Shop.Domain`, `Shop.Application` (use cases, interfaces), `Shop.Infrastructure` (EF Core reads, raw SQL for purchases), `Shop.Api.Common` (shared HTTP layer), `Shop.Api.Sync` (host), `Shop.IntegrationTests`.

## 5. Target architecture

```
k6 -> Gateway (YARP) -> API x N -> Redis
                                -> PostgreSQL: south | central | north
Prometheus + Grafana collect metrics from the gateway and the API
```

| Component | Responsibility |
|---|---|
| k6 | Open-model load (arrival rate), simulated client IPs |
| Gateway | Picks the region, balances load, limits traffic, removes unhealthy instances |
| API | Business logic. Stateless: any instance can serve any region |
| Redis | Catalogue cache, sold-out flag, user-to-region assignment |
| PostgreSQL | One database per region. Final authority on stock |

### 5.1 Regions [FIXED: three regions; DEFAULT: names and split]

| Region | Voivodeship | Share of hot stock |
|---|---|---|
| `south` | Małopolskie | 40 |
| `central` | Mazowieckie | 30 |
| `north` | Pomorskie | 30 |

Each database holds the full catalogue but only its own part of the stock, like a regional warehouse. This is sharding, not replication: copying the full stock to three databases would sell every item three times.

- **Gain:** one hot row becomes three, so purchases of the same product can run in parallel.
- **Cost:** one region can sell out while another still has stock.

The client IP is simulated and mapped to a region by a configured table, because real IP geolocation is unreliable at voivodeship level. Unknown addresses go to `central` [DEFAULT]. The gateway trusts a forwarded client IP only from known sources; otherwise clients could choose their region by forging a header.

### 5.2 Finding an order [FIXED]

The public order number contains the region: `south-3f2b8c1e-...`. Order lookup reads the region from the number and ignores the client IP, so an order stays visible wherever the customer is.

The region is part of the public number only; `orders.id` in the database remains a UUID.

### 5.3 Retried purchases [DEFAULT]

A purchase retried from another region could create a second order, because uniqueness is enforced per database. On first contact the user is therefore assigned to a region in Redis (`SET NX` with an expiry covering the sale). The IP decides only the first time.

Known limit: if Redis loses the assignment, the risk returns. Behaviour when Redis is unavailable is [OPEN], to be decided in stage 3.

### 5.4 Cache [DEFAULT]

Cache-aside with a TTL of about 30 seconds for the catalogue. Displayed stock may be slightly out of date; the database decides during the purchase. A sold-out flag stops hopeless purchases before they reach the database. It is safe only while stock never increases. Full CQRS is not used.

### 5.5 Overload

Without a queue there is nowhere to store excess work, so it is rejected early at the gateway. Connection pools stay small: `instances x pool size` must fit the limit of every database (`max_connections=200`).

## 6. API contract

Base path: `/online-store-api/v1`. JSON in camelCase, times in ISO 8601 UTC, statuses in upper case.

| Endpoint | Result |
|---|---|
| `GET /products` | Paged list. `page`, `pageSize` (1-100), `sort` (`name`, `price`), `order`, `category`, `minPrice`, `maxPrice`. No stock |
| `GET /products/{id}` | Details with `stockAvailable`; `404 PRODUCT_NOT_FOUND` |
| `POST /orders` | Buys 1-5 units of one product. Headers `X-User-Id`, `Idempotency-Key` (max 64 characters) |
| `GET /orders/{id}` | Order; `404 ORDER_NOT_FOUND`. Changes to the regional number in stage 3 |

`POST /orders` responses:

| Situation | Code |
|---|---|
| Confirmed | `201`, `CONFIRMED` |
| Out of stock or product missing | `409`, `REJECTED` with `rejectionReason` |
| Same key, same content | `200` with the existing order |
| Same key, different content | `422 IDEMPOTENCY_KEY_REUSED` |
| Invalid request or missing header | `400` |
| Overload (added in stage 4) | `429` or `503` |

Errors: `{ "error": { "code": "...", "message": "..." } }`.

## 7. Data and correctness

- `products(id, name, category, price, stock_initial, stock_available)`
- `orders(id, user_id, product_id, quantity, status, rejection_reason, idempotency_key, created_at, processed_at)`, unique `(user_id, idempotency_key)`

`orders.id` is a UUIDv5 derived from `userId:idempotencyKey`, so a retry always produces the same id. `orders.product_id` has no foreign key on purpose: rejected orders for missing products are stored too.

One purchase is one transaction in one regional database:

1. Insert the order as `PENDING`; a conflict means a duplicate.
2. `UPDATE products SET stock_available = stock_available - q WHERE id = ... AND stock_available >= q`.
3. Set `CONFIRMED` or `REJECTED` and commit.

After every load test, `database/scripts/verify_db.sh` must pass. From stage 3 it must also check every region, the total stock, and that no `(user_id, idempotency_key)` exists in two regions.

Seed: 2,000 products; ids 1-100 are hot with 100 units each in total, the others have 100,000. Test user ids: 1-10,000.

## 8. Experiments

| # | Question | Expected result |
|---|---|---|
| E1 | Do more API instances increase read throughput? | Yes, until CPU or database limits |
| E2 | Do more API instances increase purchases of one hot product? | No, the row lock is the limit |
| E3 | Does the balancing algorithm matter when one instance is slow? | Load-aware algorithms beat round robin |
| E4 | Do three regional databases increase hot-product purchases? | Yes, below 3x on shared hardware |
| E5 | How much database load does the cache remove? | Most catalogue reads |
| E6 | Is scheduled scaling better than reactive scaling for an announced sale? | Yes, reactive scaling starts too late |

Expected results are hypotheses, not findings. Every experiment is compared with the baseline.

On the laptop, k6, the API and the databases share one CPU. Containers get CPU limits, and only relative results are reported.

## 9. Stages

| Stage | Scope | Done when |
|---|---|---|
| 0 | Cleanup, context v3, README | Only current documents are in use |
| 1 | Baseline; API x N, YARP, health checks, k6, Prometheus, Grafana | Killing one instance does not stop the system |
| 2 | Round robin, least requests, power of two choices, own latency-aware policy | E3 measured |
| 3 | Three databases, IP routing, regional order numbers, user assignment in Redis | E2 and E4 measured; orders found from any region |
| 4 | Catalogue cache, sold-out flag, rate limiting | E5 measured; overload gives 429/503, not 500 |
| 5 | Unit, integration (databases in containers) and API tests; GitHub Actions | A failing test blocks a merge |
| 6 | Terraform, AWS (ECS Fargate, ALB, RDS, ElastiCache, ECR, CloudWatch), automated deployment, smoke tests | A push deploys a new version; `destroy` removes everything |
| 7 | Autoscaling, final load test, report | E1 and E6 measured |

The progress presentation is planned for about 2027-01-06. Target: stages 1-3 locally, the rest shown as a plan.

## 10. Risks and open questions

- **Service discovery on AWS:** YARP must notice instances that appear and disappear. Fallback: ALB sends traffic straight to the API, which picks the region itself.
- **AWS cost:** budget of about 100 PLN. Budget alert, and `terraform destroy` after every session. Prices are checked before stage 6.
- **Too much scope:** stages are independent; stages 1-5 are a complete project without AWS.
- **[OPEN]** Rename `Shop.Api.Sync`: "Sync" only made sense in the thesis. Decide in stage 1.
- **[OPEN]** p95 limit, load levels and container limits: after the baseline.

## 11. Decision log

| Date | Decision | Reason | Rejected |
|---|---|---|---|
| 2026-12-30 | Three regional databases with divided stock | Removes the single hot row | Identical copies (would oversell); 16 regions (complexity) |
| 2026-12-30 | Region inside the order number | Orders never disappear when the customer moves | Central orders table: a purchase would span two databases without one transaction |
| 2026-12-30 | User-to-region assignment in Redis [DEFAULT] | Prevents duplicates on retries from another region | Region from the IP every time |
| 2026-12-30 | No message queue | Covered in the master's thesis | RabbitMQ, waiting room |
| 2026-12-30 | One shared API pool for all regions [DEFAULT] | One group to scale and deploy | Separate API pools per region |
| 2026-12-30 | YARP as the gateway [DEFAULT] | .NET, supports custom balancing policies | nginx, Traefik |
| 2026-12-30 | AWS and Terraform | AWS is the author's career target; Terraform works across clouds | Azure, AWS CDK |
| 2026-12-30 | No PgBouncer, no Kubernetes, no custom autoscaler | Keeps the project finishable | - |
| 2026-12-30 | Baseline before any change | Without it no improvement can be proven | - |
