# Snowflake Virtual Warehouse – Creation and Management

## 1. Introduction

A Virtual Warehouse in Snowflake is a collection of compute resources used to execute SQL queries and perform data processing operations.

It provides resources such as:
- CPU
- Memory (RAM)
- Temporary Storage

**Important:** A virtual warehouse is a compute resource. It does not permanently store the database data.

## 2. Types of Virtual Warehouses

Snowflake provides different warehouse types based on workload requirements.

### 2.1 Standard Warehouse

Standard Warehouse is the default warehouse type in Snowflake. 

**Standard (Gen1):** Snowflake's original, industry-leading standard virtual warehouses.
**Standard (Gen2):** Warehouses bring new hardware and software optimizations for most workloads that require more performance

### 2.2 Snowpark-Optimized Warehouse

Snowpark-Optimized Warehouses are designed for workloads that require larger memory and cache. They are many times used for memory intensive operations. it's mostly used for ML model building an training.

### 2.3 Adaptive Warehouse

Adaptive warehouses automatically scale to the needs of the workload. (automatically Scale the size of warehouse resources based on workload)

### 2.4 Interactive Warehouse

Interactive warehouses provide low-latency access to attached tables for analytical queries

**Note:** Snowpark workloads can also run on Standard Warehouses. A Snowpark-Optimized Warehouse is recommended when the workload benefits from additional memory.

## 3. Warehouse Sizes

Warehouse size determines the amount of compute resources available in each compute cluster.

Snowflake provides the X-Small to 6X-Large warehouse sizes:

| No. | Warehouse Size | Relative Compute Capacity |
|---|---|---:|
| 1 | X-Small (XS) | 1x |
| 2 | Small (S) | 2x |
| 3 | Medium (M) | 4x |
| 4 | Large (L) | 8x |
| 5 | X-Large (XL) | 16x |
| 6 | 2X-Large (2XL) | 32x |
| 7 | 3X-Large (3XL) | 64x |
| 8 | 4X-Large (4XL) | 128x |
| 9 | 5X-Large (5XL) | 256x |
| 10 | 6X-Large (6XL) | 512x |

**Important:**

- Larger warehouse sizes generally consume more credits.
- Increasing warehouse size provides more compute resources per cluster.
- Select warehouse size according to workload requirements.
- Always while running SQL query choose size according to your query or need.

## 4. Types of Warehouse Scaling

Scaling means increasing or decreasing compute resources according to workload requirements.

Snowflake supports two important scaling approaches.

### 4.1 Vertical Scaling (Scale Up)

Vertical scaling means increasing the size of an existing virtual warehouse.

**Example:**

```text
X-Small
   |
   v
Small
   |
   v
Medium
   |
   v
Large
```

**Working:**

1. Initially, create an X-Small warehouse.
2. Execute SQL queries.
3. If queries need more processing capacity, increase the warehouse size.
4. The same warehouse receives more compute resources.

**SQL Example:**

```sql
ALTER WAREHOUSE ETL_WH
SET WAREHOUSE_SIZE = 'MEDIUM';
```

**When to use:**
- Slow-running queries.
- Heavy data transformations.
- Large processing workloads.
- Queries requiring more compute capacity.

### 4.2 Horizontal Scaling (Scale Out)

Horizontal scaling means adding multiple compute clusters to a Multi-Cluster Warehouse.

**Example:**

```text
              ANALYTICS_WH
                    |
          ---------------------
          |         |         |
       Cluster-1 Cluster-2 Cluster-3
```

**Working:**

1. Initially, create a warehouse with one cluster.
2. Multiple users start executing queries.
3. Query concurrency increases.
4. Additional clusters can start automatically.
5. Additional clusters provide more compute capacity for concurrent workloads.

**When to use:**
- Multiple users executing queries.
- High query concurrency.
- Reducing query queuing.
- Workloads with changing user demand.

### 4.3 Difference Between Vertical and Horizontal Scaling

| Vertical Scaling | Horizontal Scaling |
|---|---|
| Scale Up | Scale Out |
| Increases warehouse size | Increases cluster count |
| More compute resources per cluster | More independent compute clusters |
| Helps with heavy queries | Helps with query concurrency |
| Example: XS to Medium | Example: 1 to 3 clusters |

**Remember:**

Vertical Scaling = Increase Size.

Horizontal Scaling = Increase Clusters.

## 5. Multi-Cluster Warehouse

A Multi-Cluster Warehouse is a virtual warehouse that can contain multiple compute clusters.
It is mainly used to handle changing workloads and high query concurrency.

