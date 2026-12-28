# Warehouse Creation Using SQL Commands

We can create and manage warehouses using SQL commands.

## 1.1 Create Standard Warehouse

```sql
CREATE WAREHOUSE ETL_WH
WITH
    WAREHOUSE_TYPE = 'STANDARD'
    WAREHOUSE_SIZE = 'XSMALL'
    AUTO_SUSPEND = 60
    AUTO_RESUME = TRUE
    INITIALLY_SUSPENDED = TRUE;
```

## 1.2 Create Snowpark-Optimized Warehouse

```sql
CREATE WAREHOUSE SNOWPARK_WH
WITH
    WAREHOUSE_TYPE = 'SNOWPARK-OPTIMIZED'
    WAREHOUSE_SIZE = 'MEDIUM'
    AUTO_SUSPEND = 60
    AUTO_RESUME = TRUE
    INITIALLY_SUSPENDED = TRUE;
```

### 1.3 Perform Vertical Scaling

Initially, our warehouse is X-Small.

Increase the size to Medium.

```sql
ALTER WAREHOUSE ETL_WH
SET WAREHOUSE_SIZE = 'MEDIUM';
```

To increase the size to Large:

```sql
ALTER WAREHOUSE ETL_WH
SET WAREHOUSE_SIZE = 'LARGE';
```

## 1.4 Create Multi-Cluster Warehouse (Auto-Scale Mode)

```sql
CREATE WAREHOUSE ANALYTICS_WH
WITH
    WAREHOUSE_TYPE = 'STANDARD'
    WAREHOUSE_SIZE = 'XSMALL'
    MIN_CLUSTER_COUNT = 1
    MAX_CLUSTER_COUNT = 3
    SCALING_POLICY = 'STANDARD'
    AUTO_SUSPEND = 60
    AUTO_RESUME = TRUE
    INITIALLY_SUSPENDED = TRUE;
```

Snowflake can automatically scale between one and three clusters according to workload requirements.

### 1.5 Create Multi-Cluster Warehouse (Maximized Mode)

```sql
CREATE WAREHOUSE REPORTING_WH
WITH
    WAREHOUSE_TYPE = 'STANDARD'
    WAREHOUSE_SIZE = 'SMALL'
    MIN_CLUSTER_COUNT = 3
    MAX_CLUSTER_COUNT = 3
    AUTO_SUSPEND = 60
    AUTO_RESUME = TRUE
    INITIALLY_SUSPENDED = TRUE;
```

Because MIN_CLUSTER_COUNT and MAX_CLUSTER_COUNT are equal, this warehouse operates in Maximized Mode.

### 1.6 Change Maximum Cluster Count

```sql
ALTER WAREHOUSE ANALYTICS_WH
SET MAX_CLUSTER_COUNT = 5;
```

Now the warehouse can scale up to five clusters.

### 1.7 Change Scaling Policy

```sql
ALTER WAREHOUSE ANALYTICS_WH
SET SCALING_POLICY = 'ECONOMY';
```

The warehouse now uses the Economy scaling policy.

### 1.8 Configure Auto Suspend and Auto Resume

```sql
ALTER WAREHOUSE ETL_WH
SET
    AUTO_SUSPEND = 60
    AUTO_RESUME = TRUE;
```

### 1.9 Configure Statement Timeout (Good Practice)

```sql
ALTER WAREHOUSE ETL_WH
SET STATEMENT_TIMEOUT_IN_SECONDS = 1800;
```

### 1.10 Configure Queued Timeout

```sql
ALTER WAREHOUSE ETL_WH
SET STATEMENT_QUEUED_TIMEOUT_IN_SECONDS = 300;
```

### 1.11 Configure Query Acceleration

```sql
ALTER WAREHOUSE ETL_WH
SET
    ENABLE_QUERY_ACCELERATION = TRUE
    QUERY_ACCELERATION_MAX_SCALE_FACTOR = 8;
```
