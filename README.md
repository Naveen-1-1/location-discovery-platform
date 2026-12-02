# Location Discovery Platform

[![CI](https://github.com/Naveen-1-1/location-discovery-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Naveen-1-1/location-discovery-platform/actions/workflows/ci.yml)

A concurrent location-discovery platform that ranks places by travel time, load-tested on AWS at 1M+ requests while
autoscaling 5× at a 4 ms median.

<!-- screenshot: added once taken
<p align="center">
  <img src="assets/screenshot.jpg" width="760" alt="Map of Cambridge with nearby places ranked by travel time">
</p>
<p align="center"><sub>Running locally: places near Harvard Square ranked by walking time, with live bike counts.</sub></p>
-->

## Results

| What | Result | Source |
|---|---|---|
| Soak test | **1,125,001 requests in 30 min, 99.8% answered** (the rest shed with a 503) | [soak script](load/k6/L13-soak.js) |
| Latency | **4 ms median, 333 ms p99** | [soak script](load/k6/L13-soak.js) |
| Autoscaling | **search service 2 → 10 copies (5×)**, routing engine 2 → 6 | [autoscaling](infra/aws/autoscaling.tf) |
| Travel times | **99.99% of searches**, the rest fell back to distance instead of failing | [test](services/api/src/test/java/io/github/naveen11/placemap/api/places/NearbyServiceTest.java) |
| Ceiling | **900 requests/s** with 5,000 live map viewers | [ramp driver](infra/aws/loadgen/drive.py) |

Services ran on ECS Fargate behind an Application Load Balancer; traffic came from k6 on an EC2 machine in the same
region. Address search and the bike feed were stand-ins.

## Why

Map apps sort "nearby" by straight-line distance, which is wrong whenever a river or highway is in the way. Real
travel times are costly to compute for every result, so the hard part is keeping them fast under heavy load.

## How it works

```mermaid
flowchart LR
  Web[React map] --> API[api] --> DB[(PostGIS)]
  API --> Routing[Valhalla routing]
  Ingest[ingest] --> DB
  Feeds[Bike and train feeds] --> Live[live-hub] --> Web
```

- **Shared lookups:** identical searches in flight share one database and routing call.
- **Deadlines with a fallback:** every request has a time limit; if routing is slow or down, results come back in
  distance order instead of failing.
- **Load shedding:** when the database is saturated, requests get a 503 with a retry time, and each client is rate
  limited.
- **Live updates:** bike and train changes stream to every open map over Server-Sent Events; clients that fall
  behind are dropped.

## Stack

Java 25 · Spring Boot 4 · PostGIS · React · Terraform · Docker · k6

**AWS (load test):** ECS on Fargate · EC2 · Application Load Balancer · Application Auto Scaling · VPC (private
subnets, VPC endpoints) · IAM · ECR · S3 · Cloud Map · CloudWatch · Systems Manager

## Run it

```bash
tools/dev.sh api    # start the api (needs .env: copy .env.example)
tools/dev.sh web    # open http://localhost:5173
```

`tools/dev.sh` with no arguments lists everything else.

## License

Code: [MIT](LICENSE). Place data: ODbL 1.0, see [data/licences](data/licences).
