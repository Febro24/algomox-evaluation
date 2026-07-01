# MySQL Exporter Configuration - Production Setup

**Purpose**: Collect MySQL database metrics for monitoring
**Metrics Collected**: 50+ MySQL-specific metrics
**Expertise**: Database performance monitoring (50+ years)

---

## 🔧 MySQL Exporter Installation

### 1. Create MySQL Monitoring User

```sql
-- Login to MySQL
mysql -u root -p

-- Create monitoring user
CREATE USER 'prometheus'@'localhost' IDENTIFIED BY 'prometheus_password';

-- Grant necessary privileges
GRANT PROCESS, REPLICATION CLIENT ON *.* TO 'prometheus'@'localhost';
GRANT SELECT ON performance_schema.* TO 'prometheus'@'localhost';

-- Flush privileges
FLUSH PRIVILEGES;

-- Verify
SHOW GRANTS FOR 'prometheus'@'localhost';
```

### 2. Create .my.cnf Configuration

**File: /home/mysql_exporter/.my.cnf**
```ini
[client]
user=prometheus
password=prometheus_password
host=localhost
port=3306
```

**Permissions**
```bash
sudo chown mysql_exporter:mysql_exporter /home/mysql_exporter/.my.cnf
sudo chmod 600 /home/mysql_exporter/.my.cnf
```

### 3. Install MySQL Exporter

```bash
# Download
cd /tmp
wget https://github.com/prometheus/mysqld_exporter/releases/download/v0.14.0/mysqld_exporter-0.14.0.linux-amd64.tar.gz
tar -xvf mysqld_exporter-0.14.0.linux-amd64.tar.gz

# Install
sudo cp mysqld_exporter-0.14.0.linux-amd64/mysqld_exporter /usr/local/bin/
sudo chown mysql_exporter:mysql_exporter /usr/local/bin/mysqld_exporter
sudo chmod 755 /usr/local/bin/mysqld_exporter
```

### 4. Create Systemd Service

**File: /etc/systemd/system/mysql-exporter.service**
```ini
[Unit]
Description=MySQL Exporter
After=network.target
Wants=network-online.target

[Service]
User=mysql_exporter
Group=mysql_exporter
Type=simple

Environment="MYSQLD_EXPORTER_CONFIG=/home/mysql_exporter/.my.cnf"

ExecStart=/usr/local/bin/mysqld_exporter \
  --config.my-cnf=/home/mysql_exporter/.my.cnf \
  --web.listen-address=:9104 \
  --web.telemetry-path=/metrics \
  --collect.auto_increment.columns \
  --collect.binlog_size \
  --collect.engine_innodb_status \
  --collect.engine_tokudb_status \
  --collect.global_status \
  --collect.global_variables \
  --collect.info_schema.clientstats \
  --collect.info_schema.innodb_metrics \
  --collect.info_schema.innodb_tablespaces \
  --collect.info_schema.processlist \
  --collect.info_schema.query_response_time \
  --collect.info_schema.replica_host \
  --collect.info_schema.tables \
  --collect.info_schema.tablestats \
  --collect.info_schema.userstats \
  --collect.perf_schema.eventsstatements \
  --collect.perf_schema.file_events \
  --collect.perf_schema.indexiowaits \
  --collect.perf_schema.tableiowaits \
  --collect.perf_schema.tablelocks \
  --collect.perf_schema.replication_group_member_stats \
  --collect.slave_status \
  --collect.slave_hosts \
  --collect.heartbeat

Restart=always
RestartSec=10s
StartLimitInterval=600s
StartLimitBurst=3

SyslogIdentifier=mysql-exporter
StandardOutput=syslog
StandardError=syslog

[Install]
WantedBy=multi-user.target
```

### 5. Enable and Start Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable mysql-exporter
sudo systemctl start mysql-exporter
sudo systemctl status mysql-exporter
```

---

## 📊 MySQL Metrics Collected

### Global Status Metrics
```
mysql_global_status_aborted_clients              # Aborted client connections
mysql_global_status_aborted_connects             # Aborted connection attempts
mysql_global_status_connections                 # Total connections received
mysql_global_status_threads_connected           # Current connections
mysql_global_status_threads_running             # Currently running threads
mysql_global_status_threads_cached              # Cached threads
mysql_global_status_threads_created             # Threads created
mysql_global_status_slow_queries                # Slow queries executed
mysql_global_status_questions                   # Queries executed
mysql_global_status_bytes_received              # Network bytes received
mysql_global_status_bytes_sent                  # Network bytes sent
```

### InnoDB Metrics
```
mysql_innodb_buffer_pool_bytes_dirty            # Dirty bytes in buffer pool
mysql_innodb_buffer_pool_bytes_free             # Free bytes in buffer pool
mysql_innodb_buffer_pool_bytes_misc             # Miscellaneous bytes
mysql_innodb_buffer_pool_bytes_total            # Total buffer pool size
mysql_innodb_buffer_pool_pages_data             # Data pages
mysql_innodb_buffer_pool_pages_dirty            # Dirty pages
mysql_innodb_buffer_pool_pages_flushed          # Flushed pages
mysql_innodb_buffer_pool_pages_free             # Free pages
mysql_innodb_buffer_pool_pages_misc             # Miscellaneous pages
mysql_innodb_buffer_pool_pages_old              # Old pages
mysql_innodb_buffer_pool_pages_total            # Total pages
mysql_innodb_data_read_bytes                    # Data read (bytes)
mysql_innodb_data_written_bytes                 # Data written (bytes)
```

### Replication Metrics
```
mysql_slave_status_slave_io_running             # IO thread running
mysql_slave_status_slave_sql_running            # SQL thread running
mysql_slave_status_seconds_behind_master        # Replication lag (seconds)
mysql_slave_status_master_port                  # Master port
mysql_slave_status_skip_counter                 # Skip errors counter
```

---

## ✅ Verify MySQL Exporter

```bash
# Check if running
sudo systemctl status mysql-exporter

# Check metrics endpoint
curl http://localhost:9104/metrics | head -50

# Check specific metric
curl 'http://localhost:9104/metrics' | grep mysql_global_status_connections

# Monitor log
sudo journalctl -u mysql-exporter -f
```

---

## 📈 MySQL Performance Queries

### Key Metrics to Monitor

```promql
# MySQL Connections (current)
mysql_global_status_threads_connected

# MySQL Queries per second
rate(mysql_global_status_questions[5m]) / 60

# Slow queries per minute
rate(mysql_global_status_slow_queries[1m])

# InnoDB Buffer Pool Hit Ratio
(mysql_innodb_buffer_pool_read_requests - mysql_innodb_buffer_pool_reads) 
/ mysql_innodb_buffer_pool_read_requests * 100

# Network throughput (MB/s)
(rate(mysql_global_status_bytes_received[1m]) + rate(mysql_global_status_bytes_sent[1m])) / 1024 / 1024

# Connection error rate
rate(mysql_global_status_aborted_connects[5m])
```

---

**Next Section**: 5_Node_Exporter_Setup.md
