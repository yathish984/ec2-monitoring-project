# AWS EC2 Infrastructure Monitoring Using Prometheus and Grafana

## 1. Project Overview

This project implements an infrastructure monitoring system on an AWS EC2 Linux instance using Docker, Prometheus, Grafana and Node Exporter.

The main objective is to monitor EC2 server performance, collect system metrics and visualize them through Grafana dashboards.

### Technologies Used

- AWS EC2
- Amazon Linux 2023
- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter
- Linux
- Git and GitHub

## 2. Project Architecture

EC2 Instance (Amazon Linux 2023)
       |
       v
Docker Network (monitoring)
       |
       v
Node Exporter (Port 9100)
       |
       v
Prometheus (Port 9090)
       |
       v
Grafana (Port 3000)
       |
       v
Monitoring Dashboard

### Architecture Explanation

1. AWS EC2 provides the Linux server.
2. Docker runs the monitoring services as containers.
3. Node Exporter collects Linux system metrics.
4. Prometheus collects and stores metrics from Node Exporter.
5. Grafana connects to Prometheus and displays metrics in dashboards.

## 3. Launch an AWS EC2 Instance

Steps:

1. Open AWS Management Console.
2. Search for EC2.
3. Click Launch Instance.
4. Enter instance name: linux-1.
5. Select Amazon Linux 2023 AMI.
6. Select instance type: t3.micro.
7. Create or select a key pair.
8. Select a VPC and subnet.
9. Enable public IP assignment.
10. Configure a Security Group.
11. Launch the instance.

### Security Group Ports

| Port | Service |
|---|---|
| 22 | SSH |
| 3000 | Grafana |
| 9090 | Prometheus |
| 9100 | Node Exporter (not publicly required) |

For security, restrict SSH, Grafana and Prometheus access to your own IP where possible. Do not expose Node Exporter publicly.

## 4. Connect to EC2

Connect using SSH:

```bash
ssh -i docker.pem ec2-user@EC2-PUBLIC-IP
```

Check Linux version:

```bash
cat /etc/os-release
```

Update packages:

```bash
sudo yum update -y
```

## 5. Install and Configure Docker

Install Docker:

```bash
sudo yum install docker -y
```

Start Docker:

```bash
sudo systemctl start docker
```

Enable Docker at startup:

```bash
sudo systemctl enable docker
```

Check Docker version:

```bash
docker --version
```

Check Docker service:

```bash
sudo systemctl status docker
```

### Give EC2 User Docker Permission

```bash
sudo usermod -aG docker ec2-user
```

Refresh group membership:

```bash
newgrp docker
```

Verify:

```bash
docker ps
```

Note: Membership in the Docker group effectively provides root-level privileges.

## 6. Create Docker Network

Create a dedicated Docker network:

```bash
docker network create monitoring
```

Check networks:

```bash
docker network ls
```

If you receive:

```text
network with name monitoring already exists
```

It means the network has already been created. You do not need to create it again.

## 7. Install Node Exporter

Node Exporter collects Linux server metrics such as:

- CPU usage
- Memory usage
- Disk information
- Network statistics
- System load

Run:

```bash
docker run -d \
--name node-exporter \
--network monitoring \
--pid="host" \
-v "/:/host:ro,rslave" \
prom/node-exporter:latest \
--path.rootfs=/host
```

Check:

```bash
docker ps
```

View Node Exporter metrics:

```bash
curl http://localhost:9100/metrics
```

The command above works when Node Exporter is published on host port 9100. If it is not published, inspect it from inside the Docker network instead.

## 8. Install Prometheus

Prometheus is an open-source monitoring and alerting system.

Its responsibilities include:

- Collecting metrics.
- Storing time-series data.
- Querying metrics using PromQL.
- Monitoring server performance.

Create a configuration directory:

```bash
sudo mkdir -p /opt/monitoring
```

Create the configuration file:

```bash
sudo nano /opt/monitoring/prometheus.yml
```

