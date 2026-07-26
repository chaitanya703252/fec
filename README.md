# smart-agriculture-feild-monitoring

A three-tier **fog/edge computing** pipeline for monitoring farm fields, built in Python 3.12.

Five kinds of field sensor stream readings every few seconds. A **fog node running on the
farm** buffers them, reduces each 10-second window to a compact summary, and evaluates the
alarm rules locally — before any data leaves the site. Only those summaries travel to the
cloud, where a queue absorbs them, a Lambda writes them to DynamoDB, and a live web
dashboard serves them to the browser.

**Many noisy readings in at the edge, few meaningful records out to the cloud, one live
dashboard on top.**

> A full, code-referenced walkthrough of the design and every non-obvious decision is in
> **[PROJECT_EXPLAINED.md](PROJECT_EXPLAINED.md)**.

---

## Why a fog tier at all?

A soil probe sampling every 2 seconds produces ~43,200 readings a day, and almost all of
them say "still fine". Sending each one to the cloud costs bandwidth, ingestion and storage
to learn nothing — and farms have unreliable connectivity, so a naive sensor-to-cloud design
loses both data *and* alarms during an outage.

The fog node fixes that by collapsing each 10-second window into one record
(`count`, `min`, `max`, `avg`, `latest`) and deciding the alarms on site.

---

## Architecture

```
 sensors (edge)            fog node                        cloud (AWS)
┌──────────────────┐     ┌─────────────────────┐        ┌────────────────────┐
│ soil_moisture ×2 │     │ POST /ingest        │        │ SQS queue          │
│ temperature      │────►│ buffer by           │───────►│                    │
│ humidity         │     │ (sensor_type, site) │  batch └─────────┬──────────┘
│ light_intensity  │     │                     │                  │ event source
│ rainfall         │     │ every 10s:          │                  ▼   mapping
└──────────────────┘     │  snapshot + clear   │        ┌────────────────────┐
  random-walk values     │  aggregate()        │        │ Lambda (processor) │
  local buffer + retry   │  evaluate() → alerts│        └─────────┬──────────┘
                         └─────────────────────┘                  ▼
                                                        ┌────────────────────┐
                                                        │ DynamoDB           │
                                                        └─────────┬──────────┘
       browser                                                    ▼
┌──────────────────┐                       ┌──────────────────────────────────┐
│ Chart.js, polls  │◄───── /api/* ────────►│ dashboard API (FastAPI + Mangum) │
│ every 2.5s       │                       │ behind API Gateway               │
└──────────────────┘                       └──────────────────────────────────┘
```

---

## Signals and alarm rules

| Sensor type | Unit | Rule reads | Fires when | Alarm |
|---|---|---|---|---|
| `soil_moisture` | % | `avg` | `< 20` | `irrigation_needed` |
| `temperature` | °C | `avg` | `> 35` | `heat_stress` |
| `temperature` | °C | `min` | `< 3` | `frost_risk` |
| `humidity` | % | `avg` | `> 90` | `fungal_risk` |
| `light_intensity` | lux | `avg` | `< 1000` | `low_light` |
| `rainfall` | mm | `max` | `> 10` | `heavy_rain` |

The third column is the deliberate part. **Sustained** conditions are judged on the window
average, which filters out sensor noise. **Instantaneous** ones are judged on the extreme —
frost on the `min`, heavy rain on the `max` — because a window can average a comfortable 8 °C
while briefly touching −1 °C, and averaging would erase the exact reading that matters.

---

## Layout

| Path | Tier | What it does |
|---|---|---|
| `sensors/sensor.py` | edge | bounded random-walk generator, local buffer, batched POST with retry |
| `fog/app.py` | fog | FastAPI `/ingest` + `/health` + the 10-second flush loop |
| `fog/aggregation.py` | fog | reduce one window's readings to a single summary |
| `fog/alerts.py` | fog | the threshold rule table and `evaluate()` |
| `fog/publisher.py` | fog | SQS publishing, chunked at the 10-entry API limit |
| `backend/processor/` | cloud | SQS-triggered Lambda that writes each summary to DynamoDB |
| `backend/dashboard/` | cloud | FastAPI read API + the static dashboard front-end |
| `infra/` | — | Docker Compose stack, LocalStack init, verification and load-test scripts |
| `tests/` | — | 39 pytest tests |

---

## Quick start

Runs the entire system locally — LocalStack standing in for AWS, so no cloud account needed:

```bash
docker compose -f infra/docker-compose.yml up --build
```

That starts ten containers (LocalStack, the fog node, six sensors, a one-shot Lambda
deployer, and the dashboard).

- Dashboard: **http://localhost:8080**
- LocalStack: http://localhost:4566

Allow 20–30 seconds for the first window to close and traverse the pipeline before charts
appear.

**Prove it works end to end** — polls DynamoDB until all five sensor types have records:

```bash
python infra/verify_pipeline.py
```

**Demonstrate elastic scaling** — 2,000 messages from 32 threads, using synthetic sensor
types so it never pollutes the live partitions:

```bash
python infra/burst.py --messages 2000 --workers 32
```

**Tear down:**

```bash
docker compose -f infra/docker-compose.yml down -v
```

---

## Tests

```bash
pip install -r requirements-dev.txt
pytest
```

39 tests, no Docker or AWS credentials required — `tests/conftest.py` loads the tier modules
by path and boto3 is replaced with fakes.

---

## Local vs AWS

The same code runs in both places, switched by a single environment variable:

- `AWS_ENDPOINT_URL` **set** (e.g. `http://localstack:4566`) → boto3 talks to LocalStack.
- `AWS_ENDPOINT_URL` **unset** → boto3 talks to real AWS.

Passing `endpoint_url=None` is identical to not passing it, so there is no `if local:` branch
anywhere in the codebase. `backend/dashboard/lambda_handler.py` wraps the same FastAPI app in
Mangum, so every route runs unchanged under both `uvicorn` and API Gateway.

`readme.txt` holds the full setup, configuration and testing reference, including every
environment variable and its default.

> **Note on the AWS deployment section of `readme.txt`:** the live deployment was provisioned
> by a shared Terraform module that lives in the coursework portfolio repository, not in this
> standalone repo, so `terraform/` is not included here. The local Docker Compose stack above
> is fully self-contained and needs no AWS account.
