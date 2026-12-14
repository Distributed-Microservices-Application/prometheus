# Prometheus

Prometheus config for scraping the stack.

- Scrapes: `service-a:9101/metrics`, `service-b:3000/metrics`, `prometheus:9090/metrics`
- Config: `prometheus.yml`

Run via `../Docker-Compose` and open http://localhost:9090.
