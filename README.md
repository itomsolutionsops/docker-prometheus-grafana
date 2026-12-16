# Docker & Host Monitoring Stack (Prometheus + Grafana + Node Exporter + cAdvisor)

A production-ready observability stack for Docker hosts using **Prometheus**, **Grafana**, **Node Exporter**, and **cAdvisor**, preconfigured with automatic datasource and dashboard provisioning and **Traefik v3** HTTPS routing.

## Architecture
- **Prometheus:** Scrapes host metrics (`node-exporter:9100`), container metrics (`cadvisor:8080`), and self-metrics (`localhost:9090`) every 15 seconds.
- **Node Exporter:** Collects Linux host CPU, memory, disk, and network metrics.
- **cAdvisor:** Monitors per-container CPU, memory working set, filesystem, and network usage.
- **Grafana:** Starts with the `Prometheus` datasource and the **Docker & Host Overview** dashboard preloaded via `grafana/provisioning/`, exposed over HTTPS via the external `proxy` network and Traefik v3 labels.

## Quick Start
1. Ensure the external `proxy` Docker network exists (created by your Traefik stack or manually):
   ```bash
   docker network create proxy || true
   ```
2. Clone this repository:
   ```bash
   git clone https://github.com/itomsolutionsops/docker-prometheus-grafana.git && cd docker-prometheus-grafana
   ```
3. Copy `.env.example` to `.env` and set your domain and admin password:
   ```bash
   cp .env.example .env && nano .env
   ```
4. Validate and launch the stack:
   ```bash
   docker compose config -q && docker compose up -d
   ```

## Verify
- Check running containers: `docker compose ps`
- Inspect Prometheus targets: `docker exec prometheus wget -qO- http://localhost:9090/api/v1/targets`
- Open Grafana at `https://$GRAFANA_DOMAIN` and view **Infrastructure → Docker & Host Overview**.
