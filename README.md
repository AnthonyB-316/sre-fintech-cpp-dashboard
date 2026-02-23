# Fintech Metrics Simulator

C++ REST API that simulates trading system metrics for testing monitoring dashboards.

## What it does

Exposes `/metrics` and `/prom_metrics` endpoints with randomized latency (50-100ms) and volume (100-300 trades/sec). Useful for testing Prometheus/Grafana setups without a real trading system.

## Build

```bash
# needs crow and nlohmann/json
mkdir build && cd build
cmake .. && make
./metrics_server
```

Runs on port 8080.

## Endpoints

- `GET /metrics` - JSON with latency and volume
- `GET /prom_metrics` - Prometheus text format

## Stack

C++, Crow framework, nlohmann/json
