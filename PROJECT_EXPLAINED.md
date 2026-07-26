# Smart Agriculture Field Monitoring — Full Project Explanation

**Student:** Kondragunta Lakshmi Chaitanya (X25171216)
**Project:** 01 · Python 3.12 · FastAPI · 39 automated tests
**Live dashboard:** https://smart-agriculture-field-monitor.s3.us-east-1.amazonaws.com/index.html
**Live API:** https://el1zzcspfj.execute-api.us-east-1.amazonaws.com/prod

---

## Table of contents

1. [What this project is](#1-what-this-project-is)
2. [The problem we are actually solving](#2-the-problem-we-are-actually-solving)
3. [The big idea: fog / edge computing](#3-the-big-idea-fog--edge-computing)
4. [Architecture at a glance](#4-architecture-at-a-glance)
5. [The five signals and the alarm rules](#5-the-five-signals-and-the-alarm-rules)
6. [Folder / file map — where everything lives](#6-folder--file-map--where-everything-lives)
7. [End-to-end code walkthrough (stage by stage)](#7-end-to-end-code-walkthrough-stage-by-stage)
8. [The data model (messages + database keys)](#8-the-data-model-messages--database-keys)
9. [The dashboard front-end](#9-the-dashboard-front-end)
10. [Local vs real AWS — the one-variable switch](#10-local-vs-real-aws--the-one-variable-switch)
11. [How to set up and run it](#11-how-to-set-up-and-run-it)
12. [Configuration reference](#12-configuration-reference)
13. [Tests](#13-tests)
14. [The live AWS deployment](#14-the-live-aws-deployment)
15. [The seven design decisions worth defending](#15-the-seven-design-decisions-worth-defending)

---

## 1. What this project is

A working, end-to-end **IoT monitoring system for farm fields**, built as a
three-tier fog/edge computing pipeline.

Five kinds of field sensor (soil moisture, temperature, humidity, light,
rainfall) stream readings every couple of seconds. A **fog node sitting on the
farm** collects them, summarises each 10-second window, and decides *right
there at the edge* whether anything is wrong (soil too dry, heat stress, frost,
fungal risk, heavy rain). Only the small summaries — plus any alarms — travel to
the cloud. In the cloud they are queued, written to a database, and served to a
live web dashboard that a farm manager watches in a browser.

In one sentence: **many noisy readings in at the edge, few meaningful records
out to the cloud, one live dashboard on top.**

---

## 2. The problem we are actually solving

Think about a real farm with sensors spread across fields.

**Problem 1 — Raw sensor data is enormous and mostly boring.**
A soil probe sampling every 2 seconds produces 43,200 readings a day. Ninety-nine
percent of them say "soil moisture is 30%, still fine." Shipping every single
reading to the cloud means paying for bandwidth, ingestion, and storage to
mostly learn nothing.

**Problem 2 — Farms have bad internet.**
Rural connectivity drops. If your architecture is "sensor → cloud, directly",
then every outage is a hole in your data, and every alarm that should have fired
during the outage simply never fires.

**Problem 3 — Some decisions cannot wait for a round trip.**
"This field needs irrigation" or "frost is coming" is a decision that should be
made where the sensors are, not after a round trip to a data centre in another
country.

**Problem 4 — A human needs to see the estate at a glance.**
Not 43,200 numbers. Five signals, two fields, a clear red/green state, and a
trend line.

**This project's answer to all four:** put a small computer (the *fog node*) on
the farm. Let it absorb the raw firehose, reduce each 10-second window to one
compact summary (count/min/max/avg/latest), evaluate the alarm rules locally,
and forward only that. The cloud then only ever handles the small, already
meaningful records — and the dashboard reads from there.

---

## 3. The big idea: fog / edge computing

Three tiers, and the *reduction* between them is the whole point:

```
EDGE                    FOG                            CLOUD
(sensors)               (on-farm gateway)              (AWS)
raw readings   ──────►  buffer + aggregate + alarm  ──────►  queue → DB → dashboard
every 2-4s              one summary per 10s window            durable + global
```

- **Edge (sensors)** — dumb producers. Generate a reading, buffer it locally,
  post a batch to the fog node. If the post fails, *keep* the batch and retry.
- **Fog (gateway)** — the smart tier. Accepts batches, groups them into 10-second
  windows, reduces each window to a 5-number summary, runs the alarm rules, and
  publishes the result to a cloud queue.
- **Cloud (AWS)** — durability and reach. A queue absorbs bursts, a Lambda
  writes each summary into DynamoDB, and a dashboard API serves it to the browser.

**Concretely, what does the fog tier save us?** In one 10-second window, a soil
probe sampling every 2s hands over 5 readings. The fog node turns those 5
records into **1** record that still carries the meaningful content (the average,
the extremes, how many samples backed it, and the latest value). Multiply that
across every sensor and every field and the volume crossing the expensive,
unreliable WAN link drops by roughly 4–5× in record count — and much more in
bytes, because one aggregate replaces an entire list of timestamped readings.

And crucially: **the alarm is already decided before the data leaves the farm.**
If the cloud link is down, the fog node has still evaluated the rule.

---

## 4. Architecture at a glance

```
 6 sensor containers          fog node (FastAPI)                 AWS
┌──────────────────┐        ┌────────────────────────┐        ┌─────────────────────┐
│ soil_moisture    │        │  POST /ingest          │        │  SQS queue          │
│   field-1        │───┐    │    → buffer[(type,site)]│───────►│  fec-agri-agg       │
│ soil_moisture    │   │    │                        │  send  └──────────┬──────────┘
│   field-2        │───┤    │  every 10s: flush_once │  batch             │ event source
│ temperature      │───┼───►│    snapshot + clear    │                    ▼ mapping
│ humidity         │───┤    │    aggregate()         │        ┌─────────────────────┐
│ light_intensity  │───┤    │    evaluate() → alerts │        │ Lambda              │
│ rainfall         │───┘    │                        │        │ fec-agri-processor  │
└──────────────────┘        │  GET /health           │        └──────────┬──────────┘
   bounded random walk      └────────────────────────┘                   │ put_item
   local buffer + retry                                                  ▼
                                                            ┌─────────────────────┐
                                                            │ DynamoDB            │
                                                            │ fec-agri-readings   │
                                                            └──────────┬──────────┘
                                                                       │ query
                            browser                                    ▼
                     ┌──────────────────┐              ┌──────────────────────────┐
                     │ S3 static site   │─── fetch ───►│ Lambda: dashboard API    │
                     │ Chart.js, 2.5s   │   /api/*     │ (FastAPI + Mangum)       │
                     │ polling          │              │ behind API Gateway       │
                     └──────────────────┘              └──────────────────────────┘
```

The five moving parts you should be able to name: **sensors → fog → SQS →
Lambda → DynamoDB**, with the **dashboard** reading DynamoDB and the browser
polling the dashboard.

---

## 5. The five signals and the alarm rules

All of this lives in one small table in [fog/alerts.py](fog/alerts.py#L5-L11):

| Sensor type | Unit | Plausible range | Rule reads | Fires when | Alarm label |
|---|---|---|---|---|---|
| `soil_moisture` | % | 8 – 45 | `avg` | `< 20` | `irrigation_needed` |
| `temperature` | °C | 2 – 42 | `avg` | `> 35` | `heat_stress` |
| `temperature` | °C | 2 – 42 | `min` | `< 3` | `frost_risk` |
| `humidity` | % | 25 – 98 | `avg` | `> 90` | `fungal_risk` |
| `light_intensity` | lux | 0 – 100,000 | `avg` | `< 1000` | `low_light` |
| `rainfall` | mm | 0 – 18 | `max` | `> 10` | `heavy_rain` |

**The interesting part is the third column — which number each rule reads.** This
is the design detail to lead with when explaining the project, because it is a
genuine engineering judgement, not boilerplate:

- **Soil moisture, temperature-heat, humidity, light read the `avg`.** These are
  *sustained* conditions. One momentary dip in a soil reading is sensor noise;
  a field is only genuinely dry if it is dry across the whole window. Averaging
  is the right filter — it deliberately suppresses single-sample spikes.

- **Frost risk reads the `min`, not the avg.** A window could average a
  comfortable 8°C while briefly touching −1°C. That brief touch is exactly what
  kills a crop. Averaging would *erase* the reading that matters, so this rule
  looks at the coldest instant in the window.

- **Heavy rain reads the `max`.** Same logic in the other direction: a sudden
  downpour inside an otherwise dry window is a real flooding/runoff event.
  Averaging it away would hide it.

- **Temperature carries two independent rules** on two different fields, because
  both ends of its range are operationally meaningful — a crop can be killed by
  heat *or* by frost. `evaluate()` returns a *list*, so both can fire in the same
  window. Every other signal only needs one rule.

So the alarm layer isn't "compare number to threshold." It's **"pick the
statistic whose failure mode this alarm is actually about."** Sustained problems
are judged on the average; instantaneous problems are judged on the extreme.

---

## 6. Folder / file map — where everything lives

```
projects/01-smart-agriculture/
│
├── sensors/                     TIER 1 — the edge
│   ├── sensor.py                one process per sensor; random-walk generator,
│   │                            local buffer, batched POST with retry
│   └── Dockerfile               python:3.12-slim, stdlib only (no deps)
│
├── fog/                         TIER 2 — the fog node (the smart tier)
│   ├── app.py                   FastAPI: /ingest, /health, the 10s flush loop
│   ├── aggregation.py           reduce a window's readings → one summary
│   ├── alerts.py                the threshold rule table + evaluate()
│   ├── publisher.py             SQS client: queue lookup w/ retry, batched send
│   ├── requirements.txt         fastapi, uvicorn, boto3
│   └── Dockerfile
│
├── backend/                     TIER 3 — the cloud
│   ├── processor/
│   │   ├── handler.py           Lambda entry point (SQS-triggered) → DynamoDB
│   │   ├── process.py           one SQS message → one DynamoDB item
│   │   ├── deploy_lambda.py     one-shot LocalStack deployer (local only)
│   │   └── Dockerfile
│   └── dashboard/
│       ├── app.py               FastAPI API: /api/readings, /api/summary,
│       │                        /api/health, /api/backend-stats, /
│       ├── lambda_handler.py    Mangum wrapper so the SAME app runs on Lambda
│       ├── static/
│       │   ├── index.html       the page skeleton (5 cards + pipeline strip)
│       │   ├── dashboard.js     polling, Chart.js rendering, threshold shading
│       │   ├── style.css
│       │   ├── runtime-config.js   holds the API base URL, injected at deploy
│       │   └── vendor/chart.umd.min.js
│       └── Dockerfile
│
├── infra/
│   ├── docker-compose.yml       the whole local stack in one file
│   ├── docker-compose.aws.yml   compose file used on the EC2 fog host
│   ├── localstack/init.sh       creates the local SQS queue + DynamoDB table
│   ├── verify_pipeline.py       end-to-end proof: all 5 types reached the DB
│   ├── burst.py                 load generator (2000 msgs) to show scaling
│   └── dashboard-*.png          captured screenshots
│
├── tests/                       39 pytest tests (see section 13)
├── pytest.ini
├── requirements-dev.txt
└── readme.txt                   the graded setup/run/test document
```

---

## 7. End-to-end code walkthrough (stage by stage)

### STAGE 1 — A sensor produces and sends readings

**File:** [sensors/sensor.py](sensors/sensor.py)

Each sensor is its own container running one `main()` loop. It knows what it is
from the `SENSOR_TYPE` environment variable, and looks up its physical profile:

```python
PROFILES = {
    "soil_moisture":  {"unit": "%",   "lo": 8,  "hi": 45,     "start": 30,    "step": 1.5},
    "temperature":    {"unit": "C",   "lo": 2,  "hi": 42,     "start": 22,    "step": 0.8},
    ...
}
```

**Generating a value — a bounded random walk, not random noise**
([sensor.py:22-28](sensors/sensor.py#L22-L28)):

```python
def next_value(current, profile):
    drift = random.uniform(-profile["step"], profile["step"])
    return round(clamp(current + drift, profile["lo"], profile["hi"]), 2)
```

Each tick nudges the *previous* value by at most `step`, then clamps to the
physically plausible range. This matters: if you drew a fresh uniform random
number every tick, the "trend chart" would be meaningless static, and averaging
would be pointless. A random walk produces **correlated consecutive readings**,
so the graph looks like real weather and the min/max/avg of a window actually
means something. It still eventually explores the whole range, so alarms do fire
on their own over time.

**The loop** ([sensor.py:52-71](sensors/sensor.py#L52-L71)) does two things on
different clocks:

- Every `SAMPLE_INTERVAL` (2–4s): generate a value, append `{ts, value}` to a
  local `buffer` list.
- Every `DISPATCH_INTERVAL` (8–16s): POST the whole buffer as one batch to the
  fog node, then clear it.

```python
if time.monotonic() - last_dispatch >= dispatch_interval and buffer:
    payload = {"sensor_type": ..., "site_id": ..., "unit": ..., "readings": buffer}
    try:
        post_batch(fog_url, payload)
        buffer = []                       # only cleared on success
        last_dispatch = time.monotonic()
    except urllib.error.URLError as exc:
        print(f"{sensor_type} dispatch failed, will retry: {exc}", flush=True)
```

**Two things to notice.** First, `buffer = []` happens *only after* a successful
post — if the fog node is down, the readings stay in memory and go out with the
next attempt. That is **store-and-forward**, the answer to Problem 2 (bad rural
internet). Second, batching means one HTTP request carries 4–5 readings instead
of one request per reading: fewer connections, less overhead.

`time.monotonic()` is used rather than wall-clock time so an NTP correction or
clock change can't make the scheduling jump.

---

### STAGE 2 — The fog node receives, buffers, and (every 10s) aggregates

**File:** [fog/app.py](fog/app.py)

A FastAPI app with shared state declared up front
([app.py:59-62](fog/app.py#L59-L62)):

```python
app = FastAPI(lifespan=lifespan)
app.state.buffers = defaultdict(list)   # (sensor_type, site_id) -> [readings]
app.state.units = {}                    # sensor_type -> unit string
app.state.lock = asyncio.Lock()
```

**Ingest** ([app.py:70-77](fog/app.py#L70-L77)). Pydantic models (`Batch`,
`Reading`) validate the incoming JSON, so a malformed payload is rejected with a
422 before touching any state:

```python
@app.post("/ingest", status_code=202)
async def ingest(batch: Batch):
    key = (batch.sensor_type, batch.site_id)
    async with app.state.lock:
        app.state.buffers[key].extend(r.model_dump() for r in batch.readings)
        if batch.unit:
            app.state.units[batch.sensor_type] = batch.unit
    return {"accepted": len(batch.readings)}
```

The key is the **tuple** `(sensor_type, site_id)`. That's what keeps
`soil_moisture` on `field-1` separate from `soil_moisture` on `field-2` — two
physical probes of the same kind in different fields must never be averaged
together. `202 Accepted` (not `200 OK`) is the honest status code: the fog node
has taken custody of the readings but has *not* yet processed them.

**The flush loop** — a background task started by the `lifespan` context manager
([app.py:49-57](fog/app.py#L49-L57)) and looping forever
([app.py:94-100](fog/app.py#L94-L100)):

```python
async def flush_loop(app):
    while True:
        await asyncio.sleep(WINDOW_SECONDS)
        try:
            await flush_once(app)
        except Exception as exc:
            print(f"flush failed: {exc}", flush=True)
```

The broad `except` is deliberate: a single bad window (say, SQS is briefly
unreachable) must not kill the loop and stop all future windows.

**The single most important function in the project** —
[`flush_once`](fog/app.py#L80-L91):

```python
async def flush_once(app):
    end = utcnow()
    start = end - timedelta(seconds=WINDOW_SECONDS)
    async with app.state.lock:
        # Snapshot-then-clear under the same lock ingest() writes under, so a
        # reading arriving mid-flush either lands in this window's snapshot
        # or the next one, never both and never dropped.
        snapshot = {k: v for k, v in app.state.buffers.items() if v}
        app.state.buffers.clear()
        units = dict(app.state.units)
    messages = build_messages(snapshot, units, start.isoformat(), end.isoformat())
    await asyncio.to_thread(app.state.publisher.publish_batch, messages)
```

Three separate correctness decisions are packed into those lines:

1. **Snapshot-then-clear happens atomically, under the same lock `ingest()`
   uses.** Without that, a reading arriving *between* the snapshot and the clear
   would be silently deleted (counted in no window at all), and a reading
   arriving during a slow copy could be counted twice. Holding the lock across
   both statements makes the boundary exact: any given reading lands in exactly
   one window.

2. **The slow work happens *outside* the lock.** Aggregation and the network
   send to SQS are done after the `async with` block has exited. If they were
   inside it, the fog node would stop accepting `/ingest` posts for the whole
   duration of an AWS round trip. Buffers are locked only for the microseconds
   it takes to swap a dict.

3. **`if v` — empty keys are dropped, not zero-filled.** A sensor that sent
   nothing this window is simply *absent* from the snapshot. This is not
   cosmetic: if an idle `soil_moisture` key were zero-filled, its `avg` would be
   `0`, which is `< 20`, which would fire a **false `irrigation_needed` alarm**
   for a field that is perfectly fine. Silence must mean silence, never zero.
   (It also avoids `min()` on an empty list, which would raise.)

Also note `asyncio.to_thread(...)` around the SQS publish: `boto3` is a blocking
library, and calling it directly inside the async event loop would freeze the
whole server — including `/ingest` and `/health` — for the length of the call. It
is pushed to a worker thread instead. The same trick is used for the publisher's
construction at startup.

**Building the messages** ([app.py:36-46](fog/app.py#L36-L46)) — one message per
active key:

```python
for (sensor_type, site_id), readings in snapshot.items():
    agg = aggregate(sensor_type, site_id, units.get(sensor_type, ""),
                    readings, window_start, window_end)
    agg["alerts"] = evaluate(sensor_type, agg)
    messages.append(agg)
```

**The reduction itself** — [fog/aggregation.py](fog/aggregation.py):

```python
values = [r["value"] for r in readings]
return {
    "sensor_type": sensor_type, "site_id": site_id, "unit": unit,
    "window_start": window_start, "window_end": window_end,
    "count": len(values),
    "min": min(values),
    "max": max(values),
    "avg": round(fmean(values), 3),
    "latest": readings[-1]["value"],
}
```

**This is where the bandwidth saving physically happens** — a list of N
timestamped readings becomes one dict. And it is a *lossy but deliberate*
reduction: `count` preserves how many samples backed the numbers, `min`/`max`
preserve the extremes (which is what lets the frost and heavy-rain rules work at
all), `avg` gives the sustained level, and `latest` gives the current state for
the dashboard's headline number. Anything the alarm rules need is retained;
individual timestamps are what gets thrown away.

`latest` is `readings[-1]["value"]` — the last reading in **arrival order**,
which works because sensors dispatch batches in chronological order. That avoids
parsing and sorting every ISO timestamp string on every flush.

---

### STAGE 3 — Alarm evaluation at the edge

**File:** [fog/alerts.py](fog/alerts.py)

The rules are **data, not code** — a table of
`(field, operator, limit, label)` tuples:

```python
THRESHOLDS = {
    "soil_moisture":  [("avg", "<", 20, "irrigation_needed")],
    "temperature":    [("avg", ">", 35, "heat_stress"), ("min", "<", 3, "frost_risk")],
    "humidity":       [("avg", ">", 90, "fungal_risk")],
    "light_intensity":[("avg", "<", 1000, "low_light")],
    "rainfall":       [("max", ">", 10, "heavy_rain")],
}

def evaluate(sensor_type, agg):
    fired = []
    for field, op, limit, label in THRESHOLDS.get(sensor_type, []):
        value = agg[field]
        if (op == "<" and value < limit) or (op == ">" and value > limit):
            fired.append(label)
    return fired
```

Because it's a table, adding a signal or retuning a limit is a one-line data
change with no new branching logic. `THRESHOLDS.get(sensor_type, [])` —
with a default — means an unknown sensor type produces **no alarms** rather than
a `KeyError` that would crash the flush loop. And returning a **list** is what
lets `temperature` raise `heat_stress` and `frost_risk` in the same window.

The headline point for your explanation: **this function runs on the farm.** The
decision "this field needs irrigation" is made metres from the soil, before any
data crosses the internet. That is the definition of edge intelligence, and it's
why the alarm survives a WAN outage.

---

### STAGE 4 — Publish to the cloud queue

**File:** [fog/publisher.py](fog/publisher.py)

```python
class SqsPublisher:
    def __init__(self, endpoint_url, region, queue_name):
        self._sqs = boto3.client("sqs", endpoint_url=endpoint_url, region_name=region)
        self._queue_url = self._resolve_queue(queue_name)

    def _resolve_queue(self, queue_name, attempts=30):
        for _ in range(attempts):
            try:
                return self._sqs.get_queue_url(QueueName=queue_name)["QueueUrl"]
            except Exception:
                time.sleep(2)
        raise RuntimeError(f"queue {queue_name} never became available")
```

The queue URL is resolved **once** at startup and cached, not looked up on every
flush. The retry loop (30 attempts × 2s = up to a minute) exists because in the
local stack the fog container starts at the same time as LocalStack, so the queue
may genuinely not exist yet for the first few seconds. Rather than crash-looping
the container, it waits it out — and if the queue truly never appears, it fails
loudly with a message naming the queue.

**Batched sending, with the AWS limit respected**
([publisher.py:24-30](fog/publisher.py#L24-L30)):

```python
def publish_batch(self, messages):
    if not messages:
        return
    for start in range(0, len(messages), 10):
        chunk = messages[start:start + 10]
        entries = [{"Id": str(i), "MessageBody": json.dumps(m)} for i, m in enumerate(chunk)]
        self._sqs.send_message_batch(QueueUrl=self._queue_url, Entries=entries)
```

`send_message_batch` is **hard-capped at 10 entries per call by SQS.** With 6
sensor units today, one call suffices — but the code chunks anyway, so scaling
the farm to 30 sensor/site pairs sends 3 batch calls instead of either crashing
or silently degrading to 30 individual `send_message` calls. `if not messages:
return` avoids an invalid empty-batch API call when a window was completely
quiet. Note `Id` only has to be unique **within one call**, so restarting the
index per chunk is correct.

---

### STAGE 5 — The queue triggers the Lambda → the database

**Files:** [backend/processor/handler.py](backend/processor/handler.py),
[backend/processor/process.py](backend/processor/process.py)

Nothing polls the queue. An **event source mapping** wires SQS to the Lambda, so
AWS invokes the function when messages arrive, handing it up to 10 at a time:

```python
def lambda_handler(event, context):
    for record in event["Records"]:
        _table.put_item(Item=to_item(process(record["body"])))
    return {"processed": len(event["Records"])}
```

This is the tier that gives **elastic scaling for free**: a burst of traffic
grows the queue, and AWS runs more concurrent Lambda invocations to drain it. The
fog node never has to know or care. (`infra/burst.py` exists precisely to
demonstrate this — see section 11.)

**Shaping the record** — [process.py](backend/processor/process.py):

```python
def process(message_body):
    data = json.loads(message_body) if isinstance(message_body, str) else message_body
    site_id = data.get("site_id", "field-1")
    return {
        "sensor_type": data["sensor_type"],
        "sort_key": f"{data['window_end']}#{site_id}",
        ...
    }
```

**The `sort_key` is the subtle bit, and it's a real bug that was designed out.**
DynamoDB's primary key here is `sensor_type` (partition) + `sort_key` (range),
and that pair must be unique. Both fields on the farm produce a
`soil_moisture` aggregate for the *same* window, so if the sort key were
`window_end` alone, both items would have the identical key
`("soil_moisture", "2026-07-20T10:00:10Z")` — and DynamoDB's `put_item`
**overwrites** on key collision. Field-2's reading would silently erase
field-1's. Appending `#site_id` makes each item distinct while keeping the
timestamp as the leading, sortable part of the key. (Test:
`test_process_sort_key_disambiguates_sites_sharing_a_window`.)

Accepting either a JSON string or an already-parsed dict makes the function
trivially unit-testable without constructing fake SQS envelopes.

**The float problem** — [handler.py:16-20](backend/processor/handler.py#L16-L20):

```python
def to_item(record):
    # DynamoDB's resource-level Table API rejects native Python float
    return json.loads(json.dumps(record), parse_float=Decimal)
```

DynamoDB has no float type — it stores exact decimals, and boto3's Table API
raises on a Python `float`. Rather than hand-walking a nested dict converting
each number, this round-trips the record through JSON with
`parse_float=Decimal`, which converts **every** float at any depth in one line.
Neat, and it can't miss a field when the schema changes.

---

### STAGE 6 — The dashboard API

**File:** [backend/dashboard/app.py](backend/dashboard/app.py)

Four JSON endpoints plus the page itself.

**Lazy client initialisation** ([app.py:37-55](backend/dashboard/app.py#L37-L55)):

```python
_table = None

def table():
    global _table
    if _table is None:
        _table = boto3.resource("dynamodb", endpoint_url=ENDPOINT, region_name=REGION).Table(TABLE_NAME)
    return _table
```

Clients are built on first use, not at import time. This matters twice: unit
tests can import `app.py` without AWS credentials existing, and on Lambda the
module imports cleanly even before the environment is fully wired.

**`GET /api/readings?sensor_type=…&limit=60`** — the chart data
([app.py:68-81](backend/dashboard/app.py#L68-L81)):

```python
resp = table().query(
    KeyConditionExpression=Key("sensor_type").eq(sensor_type),
    ScanIndexForward=False,     # newest first
    Limit=limit,
)
items = [unwrap(i) for i in resp.get("Items", [])]
items.reverse()                 # back to oldest-first for the chart
```

A **`query`**, not a `scan` — it reads only the one partition for that sensor
type, which is the efficient DynamoDB access pattern (and the reason
`sensor_type` was chosen as the partition key). `ScanIndexForward=False` gets the
*newest* 60 (you can't ask for "the last N" any other way), then `reverse()`
puts them back in chronological order for plotting. `unwrap()` recursively turns
the `Decimal`s back into floats so the JSON response is clean.

**`GET /api/summary`** — the current state of the estate
([app.py:84-106](backend/dashboard/app.py#L84-L106)):

```python
recent = latest_readings(sensor_type, 20)
by_site = {}
for item in recent:
    by_site[item["site_id"]] = item      # last write wins = newest per site
```

Because `recent` is oldest-first, repeatedly assigning into `by_site` leaves the
**newest item per site** — a one-line "latest per group" without sorting. It
pulls 20 rather than 1 because 20 recent rows are enough to be sure every site
appears at least once even when sites report on offset schedules.

**`GET /api/health`** — the four status pills
([app.py:112-153](backend/dashboard/app.py#L112-L153)). Each tier is probed
independently, and every probe is individually wrapped in `try/except` so one
dead dependency reports `false` instead of failing the whole endpoint:

- `fog` — HTTP GET the fog node's `/health`
- `queue` — can we resolve the queue URL and read its attributes?
- `lambda` — is the processor function's `State == "Active"`?
- `pipeline` — **the real end-to-end check.** Find the freshest `window_end`
  across all five sensor types and assert it is younger than 30 seconds:

```python
pipeline_ok = freshest_age is not None and freshest_age <= PIPELINE_FRESH_SECONDS
```

That last one is the honest one. The first three say "the parts exist"; only
`pipeline` says "data is actually flowing all the way through, right now."
Everything could be `Active` and reachable while the pipeline is silently
broken — this catches that.

**`GET /api/backend-stats`** — queue depth and stored record count, and it
contains a genuine pitfall that was handled
([app.py:156-168](backend/dashboard/app.py#L156-L168)):

```python
def _count_scan_pages():
    """A single Scan only reads the ~1MB page DynamoDB returns per call; a
    table larger than that silently undercounts unless every subsequent page
    is scanned too."""
    kwargs = {"Select": "COUNT"}
    while True:
        page = table().scan(**kwargs)
        yield page["Count"]
        cursor = page.get("LastEvaluatedKey")
        if not cursor:
            return
        kwargs["ExclusiveStartKey"] = cursor
```

A naive `table().scan(Select="COUNT")["Count"]` looks correct and *is* correct
while the table is small — then quietly starts under-reporting once the table
exceeds DynamoDB's ~1MB-per-call page limit. Following `LastEvaluatedKey` until
it's absent is the only correct way to count. `Select="COUNT"` also means
DynamoDB returns just counts, not the item bodies. (Two tests cover this,
including the multi-page case.)

---

### The whole order, condensed

1. `sensor.py` generates a value every 2–4s → local buffer.
2. Every 8–16s it POSTs the batch to `fog:8000/ingest`; keeps it on failure.
3. `ingest()` appends into `buffers[(sensor_type, site_id)]` under a lock.
4. Every 10s `flush_once()` snapshots-and-clears the buffers atomically.
5. `aggregate()` reduces each key's readings to count/min/max/avg/latest.
6. `evaluate()` attaches the alarm labels that fired.
7. `publish_batch()` sends the aggregates to SQS, chunked at 10.
8. SQS triggers `lambda_handler`, up to 10 messages per invocation.
9. `process()` shapes each message; `to_item()` floats → `Decimal`.
10. `put_item()` writes it to DynamoDB under `sensor_type` + `window_end#site_id`.
11. The browser polls `/api/summary`, `/api/health`, `/api/backend-stats`, and
    `/api/readings` for each of the 5 types, every 2.5s.
12. `dashboard.js` redraws the chips, pills, pipeline strip, and 5 charts.

---

## 8. The data model (messages + database keys)

**What the sensor POSTs to the fog node:**

```json
{
  "sensor_type": "soil_moisture",
  "site_id": "field-1",
  "unit": "%",
  "readings": [
    {"ts": "2026-07-20T10:00:02Z", "value": 30.4},
    {"ts": "2026-07-20T10:00:04Z", "value": 29.1},
    {"ts": "2026-07-20T10:00:06Z", "value": 28.7}
  ]
}
```

**What the fog node publishes to SQS** — note the list of readings is gone,
replaced by five statistics plus the decision:

```json
{
  "sensor_type": "soil_moisture",
  "site_id": "field-1",
  "unit": "%",
  "window_start": "2026-07-20T10:00:00+00:00",
  "window_end":   "2026-07-20T10:00:10+00:00",
  "count": 5,
  "min": 18.2,
  "max": 19.9,
  "avg": 19.104,
  "latest": 18.6,
  "alerts": ["irrigation_needed"]
}
```

**What lands in DynamoDB** — the same fields, plus the composite key:

| Attribute | Role |
|---|---|
| `sensor_type` | **partition key** — one partition per signal, so a chart query touches only that partition |
| `sort_key` | **range key**, `"{window_end}#{site_id}"` — timestamp-leading so ranges sort chronologically, site-suffixed so two fields sharing a window can't collide |
| `window_start`, `window_end` | window bounds (also kept as plain attributes for reading) |
| `site_id`, `unit` | which field, what units |
| `count`, `min`, `max`, `avg`, `latest` | the aggregate |
| `alerts` | list of labels that fired, e.g. `["heat_stress"]` |

---

## 9. The dashboard front-end

**Files:** [static/index.html](backend/dashboard/static/index.html),
[static/dashboard.js](backend/dashboard/static/dashboard.js)

Plain HTML/CSS/JS plus a **vendored** Chart.js
(`static/vendor/chart.umd.min.js` — committed locally, not loaded from a CDN,
so the page works with no third-party dependency at run time).

The page has six regions: a fleet-overview stat row, four health pills, a
**pipeline strip** that literally draws `Sensors → Fog Node → SQS Queue →
Lambda → DynamoDB → Dashboard` with a live value under each stage, an
active-alerts banner, per-sensor "chips" showing the latest value per field, and
a 5-card grid of trend charts each with a detail table.

**The polling loop** ([dashboard.js:266-286](backend/dashboard/static/dashboard.js#L266-L286)):

```javascript
const [summary, health, backend] = await Promise.all([
  fetch(`${API_BASE}/api/summary`).then((r) => r.json()),
  fetch(`${API_BASE}/api/health`).then((r) => r.json()),
  fetch(`${API_BASE}/api/backend-stats`).then((r) => r.json()),
]);
...
setInterval(tick, 2500);
```

Three requests fire **concurrently** via `Promise.all`, so the refresh takes as
long as the slowest one rather than the sum. The whole `tick()` is wrapped in a
`try/catch` that deliberately does nothing — during startup the backend may not
be ready, and the correct behaviour is to let the next tick retry rather than
spew console errors.

**Threshold shading — the nicest UI touch**
([dashboard.js:63-72](backend/dashboard/static/dashboard.js#L63-L72)):

```javascript
function thresholdDatasets(sensor, labelLength) {
  return RULES[sensor].map((rule) => ({
    data: Array(labelLength).fill(rule.limit),
    backgroundColor: "#ff5c401a",
    fill: rule.op === "<" ? "start" : "end",
  }));
}
```

Each chart draws a flat line at the rule's limit and shades the **danger side** of
it — downward (`fill: "start"`) for a `<` rule like low soil moisture, upward
(`fill: "end"`) for a `>` rule like heat stress. So you can see whether a reading
is in trouble without reading any legend text. Each site also gets a **min/max
band** (two invisible-bordered datasets filled between, via `fill: "-1"`) with
the average drawn as a solid line on top — so one chart shows both the trend and
the spread within each window.

**One honest caveat, visible in the code
([dashboard.js:15-28](backend/dashboard/static/dashboard.js#L15-L28)):** the
`RULES` object in the browser is a hand-maintained mirror of
`fog/alerts.py`'s `THRESHOLDS`. The comment says so explicitly. The fog node and
the dashboard are independently deployable services with no shared runtime, so
the browser can't import the Python table — but it does mean retuning a
threshold requires editing two files. Worth naming as a known trade-off rather
than pretending it isn't there.

**Staleness** — a site whose last window is more than 30s old gets a `stale`
CSS class on its detail row, so a dead sensor visibly greys out instead of
showing a confidently wrong last-known value forever.

---

## 10. Local vs real AWS — the one-variable switch

The same code runs locally and in AWS, and the difference is **one environment
variable**: `AWS_ENDPOINT_URL`.

```python
ENDPOINT = os.getenv("AWS_ENDPOINT_URL")     # None in real AWS
boto3.client("sqs", endpoint_url=ENDPOINT, region_name=REGION)
```

- **Set** to `http://localstack:4566` → boto3 talks to LocalStack in Docker.
- **Unset** (`None`) → boto3 talks to real AWS.

Passing `endpoint_url=None` is exactly the same as not passing it at all, so
there is no `if local: ... else: ...` branch anywhere in the codebase. The local
stack is therefore a genuine rehearsal of the cloud path — real SQS semantics,
real DynamoDB key constraints, a real Lambda with a real event source mapping —
not a mock.

The second switch is the front-end's API base
([static/runtime-config.js](backend/dashboard/static/runtime-config.js)):

```javascript
window.RUNTIME_CONFIG = { apiBase: "__API_BASE__" };
```

Locally, FastAPI serves both the API and the static files from one origin, so the
placeholder is left alone and `API_BASE` resolves to `""` (relative URLs). At
deploy time Terraform rewrites `__API_BASE__` to the real API Gateway URL as the
files are pushed to S3, because there the page is served from S3 while the API
lives behind API Gateway — two different origins. That is also why `app.py`
enables **CORS for GET** only.

And `lambda_handler.py` is the third piece of the same idea:

```python
from mangum import Mangum
from app import app
handler = Mangum(app)
```

Mangum translates API Gateway events into ASGI calls, so **every route in
`app.py` runs unchanged** whether it's reached through `uvicorn` locally or
API Gateway in AWS. No parallel routing table to keep in sync.

---

## 11. How to set up and run it

### Prerequisites
- Docker + Docker Compose
- Python 3.12+ and pip (for the tests)
- AWS CLI + Terraform (only for the AWS deployment)

### Run the whole system — one command

```bash
cd projects/01-smart-agriculture
docker compose -f infra/docker-compose.yml up --build
```

That single command starts **ten containers**: LocalStack, the fog node, six
sensors, the one-shot Lambda deployer, and the dashboard.

The startup order is handled by the code, not by fragile `depends_on` waits:
`init.sh` creates the queue and table as soon as LocalStack is ready;
`deploy_lambda.py` retries until SQS and Lambda respond, then zips
`handler.py` + `process.py`, registers the function, and creates the event source
mapping; the fog node's `_resolve_queue` retries until the queue exists.

### Open it

- Dashboard: **http://localhost:8080**
- LocalStack: http://localhost:4566

Give it ~20–30 seconds — the first window has to close and traverse the whole
pipeline before charts appear.

### Prove it works end to end

```bash
python infra/verify_pipeline.py
```

Polls DynamoDB until all five sensor types have at least one record, then prints
`PASSED` (or `FAILED` with the missing types and exit code 1). This is the
one-command proof that every tier is really connected.

### Demonstrate elastic scaling

```bash
python infra/burst.py --messages 2000 --workers 32
```

Fires 2,000 synthetic aggregates at the queue from 32 threads, prints the
throughput and the resulting queue depth — you then watch the queue drain on the
dashboard's pipeline strip as Lambda scales out. Note it uses deliberately
**synthetic** sensor types (`loadtest_a` … `loadtest_e`) so load-test traffic
never pollutes the DynamoDB partitions the live dashboard reads from.

### Stop

```bash
docker compose -f infra/docker-compose.yml down -v
```

---

## 12. Configuration reference

Everything is environment-driven, with sane defaults — no hard-coded endpoints.

| Variable | Used by | Default | Meaning |
|---|---|---|---|
| `SENSOR_TYPE` | sensors | *required* | one of the five signals |
| `SITE_ID` | sensors | `field-1` | which field this unit is in |
| `SAMPLE_INTERVAL` | sensors | `2` | seconds between readings |
| `DISPATCH_INTERVAL` | sensors | `10` | seconds between POSTs to fog |
| `FOG_URL` | sensors | `http://fog:8000/ingest` | fog ingest endpoint |
| `WINDOW_SECONDS` | fog | `10` | aggregation window length |
| `SQS_QUEUE_NAME` | fog, processor, dashboard | `fec-sensor-agg` | queue name |
| `TABLE_NAME` | processor, dashboard | `fec-readings` | DynamoDB table |
| `LAMBDA_FUNCTION_NAME` | dashboard | `fec-processor` | function the health check inspects |
| `FOG_HEALTH_URL` | dashboard | `http://fog:8000/health` | fog health probe target |
| `AWS_ENDPOINT_URL` | all AWS-touching code | *unset* | **the local/real switch** |
| `AWS_REGION` | all AWS-touching code | `eu-west-1` | region for boto3 clients |
| `VERIFY_TIMEOUT` | verify_pipeline | `90` | seconds to wait for data |

---

## 13. Tests

**39 tests**, run with `pytest` from the project root (`pytest.ini` sets
`testpaths = tests`):

```bash
pip install -r requirements-dev.txt
pytest
```

| File | # | What it locks down |
|---|---|---|
| `test_sensor.py` | 4 | `clamp` bounds; the random walk stays inside the profile range and moves by at most `step`; all five types have profiles |
| `test_aggregation.py` | 3 | count/min/max/avg maths; metadata carried through; `latest` is the last reading |
| `test_alerts.py` | 5 | low moisture fires; healthy moisture is **silent**; temperature raises **two** alerts at once; heavy rain uses `max` not `avg`; unknown sensor → no rules |
| `test_publisher.py` | 6 | queue resolves immediately / retries then succeeds / gives up after all attempts; batch sends in one call with unique Ids; **chunks 23 messages into 10+10+3**; empty window sends nothing |
| `test_fog_endpoint.py` | 3 | `/ingest` returns 202 and buffers under the right key; `build_messages` aggregates *and* attaches alerts; `/health` |
| `test_process.py` | 4 | accepts a JSON string or a dict; defaults missing optionals; **`sort_key` disambiguates two sites sharing a window** |
| `test_handler.py` | 2 | writes one item per record; handles a multi-record batch |
| `test_dashboard.py` | 8 | readings route; summary takes the newest per site and separates sites; health all-ok when fresh and all-down when unreachable; backend stats' queue depth, **multi-page scan summing**, and `None` on scan failure |
| `test_dashboard_static_layout.py` | 4 | viewport meta present; all five sensors have a card; sections wrap instead of overflowing; grid column floor can't exceed a 320px viewport |

Two things worth noticing about *how* it's tested. First, no test needs AWS or
Docker — `tests/conftest.py` loads the tier modules by file path, and
`monkeypatch` swaps in fakes (e.g. `FakeSqsClient`) for boto3, so the suite is
fast and hermetic. Second, several tests exist specifically to pin down the
non-obvious decisions from section 15: the 10-entry SQS chunking, the sort-key
collision, the multi-page scan, and "healthy input must produce **no** alarm"
(a silence test — easy to forget, and the thing that catches an inverted
comparison).

That last file is unusual and worth a mention: it parses the CSS to assert the
layout can't overflow at a 320px viewport, i.e. a **responsive-design
regression test** rather than a logic test.

---

## 14. The live AWS deployment

Deployed with the repo's shared Terraform module (`terraform/`, module
`modules/fec-stack`) using `deployments/fec-agri.tfvars` and the prefix
`fec-agri` — 24 resources in one apply, no manual console clicking.

| What | Resource |
|---|---|
| Account | `<aws-account-id>` (AWS Academy Learner Lab, `us-east-1`) |
| Queue | SQS `fec-agri-agg` |
| Table | DynamoDB `fec-agri-readings` |
| Ingest Lambda | `fec-agri-processor` (python3.12, SQS-triggered) |
| API Lambda | `fec-agri-dashboard-api` (python3.12, FastAPI via Mangum) |
| API Gateway | REST API `el1zzcspfj` |
| Fog host | EC2 `<ec2-instance-id>` in `us-east-1a`, running fog + sensors via `docker-compose.aws.yml` |
| Static IP | Elastic IP `<elastic-ip>` |
| Frontend | S3 `smart-agriculture-field-monitor` (public read) |
| Staging | S3 `fec-agri-deploy-<aws-account-id>` |

**Live URLs**
- Dashboard: https://smart-agriculture-field-monitor.s3.us-east-1.amazonaws.com/index.html
- API: https://el1zzcspfj.execute-api.us-east-1.amazonaws.com/prod

Verified live in a browser on 2026-07-20: all four health pills green, full
pipeline strip populated, live readings across all five signals on two fields,
and the trend charts drawing real series with their threshold bands.

Note the shape of it: the **dashboard and its API are fully serverless** (S3 +
Lambda + API Gateway) and keep working even if the EC2 fog host is stopped — only
`/api/health`'s `fog` pill and *fresh* data depend on the farm-side host being
up. That's the architecture doing its job: the tiers fail independently.

**One deployment gotcha worth telling your friend about**, visible in
`fec-agri.tfvars`'s `dashboard_build_command`:

```
pip install -r requirements.txt -t build --platform manylinux2014_x86_64 \
    --python-version 3.12 --only-binary=:all:
```

FastAPI depends on `pydantic_core`, which is a **compiled C extension**. Building
the Lambda zip on a Mac produces a `darwin` binary that cannot possibly import on
Lambda's Linux runtime — the function fails at import with an opaque error that
looks like a code bug but is really an architecture mismatch. Forcing pip to
download the `manylinux2014_x86_64` wheels fixes it. (The AZ pin to `us-east-1a`
in the same file is a smaller one: some default subnets land in `us-east-1e`,
which doesn't offer `t3.small`.)

---

## 15. The seven design decisions worth defending

If your friend asks "what's actually clever here?", these are the answers — each
one is a place where the obvious implementation is subtly wrong.

1. **Which statistic each alarm reads.** Sustained problems (dry soil, heat,
   fungal humidity, low light) are judged on the window **average**, which
   filters out sensor noise. Instantaneous problems are judged on the
   **extreme** — frost on the `min`, heavy rain on the `max` — because averaging
   would erase the very reading that matters. A window averaging 8°C that
   touched −1°C has a frost problem the average cannot see.

2. **Snapshot-then-clear under the ingest lock.** `flush_once` copies and clears
   the buffers atomically under the same `asyncio.Lock` that `ingest()` writes
   under, so every reading lands in exactly one window — never double-counted,
   never dropped. The expensive work (aggregating, the SQS round trip) is
   deliberately done *outside* the lock, so ingest is never blocked on the
   network.

3. **Empty keys are absent, not zero-filled.** A silent sensor is simply missing
   from the window. Zero-filling it would give `soil_moisture` an `avg` of 0,
   which is `< 20`, which would fire a **false irrigation alarm** for a healthy
   field. Silence must never be reported as zero.

4. **`sort_key = window_end#site_id`.** Two fields produce a `soil_moisture`
   aggregate for the same window; with `window_end` alone as the range key, both
   items share a primary key and DynamoDB's `put_item` would let the second
   **silently overwrite** the first. The site suffix keeps them distinct while
   keeping the timestamp leading and sortable.

5. **Store-and-forward at the edge.** The sensor clears its buffer *only* after
   a successful POST, and the fog node's `flush_loop` catches every exception so
   one failed window can't kill all future windows. A network blip costs you
   latency, not data.

6. **Batching and paging done to the real API limits.** SQS caps
   `send_message_batch` at 10 entries, so `publish_batch` chunks; DynamoDB caps
   a `Scan` at ~1MB per page, so `_count_scan_pages` follows
   `LastEvaluatedKey`. Both are the kind of thing that works fine at demo scale
   and silently breaks in production — and both have tests.

7. **`AWS_ENDPOINT_URL` as the only local/cloud switch.** No `if local:`
   branches anywhere. `endpoint_url=None` *is* real AWS, so the LocalStack run is
   a true rehearsal of the deployed path — and Mangum lets the identical FastAPI
   app serve both `uvicorn` and API Gateway with no duplicated routing.

**The one honest weakness** to mention before someone finds it: the browser's
`RULES` table in `dashboard.js` is a hand-maintained mirror of
`fog/alerts.py`'s `THRESHOLDS`. Fog and dashboard are independently deployable
services with no shared runtime, so the duplication is a deliberate trade-off —
but retuning a threshold does mean editing two files, and the code says so in a
comment rather than hiding it.
