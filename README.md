# Location Discovery Platform

Find places around Boston (food, groceries, pharmacies, parks, transit, EV charging and more) ranked by **real
travel time**, not straight-line distance, with live bike and train availability on the map.

Load-tested on AWS: **1.1M requests in 30 minutes**, autoscaling the search service **5×**, at a **4 ms median**.

## Results
From a load test on a temporary, autoscaled AWS environment (ECS on Fargate, built with Terraform):

| | |
|---|---|
| **Soak test** | 1,125,001 requests at 625/s for 30 minutes, 99.8% answered (the rest shed on purpose with a 503) |
| **Latency** | 4 ms median, 333 ms p99 |
| **Autoscaling** | search service 2 → 10 copies, routing engine 2 → 6, then back down when the load stopped |
| **Travel times** | 99.99% of searches got real travel times; the rest fell back to distance instead of failing |
| **Ceiling** | 900 requests/s sustained, with 5,000 live map viewers on a single server |

## How it works
```mermaid
flowchart LR
    Web[React map] --> API[api<br/>search and directions]
    Web --> Live[live-hub<br/>live updates]
    API --> DB[(PostGIS)]
    API --> Routing[Valhalla<br/>routing engine]
    Ingest[ingest<br/>data imports] --> DB
    Feeds[Bluebikes and<br/>MBTA feeds] --> Live
```

- **api:** finds nearby places and ranks them by travel time. Also does name and address search, directions, and
  "where can I get to in 15 minutes".
- **ingest:** imports 19 sources (OpenStreetMap, Overture Maps, city and federal open data) and merges records that
  describe the same place.
- **live-hub:** streams live bike and train updates to every open map over Server-Sent Events.

## Engineering highlights
- **Fast search under load:** identical searches share one in-flight lookup, every request has a deadline, and when
  the routing engine is slow or down the answer degrades to distance instead of failing.
- **Autoscaled cloud environment:** private networking, least-privilege IAM, and autoscaling on CPU and requests per
  copy, all in Terraform. Services scale to zero on their own when a test ends.
- **Proven, not assumed:** load, spike and soak tests with k6, `kill -9` crash tests on the importer, and injected
  failures (slow database, killed routing engine), wired into GitHub Actions.

## Tech stack
- **Backend:** Java 25, Spring Boot 4, Spring Batch, Resilience4j, virtual threads
- **Data:** PostgreSQL + PostGIS, H3, DuckDB, Valhalla, OpenStreetMap, Overture Maps
- **Frontend:** TypeScript, React, MapLibre GL
- **Infra and testing:** AWS (ECS Fargate, ALB, autoscaling, IAM, VPC), Terraform, Docker, GitHub Actions, k6,
  OpenTelemetry, Prometheus, Grafana, Testcontainers, JCStress

<details>
<summary><b>Run it locally</b></summary>

Needs JDK 25, Node, and Docker. Copy `.env.example` to `.env` and fill in the database (Neon) and routing
(openrouteservice) keys.

```bash
tools/dev.sh migrate && tools/dev.sh tiles   # database tables and the map file
tools/dev.sh ingest-once overture_places     # import places (more sources: data/sources.yaml)
tools/dev.sh api                             # http://localhost:8080
tools/dev.sh web                             # http://localhost:5173  ← open this
./mvnw verify                                # tests
```

Every command, including the load tests (`tools/dev.sh load`), is listed at the top of `tools/dev.sh`. The AWS
environment is in `infra/aws/` (`up.sh`, `run.sh`, `down.sh`).
</details>

## Licence
Code: MIT ([LICENSE](LICENSE)). Place data: ODbL 1.0, with attribution to OpenStreetMap contributors, Overture Maps
Foundation and each official source (see [data/licences](data/licences)).
