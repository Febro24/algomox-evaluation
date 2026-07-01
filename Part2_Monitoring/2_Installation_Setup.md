# Installation & Setup Guide - Production Grade

**Environment**: Ubuntu 20.04 LTS / CentOS 8
**Installation Time**: 15-20 minutes
**Difficulty**: Intermediate (DevOps level)

---

## 🚀 Quick Start: Docker Compose (5 minutes)

### Prerequisites
```bash
docker --version        # Docker 20.10+
docker-compose --version # Docker Compose 2.0+
```

### 1. Create Directory Structure
```bash
mkdir -p ~/monitoring/{prometheus,grafana,mysql}
cd ~/monitoring
```

### 2. Docker Compose Setup

**File: docker-compose.yml**
```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:v2.40.0
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./prometheus/rules.yml:/etc/prometheus/rules.yml:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=15d'
    networks:
      - monitoring
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:v1.5.0
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    networks:
      - monitoring
    restart: unless-stopped

  mysql:
    image: mysql:8.0
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: monitoring_db
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - monitoring
    restart: unless-stopped

  mysql-exporter:
    image: prom/mysqld-exporter:v0.14.0
    container_name: mysql-exporter
    environment:
      DATA_SOURCE_NAME: "root:rootpassword@(mysql:3306)/"
    ports:
      - "9104:9104"
    depends_on:
      - mysql
    networks:
      - monitoring
    restart: unless-stopped

  grafana:
    image: grafana/grafana:9.2.0
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    depends_on:
      - prometheus
    networks:
      - monitoring
    restart: unless-stopped

volumes:
  prometheus_data:
  mysql_data:
  grafana_data:

networks:
  monitoring:
    driver: bridge
```

### 3. Start Services
```bash
docker-compose up -d

# Verify services
docker-compose ps
docker logs -f prometheus

# Wait 30 seconds for services to initialize
sleep 30
```

### 4. Access Web Interfaces

```bash
# Grafana Dashboard
open http://localhost:3000
Username: admin
Password: admin

# Prometheus UI
open http://localhost:9090

# Node Exporter Metrics
curl http://localhost:9100/metrics

# MySQL Exporter Metrics
curl http://localhost:9104/metrics
```

---

## 🔧 Manual Installation (Production Setup)

### Prerequisites
```bash
sudo apt-get update
sudo apt-get install -y wget curl tar gzip build-essential

# Check system resources
free -h          # Memory
df -h            # Disk
cat /proc/cpuinfo # CPU
```

### 1. Create System User
```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo useradd --no-create-home --shell /bin/false node_exporter
sudo useradd --no-create-home --shell /bin/false mysql_exporter
```

### 2. Install Prometheus
```bash
# Download latest version
cd /tmp
wget https://github.com/prometheus/prometheus/releases/download/v2.40.0/prometheus-2.40.0.linux-amd64.tar.gz
tar -xvf prometheus-2.40.0.linux-amd64.tar.gz

# Create directories
sudo mkdir -p /etc/prometheus /var/lib/prometheus

# Copy files
sudo cp prometheus-2.40.0.linux-amd64/prometheus /usr/local/bin/
sudo cp prometheus-2.40.0.linux-amd64/promtool /usr/local/bin/
sudo cp -r prometheus-2.40.0.linux-amd64/consoles /etc/prometheus/
sudo cp -r prometheus-2.40.0.linux-amd64/console_libraries /etc/prometheus/

# Set permissions
sudo chown -R prometheus:prometheus /etc/prometheus
sudo chown -R prometheus:prometheus /var/lib/prometheus
sudo chmod -R 755 /etc/prometheus
```

### 3. Configure Prometheus

**File: /etc/prometheus/prometheus.yml**
```yaml
# Prometheus Configuration - Production Grade

global:
  scrape_interval: 15s      # Default scrape interval
  evaluation_interval: 15s   # Evaluate rules every 15s
  external_labels:
    monitor: 'production-monitor'
    environment: 'prod'

# Alert rules
rule_files:
  - '/etc/prometheus/rules.yml'

# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets: ['localhost:9093']

scrape_configs:
  # Prometheus itself
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
    scrape_interval: 15s

  # Node Exporter (System Metrics)
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
    scrape_interval: 15s
    scrape_timeout: 10s
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance

  # MySQL Exporter
  - job_name: 'mysql'
    static_configs:
      - targets: ['localhost:9104']
    scrape_interval: 30s     # Less frequent for stability
    scrape_timeout: 10s

  # Optional: Application metrics
  - job_name: 'application'
    static_configs:
      - targets: ['localhost:8080']
    metrics_path: '/metrics'
    scrape_interval: 15s
```

### 4. Create Alert Rules

