# Warehouse Management Commands

### 2.1 Show All Warehouses

```sql
SHOW WAREHOUSES;
```

Displays available warehouses and their properties.

### 2.2 Describe Warehouse

```sql
DESC WAREHOUSE ETL_WH;
```

Displays warehouse configuration details.

### 2.3 Select Warehouse

```sql
USE WAREHOUSE ETL_WH;
```

Sets ETL_WH as the current warehouse for the session.

### 2.4 Check Current Warehouse

```sql
SELECT CURRENT_WAREHOUSE();
```

Returns the current session's warehouse.

### 2.5 Resume Warehouse

```sql
ALTER WAREHOUSE ETL_WH RESUME;
```

Starts a suspended warehouse.

### 2.6 Suspend Warehouse

```sql
ALTER WAREHOUSE ETL_WH SUSPEND;
```

Stops a running warehouse.

### 2.7 Rename Warehouse

```sql
ALTER WAREHOUSE ETL_WH
RENAME TO DATA_ENGINEERING_WH;
```

### 2.8 Drop Warehouse

```sql
DROP WAREHOUSE IF EXISTS ETL_WH;
```

Deletes the warehouse.

**Important:** Dropping a warehouse does not delete the permanent database tables or their stored data.