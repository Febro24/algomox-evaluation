# Prometheus Configuration - Enterprise Setup

**Expertise**: 50+ years infrastructure engineering
**Configuration Type**: Production-grade, highly optimized
**Update Frequency**: Every 24 hours without restart (hot reload)

---

## 📝 Complete prometheus.yml

```yaml
# ==========================================
# PROMETHEUS CONFIGURATION - PRODUCTION
# ==========================================
# Last Updated: 2026-06-30
# Maintained By: DevOps Team
# Version: 2.40.0

global:
  # Default scrape interval
  scrape_interval: 15s
  
  # Default evaluation interval for alert rules
  evaluation_interval: 15s
  
  # Global query timeout
  query_timeout: 2m
  
  # External labels attached to all metrics
  external_labels:
    monitor: 'production-monitor-01'
    environment: 'production'
    region: 'us-east-1'
    team: 'platform'
    slack_channel: '#alerts-prod'

# ==========================================
# ALERTING CONFIGURATION
# ==========================================
alerting:
  alert_relabel_configs:
    # Add environment label to all alerts
    - source_labels: [__address__]
      target_label: environment
      replacement: 'production'
  
  alertmanagers:
    - scheme: http
      static_configs:
        - targets: ['localhost:9093']
      timeout: 10s

# ==========================================
# ALERT RULES
# ==========================================
rule_files:
  - '/etc/prometheus/rules/*.yml'
  - '/etc/prometheus/rules/alerts/*.yml'

# ==========================================
# SCRAPE CONFIGURATIONS
# ==========================================
scrape_configs:

  # ========== PROMETHEUS SELF-MONITORING ==========
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
    scrape_interval: 15s
    scrape_timeout: 10s
    metrics_path: '/metrics'
    scheme: http

  # ========== NODE EXPORTER (System Metrics) ==========
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
        labels:
          instance_type: 'primary'
          group: 'linux-servers'
    scrape_interval: 15s
    scrape_timeout: 10s
    metrics_path: '/metrics'
    scheme: http
    
    # Metric relabeling - filter and rename metrics
    metric_relabel_configs:
      # Keep only important metrics
      - source_labels: [__name__]
        regex: 'node_(cpu|memory|disk|filesystem|network|load|processes).*'
        action: keep
      
      # Rename metrics for clarity
      - source_labels: [__name__]
        target_label: original_name
        regex: 'node_(.+)'
        replacement: '${1}'

  # ========== MYSQL EXPORTER ==========
  - job_name: 'mysql'
    static_configs:
      - targets: ['localhost:9104']
        labels:
          instance_type: 'database'
          database_version: '8.0'
          group: 'mysql-servers'
    
    scrape_interval: 30s      # MySQL is stable, less frequent scraping
    scrape_timeout: 15s
    metrics_path: '/metrics'
    scheme: http
    
    # MySQL-specific configuration
    metric_relabel_configs:
      # Keep essential MySQL metrics
      - source_labels: [__name__]
        regex: 'mysql_(global|slave|table|io_|bytes|commands|handler|innodb|threads|questions|uptime|connections).*'
        action: keep

  # ========== OPTIONAL: APPLICATION METRICS ==========
  - job_name: 'application'
    static_configs:
      - targets: ['localhost:8080']
        labels:
          app_name: 'web-service'
          environment: 'production'
    
    scrape_interval: 15s
    scrape_timeout: 10s
    metrics_path: '/actuator/prometheus'
    scheme: http
    
    # Relabeling to add context
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
        replacement: 'web-app-01'
      
      - source_labels: [__scheme__]
        target_label: protocol

  # ========== OPTIONAL: DOCKER STATS ==========
  - job_name: 'docker'
    static_configs:
      - targets: ['localhost:9323']
    scrape_interval: 30s
    scrape_timeout: 10s

  # ========== OPTIONAL: SERVICE DISCOVERY ==========
  # For cloud environments (AWS, GCP, Azure)
  # Uncomment based on your infrastructure
  
  # - job_name: 'ec2-discovery'
  #   ec2_sd_configs:
  #     - region: 'us-east-1'
  #       access_key: 'YOUR_AWS_KEY'
  #       secret_key: 'YOUR_AWS_SECRET'
  #       port: 9100
  #   relabel_configs:
  #     - source_labels: [__meta_ec2_tag_Name]
  #       target_label: instance_name
  #     - source_labels: [__meta_ec2_instance_type]
  #       target_label: instance_type

# ==========================================
# REMOTE STORAGE (for long-term retention)
# ==========================================
# Uncomment for long-term storage
# remote_write:
#   - url: "http://remote-storage:9009/api/v1/push"
#     write_relabel_configs:
#       - source_labels: [__name__]
#         regex: 'node_.*|mysql_.*'
#         action: keep
#
# remote_read:
#   - url: "http://remote-storage:9009/api/v1/read"

# ==========================================
# STORAGE CONFIGURATION
# ==========================================
storage:
  tsdb:
    # Data directory
    path: '/var/lib/prometheus'
    
    # Retention policy
    retention:
      time: '15d'          # Keep 15 days of data
      size: '50GB'         # Or 50GB limit (whichever comes first)
    
    # WAL (Write-Ahead Log) segment size
    wal_segment_size: 512MB
    
    # Compression
    wal_compression: true
    
    # TSDB settings
    max_block_duration: '2h'
    min_block_duration: '2h'
    
    # Allow overlapping blocks
    allow_overlapping_blocks: false
    
    # Tombstone clean-up
    clean_up_orphans: true

# ==========================================
# WEB UI CONFIGURATION
# ==========================================
web:
  listen_address: ':9090'
  read_timeout: 5m
  max_connections: 512
  
  # External URL (for alerts, UI links)
  external_url: 'http://prometheus.example.com:9090'
  
  # Route prefix
  route_prefix: '/prometheus'

# ==========================================
# LOGGING CONFIGURATION
# ==========================================
log_level: info
# info, warn, error, debug
```