By default, a virtual warehouse has one compute cluster.

A Multi-Cluster Warehouse allows Snowflake to start additional clusters according to the configured settings.
All clusters belong to the same virtual warehouse and can access the same centralized storage.

### Important Multi-Cluster Parameters

| Parameter | Description |
|---|---|
| MIN_CLUSTER_COUNT | Minimum number of clusters |
| MAX_CLUSTER_COUNT | Maximum number of clusters |
| SCALING_POLICY | Controls automatic cluster scaling |
| WAREHOUSE_SIZE | Size of each cluster |

### Multi-Cluster Operating Modes

Snowflake supports two operating modes.

#### A. Maximized Mode

In Maximized Mode, minimum and maximum cluster counts are equal and greater than one.

**Example:**

```sql
MIN_CLUSTER_COUNT = 3
MAX_CLUSTER_COUNT = 3
```

**Working:**

- Snowflake starts all three clusters when the warehouse starts.
- All configured clusters remain available while the warehouse is running.
- Resources are provisioned in advance.

**Use case:** Workloads with consistently high query concurrency.

#### B. Auto-Scale Mode

In Auto-Scale Mode, the minimum cluster count is less than the maximum cluster count.

**Example:**

```sql
MIN_CLUSTER_COUNT = 1
MAX_CLUSTER_COUNT = 3
```

**Working:**

1. Initially, one cluster starts.
2. When query concurrency increases, Snowflake can start additional clusters.
3. When workload decreases, Snowflake can shut down additional clusters.
4. The warehouse operates between one and three clusters.

**Use case:** Workloads with changing query concurrency.

### Maximized vs Auto-Scale

| Maximized Mode | Auto-Scale Mode |
|---|---|
| Fixed cluster count while running | Dynamic cluster count |
| MIN = MAX | MIN less than MAX |
| All configured clusters start | Additional clusters start when required |
| Suitable for steady high demand | Suitable for fluctuating demand |

## 6. Multi-Cluster Scaling Policies

Scaling policies decide how Snowflake starts and shuts down additional clusters in Auto-Scale Mode.

Snowflake supports two scaling policies.

### 6.1 Standard Policy

Standard policy prioritizes reducing query queuing and maintaining responsiveness.

**Working:**
- Snowflake starts additional clusters quickly when query demand increases.
- It prioritizes query performance and reducing query queuing.
- **It checks query queu time if it is more than 20 seconds then it will add clusters.**

**Use case:** Applications where query response time and concurrency are important.

### 6.2 Economy Policy

Economy policy prioritizes conserving/saving credits.

**Working:**
- Snowflake tries to use existing clusters before starting additional clusters.
- It starts another cluster when the existing capacity is insufficient for a sustained period.
- **It checks query queu time if it is more than 6 minutes then it will add clusters**
- Helps reduce unnecessary compute consumption.

**Use case:** Workloads where cost optimization is more important than immediate scaling.

**Important:** Scaling policies apply to Auto-Scale Mode, not Maximized Mode.

## 7. Advanced Warehouse Settings

### 7.1 Auto Suspend

Auto Suspend automatically suspends a warehouse after a specified period of inactivity.

**Example:**

```sql
AUTO_SUSPEND = 60
```

Meaning: Snowflake automatically suspends the warehouse after approximately 60 seconds of inactivity.

**Benefit:** Prevents unnecessary compute credit consumption.

### 7.2 Auto Resume

Auto Resume automatically resumes a suspended warehouse when a query needs it.

**Example:**

```sql
AUTO_RESUME = TRUE
```

**Benefit:** Users do not need to manually start the warehouse every time.

### 7.3 Initially Suspended

This setting determines whether a newly created warehouse starts in a suspended state.

**Example:**

```sql
INITIALLY_SUSPENDED = TRUE
```

**Benefit:** The warehouse does not start consuming compute credits immediately after creation.

### 7.4 Query Acceleration Service (QAS)

Query Acceleration Service helps improve the performance of eligible queries by offloading portions of query processing.

**Example:**

```sql
ENABLE_QUERY_ACCELERATION = TRUE
```

You can also configure the maximum scale factor.

```sql
ALTER WAREHOUSE ETL_WH
SET
    ENABLE_QUERY_ACCELERATION = TRUE
    QUERY_ACCELERATION_MAX_SCALE_FACTOR = 8;
```

### 7.5 Statement Timeout

Controls the maximum time a SQL statement can run before Snowflake cancels it.

**Example:**

```sql
STATEMENT_TIMEOUT_IN_SECONDS = 3600
```

Meaning: The statement timeout is set to one hour.
