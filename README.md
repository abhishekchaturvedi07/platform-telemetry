# 👁️ Enterprise Observability Stack

> Centralized telemetry, monitoring, and alerting infrastructure for the Enterprise Engineering Platform.

![Architecture: Docker](https://img.shields.io/badge/Architecture-Docker_Compose-blue)
![Stack: Prometheus](https://img.shields.io/badge/Metrics-Prometheus-E6522C)
![Stack: Grafana](https://img.shields.io/badge/Dashboards-Grafana-F46800)

## 📖 Overview

The `enterprise-observability-stack` is a standalone infrastructure repository. It decouples our monitoring layer from our application logic, allowing the Platform Engineering team to manage metrics, logs, and traces independently.

Currently, this stack scrapes metrics from our Python AI microservices, Next.js gateways, and RabbitMQ event mesh to provide real-time visibility into AI inference latency and system health.

## 🏗️ Architecture

- **Prometheus (Port 9090):** The time-series database and scraping engine. Configured to pull metrics from the application microservices every 5 seconds.
- **Grafana (Port 3001):** The visualization layer. Pre-configured to connect to Prometheus and display custom dashboards for AI model performance and API traffic.

## 📂 Directory Structure

```text
enterprise-observability-stack/
├── docker-compose.yml       # The infrastructure deployment file
├── prometheus/
│   └── prometheus.yml       # Scrape configs and target definitions
├── grafana/
│   ├── provisioning/        # (Optional) Auto-load dashboards on boot
│   └── dashboards/          # JSON exports of our custom dashboards
└── README.md
```