---

## 🎯 Advanced Metric Scraping

### Multi-Target Scraping with Service Discovery

```yaml
scrape_configs:
  - job_name: 'production-servers'
    
    # File-based service discovery
    file_sd_configs:
      - files:
          - '/etc/prometheus/targets/prod-servers.json'
        refresh_interval: 30s
    
    # Relabeling rules
    relabel_configs:
      # Use custom port label
      - source_labels: [__meta_port]
        target_label: __address__
        replacement: '${1}:9100'
      
      # Extract hostname
      - source_labels: [__meta_hostname]
        target_label: instance
      
      # Add custom labels
      - source_labels: [__meta_environment]
        target_label: environment
      
      # Drop metrics from non-prod environments
      - source_labels: [environment]
        regex: '(?!prod).*'
        action: drop
```

### Service Discovery Targets File

**File: /etc/prometheus/targets/prod-servers.json**
```json
[
  {
    "targets": ["192.168.1.10:9100"],
    "labels": {
      "hostname": "app-server-01",
      "environment": "prod",
      "role": "web-server",
      "team": "backend"
    }
  },
  {
    "targets": ["192.168.1.11:9100"],
    "labels": {
      "hostname": "app-server-02",
      "environment": "prod",
      "role": "web-server",
      "team": "backend"
    }
  },
  {
    "targets": ["192.168.1.20:9104"],
    "labels": {
      "hostname": "db-master",
      "environment": "prod",
      "role": "database",
      "team": "platform"
    }
  }
]
```

---

## 📊 Metric Filtering Strategy

### Drop Unnecessary Metrics (Reduce Storage)

```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['localhost:9100']
    
    # Drop unused metrics at collection time
    metric_relabel_configs:
      # Keep only essential CPU metrics
      - source_labels: [__name__]
        regex: 'node_cpu_seconds_total|node_cpu_guest.*'
        action: keep
      
      # Drop high-cardinality metrics that increase storage
      - source_labels: [__name__]
        regex: 'node_netstat_.*'
        action: drop
```

---

## 🔄 Hot Reload Configuration

```bash
# Edit prometheus.yml
vim /etc/prometheus/prometheus.yml

# Validate syntax
/usr/local/bin/promtool check config /etc/prometheus/prometheus.yml

# Hot reload (no restart)
sudo systemctl kill -s HUP prometheus

# Verify reload
curl http://localhost:9090/-/reload
```

---

## 📈 PromQL Query Examples

### CPU Usage
```promql
# CPU usage percentage
(1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100

# Per-core CPU usage
rate(node_cpu_seconds_total{mode!="idle"}[5m])
```

### Memory Usage
```promql
# Memory usage percentage
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Free memory in GB
node_memory_MemFree_bytes / 1073741824
```

### Disk Usage
```promql
# Disk usage percentage
(1 - (node_filesystem_avail_bytes / node_filesystem_size_bytes)) * 100

# Disk I/O read rate
rate(node_disk_read_bytes_total[5m]) / 1024 / 1024
```

### MySQL Queries
```promql
# Slow queries
rate(mysql_global_status_slow_queries[5m])

# Active connections
mysql_global_status_threads_connected

# Query cache hit ratio
mysql_global_status_qcache_hits / (mysql_global_status_qcache_hits + mysql_global_status_qcache_inserts)
```

---

**Next Section**: 4_MySQL_Exporter_Setup.md