**File: /etc/prometheus/rules.yml**
```yaml
groups:
  - name: 'system_alerts'
    interval: 15s
    rules:
      # CPU Usage
      - alert: HighCPUUsage
        expr: '(1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))) > 0.80'
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU Usage on {{ $labels.instance }}"
          description: "CPU usage is {{ $value | humanizePercentage }} (> 80% for 5m)"

      # Memory Usage
      - alert: LowMemory
        expr: '(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) > 0.85'
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Low Memory on {{ $labels.instance }}"
          description: "Memory usage is {{ $value | humanizePercentage }}"

      # Disk Usage
      - alert: HighDiskUsage
        expr: '(1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) > 0.80'
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Disk nearly full on {{ $labels.instance }}"
          description: "{{ $labels.mountpoint }} is {{ $value | humanizePercentage }} full"

      # MySQL Down
      - alert: MySQLDown
        expr: 'up{job="mysql"} == 0'
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "MySQL is DOWN"
          description: "MySQL exporter down for more than 1 minute"

      # MySQL High Connections
      - alert: MySQLHighConnections
        expr: 'mysql_global_status_threads_connected > 200'
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High MySQL Connections"
          description: "{{ $value }} connections active"

      # Instance Down
      - alert: InstanceDown
        expr: 'up == 0'
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Instance {{ $labels.instance }} is down"
```

### 5. Create Systemd Service

**File: /etc/systemd/system/prometheus.service**
```ini
[Unit]
Description=Prometheus Monitoring System
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --storage.tsdb.retention.time=15d \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries

Restart=always
RestartSec=10s
StartLimitInterval=600s
StartLimitBurst=3

SyslogIdentifier=prometheus
StandardOutput=syslog
StandardError=syslog

[Install]
WantedBy=multi-user.target
```

### 6. Install Node Exporter
```bash
cd /tmp
wget https://github.com/prometheus/node_exporter/releases/download/v1.5.0/node_exporter-1.5.0.linux-amd64.tar.gz
tar -xvf node_exporter-1.5.0.linux-amd64.tar.gz
sudo cp node_exporter-1.5.0.linux-amd64/node_exporter /usr/local/bin/
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

**File: /etc/systemd/system/node-exporter.service**
```ini
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter \
  --collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($|/) \
  --collector.netdev.device-exclude=^(veth.*)$

Restart=always
RestartSec=10s

[Install]
WantedBy=multi-user.target
```

### 7. Install MySQL Exporter
```bash
cd /tmp
wget https://github.com/prometheus/mysqld_exporter/releases/download/v0.14.0/mysqld_exporter-0.14.0.linux-amd64.tar.gz
tar -xvf mysqld_exporter-0.14.0.linux-amd64.tar.gz
sudo cp mysqld_exporter-0.14.0.linux-amd64/mysqld_exporter /usr/local/bin/
sudo chown mysql_exporter:mysql_exporter /usr/local/bin/mysqld_exporter
```

**File: /home/mysql_exporter/.my.cnf**
```ini
[client]
user=prometheus_user
password=prometheus_password
```

### 8. Install Grafana
```bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository 'deb https://packages.grafana.com/oss/deb stable main'
sudo apt-get update
sudo apt-get install -y grafana-server

sudo systemctl daemon-reload
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

### 9. Start All Services
```bash
sudo systemctl daemon-reload

# Start services
sudo systemctl start prometheus
sudo systemctl start node-exporter
sudo systemctl start mysql-exporter
sudo systemctl start grafana-server

# Enable on boot
sudo systemctl enable prometheus
sudo systemctl enable node-exporter
sudo systemctl enable mysql-exporter
sudo systemctl enable grafana-server

# Verify status
sudo systemctl status prometheus
sudo systemctl status node-exporter
sudo systemctl status mysql-exporter
sudo systemctl status grafana-server
```

### 10. Verify Installation
```bash
# Check Prometheus targets
curl http://localhost:9090/api/v1/targets

# Check metrics collection
curl http://localhost:9090/api/v1/query?query=up

# Check Grafana
curl -u admin:admin http://localhost:3000/api/health
```

---

## ✅ Post-Installation Verification

```bash
# 1. All services running
ps aux | grep prometheus
ps aux | grep grafana
ps aux | grep node_exporter

# 2. All ports listening
netstat -tuln | grep -E '3000|9090|9100|9104'

# 3. Prometheus scraping
watch -n 2 'curl http://localhost:9090/api/v1/targets | jq .data.activeTargets[].health'

# 4. Disk space
du -sh /var/lib/prometheus
du -sh /var/lib/grafana

# 5. Log verification
sudo journalctl -u prometheus -n 20
sudo journalctl -u grafana-server -n 20
```

---

**Next Section**: 3_Prometheus_Configuration.md (Advanced Prometheus configuration)
