# Regional Flash-Sale Backend

A backend for flash sales (Black Week style drops): a small stock of popular products, a sudden wave of buyers, and one hard rule: **never sell more than there is**.

The goal is a system that stays correct and responsive when traffic spikes, with measurements that show what each scaling technique actually changes.

> **Status:** work in progress. The core API and database work today; the scaling layer is being built in stages (see below).

## What works today

- ASP.NET Core (.NET 10) API: product catalogue, purchase, order lookup
- PostgreSQL 17 with a deterministic seed of 2,000 products, 100 of them "hot"
- Atomic stock decrement and idempotent purchases (safe to retry)
- Integration tests, including 100 concurrent purchases without overselling
- A script that checks the correctness rules directly in the database

## Target architecture

```
k6 (load generator, simulated client IPs)
  -> Gateway (YARP): region from IP, load balancing, rate limiting
      -> API x N (stateless, scaled out and in)
          -> Redis: catalogue cache, sold-out flag, user-to-region assignment
          -> PostgreSQL: south | central | north (one database per region)

Prometheus + Grafana: live metrics
```

Each region owns part of the stock, so buyers of the same hot product no longer wait for a single database row.

## Roadmap

| Stage | Scope | Status |
|---|---|---|
| 0 | Repository and documentation cleanup | done |
| 1 | Baseline measurement, multiple API instances, gateway, health checks, metrics | next |
| 2 | Load-balancing algorithms compared | planned |
| 3 | Regional databases and IP-based routing | planned |
| 4 | Redis cache and overload protection | planned |
| 5 | Automated tests and CI (GitHub Actions) | planned |
| 6 | AWS deployment with Terraform | planned |
| 7 | Autoscaling and final load test | planned |

## Run it locally

Requires Docker.

```bash
docker compose -f docker-compose.sync.yml up -d --build --wait
curl http://localhost:5033/online-store-api/v1/products/1
```

Run the tests (requires the .NET 10 SDK and the database started above; the tests modify its data):

```bash
dotnet test src/Shop.sln
```

## Documentation

- [Project context](docs/PROJECT_CONTEXT_v3.md): scope, architecture, API contract and design decisions
- `docs/pl/`: study notes and the AI collaboration log (in Polish)

## Background

A university project (AGH, scalable web application techniques). It started from the synchronous API built for the author's master's thesis and is developed separately.
