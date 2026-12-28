# Warehouse Creation. 

## Warehouse Creation Using Snowsight UI

Snowflake provides a graphical interface called Snowsight.

We can create, modify, monitor, suspend and delete warehouses through the UI.

### 1.1 Create Standard Warehouse Using UI

**Step 1: Login**

Log in to your Snowflake account.

**Step 2: Navigate to Warehouses**

Go to:

```text
Compute → Warehouses
```

**Step 3: Create Warehouse**

Click the `+ Warehouse` button.

**Step 4: Enter Warehouse Details**

Use the following configuration:

| Setting | Value |
|---|---|
| Warehouse Name | ETL_WH |
| Warehouse Type | Standard |
| Warehouse Size | X-Small |
| Auto Suspend | 60 seconds |
| Auto Resume | Enabled |
| Initially Suspended | Enabled |

**Step 5: Advanced Options**

Configure additional properties if required.

**Step 6: Create**

Click the Create Warehouse button.

Your ETL_WH warehouse is created.

### 1.2 Perform Vertical Scaling Using UI

1. Navigate to Compute → Warehouses.
2. Select ETL_WH.
3. Open the Edit option.
4. Find Warehouse Size.
5. Change X-Small to Medium.
6. Save your changes.

Now the warehouse has increased compute capacity.

### 1.3 Create Multi-Cluster Warehouse Using UI

**Step 1:** Navigate to Compute → Warehouses.

**Step 2:** Click + Warehouse.

**Step 3:** Enter the following details:

| Setting | Value |
|---|---|
| Warehouse Name | ANALYTICS_WH |
| Warehouse Type | Standard |
| Warehouse Size | X-Small |
| Minimum Clusters | 1 |
| Maximum Clusters | 3 |
| Auto Suspend | 60 seconds |
| Auto Resume | Enabled |

**Step 4: Configure Advanced Options**

Enable Multi-Cluster Warehouse.

**Step 5: Select Scaling Policy**

Choose Standard or Economy.

**Step 6: Create Warehouse**

Click Create Warehouse.

Your ANALYTICS_WH is now configured as a Multi-Cluster Warehouse.

Note: Multi-Cluster Warehouses require Enterprise Edition or higher.