Add:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
```

Save using Ctrl + O, Enter and Ctrl + X.

### Run Prometheus Container

```bash
docker run -d \
--name prometheus \
--network monitoring \
-p 9090:9090 \
-v /opt/monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro \
-v prometheus-data:/prometheus \
prom/prometheus:latest
```

Check:

```bash
docker ps
```

Open Prometheus:

```text
http://EC2-PUBLIC-IP:9090
```

Open Status → Targets.

You should see the Prometheus and Node Exporter targets as UP.

## 9. Install Grafana

Grafana is an open-source visualization and analytics platform.

It displays metrics using dashboards, graphs and charts.

Run:

```bash
docker run -d \
--name grafana \
--network monitoring \
-p 3000:3000 \
-v grafana-data:/var/lib/grafana \
grafana/grafana:latest
```

Check:

```bash
docker ps
```

Open Grafana:

```text
http://EC2-PUBLIC-IP:3000
```

Default login:

Username: admin

Password: admin

Change the default password after logging in.

## 10. Connect Prometheus to Grafana

Steps:

1. Open Grafana.
2. Go to Connections.
3. Select Data Sources.
4. Click Add Data Source.
5. Select Prometheus.
6. Enter the URL:

```text
http://prometheus:9090
```

7. Click Save & Test.

Grafana should successfully connect to Prometheus.

## 11. Create a Grafana Dashboard

Steps:

1. Open Grafana.
2. Select Dashboards.
3. Click New Dashboard.
4. Add a visualization.
5. Select Prometheus as the data source.
6. Add a PromQL query.
7. Save the dashboard.

Examples of Prometheus queries:

CPU usage:

```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Memory usage percentage:

```promql
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100
```

Disk space available:

```promql
node_filesystem_avail_bytes{fstype!="tmpfs"}
```

Network received bytes per second:

```promql
rate(node_network_receive_bytes_total[5m])
```

## 12. Docker Commands Used in the Project

Check Docker version:

```bash
docker --version
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

List Docker images:

```bash
docker images
```

List Docker networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect monitoring
```

View container logs:

```bash
docker logs prometheus
docker logs grafana
docker logs node-exporter
```

Stop a container:

```bash
docker stop prometheus
```

Start a container:

```bash
docker start prometheus
```

Remove a stopped container:

```bash
docker rm prometheus
```

Check Docker volumes:

```bash
docker volume ls
```

## 13. Docker Compose Configuration

Docker Compose makes it possible to manage multiple containers using one YAML file.

Create a project directory:

```bash
mkdir -p ~/ec2-monitoring-project/prometheus
cd ~/ec2-monitoring-project
```

Create:

```bash
nano docker-compose.yml
```

Add this configuration:

```yaml
services:
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    pid: host
    volumes:
      - "/:/host:ro,rslave"
    command:
      - '--path.rootfs=/host'
    networks:
      - monitoring

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - monitoring

networks:
  monitoring:
    driver: bridge

volumes:
  prometheus-data:
  grafana-data:
```

This configuration does not publish Node Exporter to the public network. Prometheus accesses it through the internal Docker network.

Start services:

```bash
docker compose up -d
```

Check services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Stop services:

```bash
docker compose down
```

Important: Use either the individual docker run commands or Docker Compose to deploy the services. Do not start both versions with the same container names. If you switch deployment methods, safely stop and remove the old containers first. Keep persistent volumes if you want to preserve monitoring data.

## 14. GitHub Project Upload

Create a GitHub repository:

```text
ec2-monitoring-project
```

Configure Git:

```bash
git config --global user.name "yathish984"
git config --global user.email "YOUR-GITHUB-EMAIL"
```

Initialize Git:

```bash
git init
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Initial commit: EC2 monitoring project"
```

Set branch:

```bash
git branch -M main
```

Connect GitHub:

```bash
git remote add origin https://github.com/yathish984/ec2-monitoring-project.git
```

Push:

```bash
git push -u origin main
```

