# Prometheus

Prometheus scrapes metrics from the services in this stack.

## What it scrapes

- `service-a:9101/metrics` (Go gRPC service + outbox worker metrics)
- `service-b:3000/metrics` (Node.js HTTP/Kafka consumer metrics)
- `prometheus:9090/metrics` (Prometheus itself)

Configuration is in `prometheus.yml`.

## Run

From `Docker-Compose/`:

```bash
docker compose up --build -d
```

Then open:

- Prometheus UI: http://localhost:9090
- Service-A metrics: http://localhost:9101/metrics
- Service-B metrics: http://localhost:3000/metrics

## Example queries

- `service_b_running_total`
- `sum(rate(service_b_http_requests_total[5m])) by (method, path, status)`
- `sum(rate(service_a_grpc_requests_total[5m])) by (method, code)`
- `increase(service_a_outbox_published_total[5m])`
- `increase(service_a_outbox_failed_total[5m])`
- `sum(increase(service_b_kafka_messages_total[5m])) by (result)`