# Docker Prometheus Grafana Monitoring Stack 📊

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/docker-24.0.0-blue.svg)](https://www.docker.com/)
[![Prometheus](https://img.shields.io/badge/prometheus-2.45.0-orange.svg)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/grafana-10.0.0-red.svg)](https://grafana.com/)

##  Project Overview

This project demonstrates a complete infrastructure monitoring solution using containerized tools. It sets up Prometheus for metrics collection, Grafana for visualization, and Node Exporter for system metrics - all orchestrated with Docker Compose.


##  The Monitoring Problem It Solves

**The Challenge**: 
- How do you know when your server is running out of disk space?
- How can you detect high CPU usage before it causes outages?
- How do you track system performance over time?
- How can you visualize metrics in a meaningful way?

**The Solution**:
This monitoring stack provides:
-  Real-time system metrics collection
-  Historical data storage for trend analysis
-  Beautiful, customizable dashboards
-  Single command deployment
-  Containerized - runs anywhere Docker is installed

##  Technologies Used

| Component | Purpose | Port |
|-----------|---------|------|
| **Prometheus** | Metrics collection and storage | 9090 |
| **Grafana** | Data visualization and dashboards | 3000 |
| **Node Exporter** | System metrics exporter | 9100 |
| **Docker Compose** | Container orchestration | - |

