# Server monitoring with Prometheus and Grafana

A practice project. Node Exporter reads metrics from a Linux server, Prometheus collects them every 15 seconds, and Grafana shows CPU metrics on a dashboard. All three run in Docker.

**Flow:** Linux server → Node Exporter → Prometheus → Grafana

## How to run

You need Docker with Docker Compose.

```bash
git clone https://github.com/koppulasharath/monitoring-prometheus-grafana.git
cd monitoring-prometheus-grafana
docker compose up -d
```

| Service | Address |
|---|---|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Node Exporter | http://localhost:9100/metrics |

On a cloud server, allow these ports from your own IP address only.

## Set up the dashboard

1. Open Grafana, sign in with `admin` / `admin` and set a new password.
2. Add a Prometheus data source with the address `http://prometheus:9090`.
3. Create a dashboard, add a panel and use this query for CPU usage in percent:

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

## Screenshots from my run on AWS EC2

**CPU metrics in Grafana**

![Grafana CPU panel](./screenshots/grafana-dashboard.png)

**Prometheus target is up**

![Prometheus target health page](./screenshots/prometheus-targets-up.png)

**Three containers running**

![docker ps output](./screenshots/docker-containers-running.png)

The AWS server was removed after testing, so there is no live demo.

## Full report

[Open the project report (PDF)](./Monitoring-Report.pdf)

## What I learned

- How Prometheus collects metrics from an exporter
- Connecting Grafana to Prometheus and building a CPU panel
- Running a group of containers with Docker Compose

## Next improvements

- Add memory and disk panels
- Add alerts with Alertmanager
