# AWS EC2 Monitoring Using Prometheus and Grafana

## Project Overview
Implemented an infrastructure monitoring solution on an AWS EC2 Linux instance using Docker, Prometheus, Grafana, and Node Exporter.

## Technologies Used
- AWS EC2
- Amazon Linux 2023
- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter
- Linux

## Architecture

EC2 Linux Server → Node Exporter → Prometheus → Grafana Dashboard

## Project Features
- Monitors EC2 system metrics.
- Collects CPU, memory, disk, and network metrics.
- Prometheus collects and stores time-series metrics.
- Grafana visualizes metrics through dashboards.
- Docker Compose manages monitoring services.
- Docker volumes provide persistent data storage.

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/YOUR-USERNAME/ec2-monitoring-project.git
cd ec2-monitoring-project
```

### 2. Start monitoring services
```bash
docker compose up -d
```

### 3. Check running containers
```bash
docker compose ps
```

### 4. Access services
- Prometheus: http://EC2-PUBLIC-IP:9090
- Grafana: http://EC2-PUBLIC-IP:3000
- Node Exporter: http://EC2-PUBLIC-IP:9100/metrics

### 5. Configure Grafana
Add Prometheus as a data source using:
```text
http://prometheus:9090
```

## Default Grafana Login
- Username: admin
- Password: admin

Change the default password after the first login.

## Learning Outcomes
Gained practical experience in AWS EC2 administration, Docker containerization, infrastructure monitoring, Prometheus metric collection, and Grafana dashboard configuration.