If GitHub requests authentication, use your GitHub username and a Personal Access Token instead of your normal account password.

### GitHub Repository

https://github.com/yathish984/ec2-monitoring-project

### Suggested Screenshot Names

1. docker-containers-running.png
2. prometheus-targets-up.png
3. grafana-dashboard.png
4. ec2-instance-overview.png
5. monitoring-architecture.png

## 15. Common Errors and Solutions

### Error 1: Docker permission denied

Solution:

```bash
sudo usermod -aG docker ec2-user
newgrp docker
```

### Error 2: Network already exists

Message:

```text
network with name monitoring already exists
```

Solution: Continue using the existing network.

### Error 3: Docker command not found

Install Docker or check that you are running the command on the EC2 host, not inside a container.

### Error 4: Git command not found

Install Git:

```bash
sudo yum install git -y
```

### Error 5: Container name already in use

Check:

```bash
docker ps -a
```

Remove the old container only if you no longer need it:

```bash
docker rm -f CONTAINER_NAME
```

### Error 6: Cannot open Grafana

Check:

```bash
docker ps
docker logs grafana
```

Also check EC2 Security Group inbound rules for port 3000 and verify the EC2 public IP.

### Error 7: Prometheus target is DOWN

Check:

```bash
docker logs prometheus
docker logs node-exporter
docker network inspect monitoring
```

Verify that the target names in prometheus.yml match the container names.

## 16. Project Advantages

- Helps monitor EC2 server health.
- Provides real-time infrastructure metrics.
- Reduces manual monitoring.
- Supports performance analysis.
- Uses Docker for easier deployment.
- Uses Grafana dashboards for visualization.
- Demonstrates practical AWS and DevOps skills.

## 17. Interview Questions and Answers

Q1. What is Prometheus?

Prometheus is an open-source monitoring system used to collect and store time-series metrics.

Q2. What is Grafana?

Grafana is a visualization platform used to create dashboards from monitoring data.

Q3. What is Node Exporter?

Node Exporter collects hardware and operating system metrics from Linux servers.

Q4. Why did you use Docker?

I used Docker to run Prometheus, Grafana and Node Exporter in isolated containers.

Q5. What is a Docker network?

A Docker network allows containers to communicate with each other.

Q6. What is the Prometheus port?

9090.

Q7. What is the Grafana port?

3000.

Q8. What is the Node Exporter port?

9100.

Q9. What is a Prometheus scrape interval?

It defines how frequently Prometheus collects metrics from configured targets. In my project, it is 15 seconds.

Q10. How does Grafana get monitoring data?

Grafana connects to Prometheus as a data source and uses PromQL queries to retrieve metrics.

Q11. What is a Docker volume?

A Docker volume stores persistent data outside a container's writable layer.

Q12. What is Docker Compose?

Docker Compose is a tool for defining and managing multi-container applications using a YAML file.

Q13. What metrics can you monitor?

CPU, memory, disk and network metrics.

Q14. What happens if a container stops?

Monitoring through that service may become unavailable. Docker restart policies can help restart containers automatically.

Q15. What did you learn from this project?

I gained practical experience in AWS EC2, Linux, Docker, Prometheus, Grafana, Node Exporter, infrastructure monitoring and GitHub.

## 18. Resume Description

AWS EC2 Infrastructure Monitoring using Prometheus and Grafana

- Deployed a monitoring solution on AWS EC2 using Docker.
- Configured Prometheus to collect Linux server metrics through Node Exporter.
- Integrated Grafana with Prometheus to visualize CPU, memory, disk and network metrics.
- Used Docker networks and persistent volumes to manage monitoring services and data.

## 19. Project Summary

This project demonstrates how to monitor an AWS EC2 Linux server using open-source DevOps tools.

Node Exporter collects system metrics, Prometheus stores and queries those metrics, and Grafana displays them through dashboards.

GitHub Repository:
https://github.com/yathish984/ec2-monitoring-project
