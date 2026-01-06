# MySQL to ClickHouse Replicator - UV Setup Guide

This guide explains how to set up and run the MySQL to ClickHouse replicator using UV (a fast Python package manager).

## Prerequisites

- Python 3.9+
- UV package manager (install with: `pip install uv`)
- MySQL server with binary logging enabled
- ClickHouse server

## Quick Setup with UV

### 1. Clone and Setup

```bash
# Clone the repository
git clone <repository-url>
cd mysql_ch_replicator

# Initialize UV project and install dependencies
uv sync
```

### 2. Activate Virtual Environment

```bash
# Activate the UV-created virtual environment
source .venv/bin/activate
```

### 3. Configure Your Servers

Copy the example configuration and customize it for your servers:

```bash
cp example_config.yaml my_config.yaml
```

Edit `my_config.yaml` with your MySQL and ClickHouse connection details:

```yaml
mysql:
  host: 'your-mysql-server.com'
  port: 3306
  user: 'your-username'
  password: 'your-password'

clickhouse:
  host: 'your-clickhouse-server.com'
  port: 8123
  user: 'default'
  password: 'your-password'
```

### 4. MySQL Server Configuration

Ensure your MySQL server has binary logging enabled. Add these settings to your `my.cnf`:

```ini
[mysqld]
# Enable binary logging
server_id = 1
log_bin = /var/log/mysql/mysql-bin.log
binlog_format = ROW
binlog_expire_logs_seconds = 864000
max_binlog_size = 500M

# For GTID (recommended)
gtid_mode = ON
enforce_gtid_consistency = ON
```

### 5. ClickHouse Server Configuration

Add these settings to your ClickHouse `override.xml`:

```xml
<clickhouse>
    <profiles>
        <default>
            <final>1</final>
            <max_query_size>300000000</max_query_size>
            <max_ast_elements>1000000</max_ast_elements>
            <max_expanded_ast_elements>1000000</max_expanded_ast_elements>
        </default>
    </profiles>
</clickhouse>
```

### 6. Run the Replicator

#### Option A: Run Everything (Recommended for Production)

```bash
# This runs binlog replication, database replication, and monitoring
uv run mysql_ch_replicator --config my_config.yaml run_all
```

#### Option B: One-Time Data Copy

For initial data migration without continuous replication:

```bash
# Copy data from a specific database once
uv run mysql_ch_replicator --config my_config.yaml db_replicator --db your_database --initial_only=True
```

#### Option C: Real-Time Replication Only

For continuous replication after initial data copy:

```bash
# Start real-time replication
uv run mysql_ch_replicator --config my_config.yaml run_all
```

## UV Commands Reference

```bash
# Install/update dependencies
uv sync

# Add a new dependency
uv add package-name

# Remove a dependency
uv remove package-name

# Run commands in the virtual environment
uv run python script.py
uv run mysql_ch_replicator --help

# Update dependencies
uv lock --upgrade
```

## Development

### Running Tests

```bash
# Install dev dependencies
uv sync --dev

# Run tests
uv run pytest
```

### Building the Project

```bash
# Build the package
uv build
```

### Code Quality

```bash
# Format code
uv run black .

# Lint code
uv run flake8 .

# Type checking
uv run mypy .
```

## Troubleshooting

### Common Issues

1. **C++ Extension Not Loading**: The pre-built shared libraries should work. If you need to rebuild:
   ```bash
   cd binlog_json_parser
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
   cmake --build build
   ```

2. **MySQL Connection Issues**: Ensure binary logging is enabled and user has replication privileges:
   ```sql
   GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'user'@'host';
   ```

3. **ClickHouse Connection Issues**: Ensure the `final` setting is applied:
   ```sql
   SELECT name, value, changed FROM system.settings WHERE name = 'final';
   ```

### Logs and Monitoring

- Default log level: `info`
- Set `log_level: debug` in config for detailed logging
- HTTP API available at configured `http_host:http_port` for monitoring

## Performance Tuning

- Set `initial_replication_threads` to match your CPU cores for faster initial sync
- Adjust `erase_batch_size` based on your ClickHouse cluster size
- Use `partition_bys` for time-based partitioning on large tables
- Add appropriate `indexes` for query performance

## Advanced Features

- **Database Mapping**: Use `target_databases` to rename databases
- **Custom Partitioning**: Configure `partition_bys` for efficient data distribution
- **Type Mappings**: Use `types_mapping` for custom data type conversions
- **Table Filtering**: Use `exclude_databases` and `exclude_tables` for selective replication

## Support

For issues and questions:
- Check the logs in the configured `binlog_replicator.data_dir`
- Review ClickHouse query logs: `SELECT * FROM system.query_log`
- Monitor MySQL binary logs: `SHOW BINARY LOGS;`

Happy replicating! 🚀

