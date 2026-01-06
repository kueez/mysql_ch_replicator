# MySQL to ClickHouse Replicator - Development Roadmap

## 🏗️ **Current Architecture Overview**

The system consists of:
- **BinlogReplicator**: Reads MySQL binlogs and stores events
- **DbReplicator**: Processes events and syncs to ClickHouse
- **Runner**: Orchestrates all components with basic HTTP API
- **Monitoring**: Basic stdout stats (pipe-separated format)
- **ClickhouseApi**: Has stats collection but no API exposure

## 📋 **Development Roadmap**

### **Phase 1: Metrics & Monitoring (Week 1-2)**

**1.1 Prometheus/Grafana Metrics Endpoint**
- Add `/metrics` endpoint with Prometheus format
- Expose current stats from ClickhouseApi (inserts, deletes, latency)
- Add system metrics (CPU, memory, queue depths)
- Add per-table metrics (sync lag, row counts, error rates)

**1.2 Enhanced Monitoring**
- Convert current stdout monitoring to structured JSON
- Add binlog position tracking per table
- Real-time sync status indicators

### **Phase 2: Web UI & Control (Week 3-4)**

**2.1 Basic Web Dashboard**
- React/Vue.js frontend served by FastAPI
- Overview dashboard with key metrics
- Database and table status views

**2.2 Advanced UI Features**
- Per-table sync status with row count comparison
- Real-time event streaming via WebSockets
- Configuration management interface

### **Phase 3: Enhanced Sync Capabilities (Week 5-6)**

**3.1 Table-Level Sync Status**
- Query both MySQL and ClickHouse for row counts
- Calculate sync lag and staleness metrics
- Detect data drift and inconsistencies

**3.2 Single Table Resync**
- API endpoint to trigger resync for specific table
- Pause/resume replication during resync
- Incremental sync options (last N hours/days)

### **Phase 4: Production Readiness (Week 7-8)**

**4.1 Error Handling & Recovery**
- Circuit breaker patterns for failed connections
- Automatic retry with exponential backoff
- Dead letter queues for failed events

**4.2 K8s Integration**
- Health check endpoints (`/health`, `/ready`)
- Graceful shutdown handling
- ConfigMaps and Secrets support
- Resource limits and requests

**4.3 Configuration Management**
- Runtime configuration updates via API
- Configuration validation and schema
- Environment-specific configs

### **Phase 5: Advanced Features (Week 9-10)**

**5.1 Alerting System**
- Configurable alert rules (sync lag thresholds, error rates)
- Webhook integrations (Slack, PagerDuty)
- Alert history and resolution tracking

**5.2 Performance & Scalability**
- Connection pooling optimization
- Batch size auto-tuning
- Horizontal scaling support

### **Phase 6: ClickHouse Bulk Write Optimization (Week 11-12)**

**6.1 Adaptive Batching Strategy**
- Dynamic batch size adjustment based on insert performance (10K-500K records)
- Table-specific batch sizes based on table characteristics
- Memory-bounded buffers to prevent OOM conditions

**6.2 Parallel Bulk Inserts**
- Split large batches across multiple ClickHouse connections
- Asynchronous insert operations for high throughput
- Connection pool management and load balancing

**6.3 ClickHouse-Specific Optimizations**
- Buffer table utilization for high-frequency inserts
- LZ4 compression for large batch payloads
- Data type optimization for ClickHouse efficiency
- ReplacingMergeTree _version column management

**6.4 Memory & Performance Management**
- Memory-bounded record accumulation
- Smart deduplication for insert/update operations
- Time-based and size-based flush triggers
- Performance monitoring and auto-tuning

## 🛠️ **Implementation Details**

### **API Endpoints to Add:**

```python
# Metrics
GET /metrics  # Prometheus format
GET /stats    # JSON stats
GET /health   # K8s health check
GET /ready    # K8s readiness

# Control
POST /resync/{database}/{table}  # Single table resync
POST /pause/{database}           # Pause replication
POST /resume/{database}          # Resume replication

# Status
GET /status                    # Overall status
GET /status/{database}         # Database status
GET /status/{database}/{table} # Table sync status

# Config
GET /config                    # Get current config
PUT /config                    # Update config
```

### **Key Components to Enhance:**

1. **Metrics Collector**: Extend ClickhouseApi stats with more granular metrics
2. **Status Checker**: New service to query both ends and compare row counts
3. **Resync Manager**: Handle single table resync operations
4. **Web UI**: Static files served by FastAPI with REST API backend

### **Database Schema for UI State:**

```sql
-- For storing UI preferences and alert history
CREATE TABLE replicator_ui_state (
    key String,
    value String,
    updated_at DateTime
) ENGINE = ReplacingMergeTree(updated_at)
ORDER BY key;

-- For storing sync status snapshots
CREATE TABLE sync_status_history (
    database String,
    table String,
    mysql_count UInt64,
    clickhouse_count UInt64,
    lag_seconds UInt64,
    last_sync DateTime,
    status String
) ENGINE = ReplacingMergeTree(last_sync)
ORDER BY (database, table, last_sync);
```

## 🎯 **Priority Recommendations**

**Start with Phase 1** - Metrics are foundational and enable monitoring/alerting
**Phase 2** gives immediate value with UI
**Phase 3** addresses your core sync visibility needs
**Phase 4** makes it production-ready for K8s

## 📊 **Success Metrics**

- **Phase 1**: Grafana dashboards showing replication metrics
- **Phase 2**: Web UI accessible for monitoring replication status
- **Phase 3**: Per-table sync status visible with row count comparisons
- **Phase 4**: Successful K8s deployment with health checks
- **Phase 5**: Alert notifications for replication issues
- **Phase 6**: 2-4x throughput improvement with adaptive batching

## 🔄 **Iteration Plan**

Each phase should include:
1. **Design Review**: API contracts, database schemas
2. **Implementation**: Core functionality
3. **Testing**: Unit tests, integration tests
4. **Documentation**: API docs, user guides
5. **Deployment**: K8s manifests, Helm charts

## 🚀 **Getting Started**

1. Begin with Phase 1 (Metrics Endpoint)
2. Set up local development environment
3. Create basic FastAPI routes for metrics
4. Add Prometheus client library
5. Test with Grafana

---

## 📈 **Current Implementation Status**

**✅ Completed:**
- UV package management migration
- Basic bulk write optimization (100K batch size, 1s intervals)
- State persistence and process monitoring
- Basic HTTP API with restart endpoint

**🚧 In Progress:**
- Metrics endpoint development
- Enhanced error handling and recovery

**📋 **Planned:**
- Web UI development
- Advanced bulk write optimizations
- K8s integration

---

*This roadmap is designed for a K8s-native, production-ready MySQL to ClickHouse replication system with comprehensive monitoring and control capabilities.*
