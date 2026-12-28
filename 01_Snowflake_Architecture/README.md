# Snowflake

## Resource Under-Provisioning:

When a Database has insufficient resources, such as storage, compute or processing capacity to handel it's increasing workload it is called resouce under-provisioned.

- Example:
    Suppose a company has a traditional database with the following resources:
    - Storage: 10 GB
    - Compute: 2 GB 
    Initially, the database works properly because the amount of data and number of users are limited.

    But over time:
    1. Data volume increases.
    2. Data velocity increases.
    3. Number of users and queries increases.
    4. Storage starts filling up.
    5. CPU and memory become insufficient.
    6. Queries become slow, and some processes may fail or get stuck.
    The database administrator tries to resolve these problems by optimizing queries, cleaning unnecessary data, and increasing resources.

However, if the available resources are still insufficient, the database performance and availability issues occure.

This situation is called Resource Under-Provisioning.

## Resource Over-Provisioning:

When a company allocates more resources than its actual database requirements then it is called resource over-provisioning.

- Example:
    Suppose a company requires:
    - Storage: 25 GB
    - RAM: 8 GB
    But the company purchases and allocates:
    - Storage: 100 GB
    - RAM: 32 GB
    Initially, the database uses only a small portion of these resources.

The remaining resources stay unused, resulting in unnecessary infrastructure costs.

This situation is called Resource Over-Provisioning.

## Shared-Disk Architecture

Shared Disk Architecture is a database architecture in which multiple compute nodes access the same centralized storage system.

**Working:**
- Each node has its own CPU and memory.
- All nodes access the same shared storage.
- Multiple nodes can access the same data.

![Shared Disk Architecture](img/Shared-Disk-Architecture.jpg)

Example:
    Suppose Consider initially we only have 5 to 6 compute nodes they will work fine, But imagine instead of 5 to 6 nodes we have 400 nodes and all this nodes will try to read and write on the same shared storage then whole system will crashed because there is no way that 400 nodes can concurrently read and write on the limited storage DB.
    And that problem introduced second architecture called shared nothing architecture.

**Advantages:**
- Centralized data storage.
- Easy data sharing.
- No need to maintain separate permanent data copies for each node.

**Disadvantages:**
- Shared resources can become bottlenecks.
- Scaling can become challenging for heavy workloads.
- Storage infrastructure can become a single point of failure if not protected.

## Shared-Nothing Architecture

In Shared-Nothing architecture each compute node has its own CPU, memory, and storage and processes its assigned portion of the workload.

**Working:**
- Each node operates independently.
- Data is distributed across different nodes.
- Each node processes its assigned data.

![Shared Nothing Architecture](img/Shared-Nothing-Architecture.jpg)

 Example:
    Now suppose you have 400 nodes and storage they are computing something. let's consider may node1 want to communicate with node22 how they will do that.
    even do they create computer on top of that which will manage all this node it will be very time consuming and expensive. 

**Advantages:**
- Independent processing.
- Horizontal scalability.

**Disadvantages:**
- Data redistribution may be required.
- Managing distributed data can become complex.
- Coordination between nodes can be challenging.

# Snowflake Hybrid Architecture

The bottelneck of Shared disk architecture and shared nothing architecture seen by three data warehouseing expert Thierry, Benoit, & Marcin they founded Snowflake in 2012 to solve this complete problem. Their vision was to build a cloud-native data platform with independent storage and compute resources.
 
Snowflake uses a hybrid multi-cluster shared-data architecture which combine the advantages of both:
1) Shared-Disk-Architecture
2) Shared-Nothing-Architecture

**Main concept:**

Data is stored centrally, while multiple independent virtual warehouses access and process the same data.

The main purpose of this architecture is to provide high scalability, high perforemance, centralized data storage, & independent compute resourses.

### Snowflake Architecture Diagram

![Snowflake Hybrid Architecture](img/Snowflake-Hybrid-Architecture.jpg)

## 1. Database Storage Layer

The Database Storage Layer is responsible for storing permanent data in cloud storage.

**Working:**

1. Users load data into Snowflake.
2. Snowflake organizes the data into an optimized format.
3. Data is stored in compressed columnar format.
4. Tables are divided into small storage units called micro-partitions.
5. Multiple virtual warehouses can access the same centralized data.

We don't directly manage these storage files Snowflake manage their organization, compression, metadata, & storage.

**Important concepts:**

| Concept | Description |
|---|---|
| Columnar Storage | Stores data in a column-oriented format. |
| Micro-partitions | Automatically divides table data into small storage units. |
| Compression | Reduces the amount of storage required. |
| Metadata | Maintains information about stored data. |
| Automatic Management | Snowflake manages storage organization. |

**Example:**

Suppose an organization has an Employee table containing 10 lakh records.

Snowflake stores the data in its managed cloud storage infrastructure and organizes it into micro-partitions.

The data remains available even when a virtual warehouse is suspended.

## 2. Compute Layer

The Compute Layer is responsible for executing SQL queries and performing data processing operations.

Snowflake provides compute resources through **Virtual Warehouses**.

A virtual warehouse is a collection of compute resources such as:
- CPU
- Memory (RAM)
- Temporary storage

Important concepts:
    - Virtual warehouses
    - MPP (Massively Parallel Processing)
    - Independent compute
    - Horizontal scaling
    - Vertical scaling
    - Multi-cluster warehouses
    - Auto-suspend and auto-resume

One important point: Each warehouse is an independent compute cluster, but it does not own a separate permanent copy of the database.

## 3. Cloud Services Layer

The Cloud Services Layer acts as the brain of Snowflake architecture.

It manages and coordinates different activities across the storage and compute layers.

**Main responsibilities:**

| Component | Responsibility |
|---|---|
| Authentication | Verifies user identity. |
| Access Control | Checks user permissions. |
| Metadata Management | Maintains database and table metadata. |
| Query Parsing | Validates SQL syntax. |
| Query Optimization | Determines an efficient query execution plan. |
| Query Coordination | Coordinates query execution. |
| Infrastructure Management | Coordinates platform infrastructure. |

### Example:

Suppose a user executes the following SQL query:

```sql
SELECT *
FROM EMPLOYEE
WHERE SALARY > 50000;
```

**Working:**

1. Snowflake receives the SQL query.
2. Cloud Services checks user authentication.
3. It verifies access permissions.
4. The query is parsed and validated.(check syntax of query)
5. The query optimizer creates an execution plan.
6. The query is dispatched to the selected virtual warehouse.
7. The Compute Layer processes the data.
8. The result is returned to the user.

**Important:** Cloud Services coordinates query processing, but the actual data-intensive query execution happens in the Compute Layer.

## Important Interview Questions

### 1. Explain Snowflake Architecture?

Before explaining Snowflake architecture, I would like to explain the problems with traditional database systems.

In the traditional database era, companies mainly used databases such as SQL Server, Oracle and MySQL. Initially, everything worked properly. But as businesses grew, data volume, velocity and workload increased.

Traditional database infrastructure started facing two major resource-management problems: under-provisioning and over-provisioning. Under-provisioning means insufficient resources, which cause performance issues and failures. Over-provisioning means allocating more resources than required, resulting in unnecessary infrastructure costs.

To overcome these challenges, Snowflake was founded in 2012 by Benoit Dageville, Thierry Cruanes and Marcin Zukowski. Their vision was to build a cloud-native data platform with independent storage and compute resources.

To understand Snowflake's architecture, we first need to understand two concepts.

The first is Shared Disk Architecture, where multiple compute nodes access the same centralized storage. It provides centralized data management, but shared storage can become a bottleneck.

The second is Shared Nothing Architecture, where each compute node has its own CPU, memory and local resources. It provides independent processing and parallel execution, but managing and distributing data across nodes can become complex.

Snowflake combines the advantages of both architectures. This is called Hybrid Architecture.

In this architecture, Snowflake uses centralized cloud storage, following the Shared Disk concept, and independent MPP compute clusters, following the Shared Nothing concept.

This allows multiple virtual warehouses to access the same persistent data while processing their workloads independently.

Snowflake architecture consists of three major layers:

1. Database Storage Layer:

It stores data in centralized cloud storage. Snowflake automatically organizes data into compressed columnar formats and micro-partitions.

2. Compute Layer:

It uses virtual warehouses to execute SQL queries and process workloads. Each virtual warehouse has independent compute resources and can access the same centralized storage.

3. Cloud Services Layer:

It manages authentication, authorization, metadata, query parsing, query optimization and coordination.

Therefore, Snowflake provides scalable, flexible and cost-efficient data warehousing by separating storage and compute resources.

---

### 2. What is compute in snowflake?

Compute in Snowflake refers to the processing resources such as CPU and memory used to execute SQL queries and perform data transformations. Snowflake provides these resources through Virtual Warehouses, which can be scaled independently of storage.

- Compute = Processing
- Storage = Storing
- Virtual Warehouse = Compute Resources

---

**Q1. What is Snowflake architecture?**

Snowflake uses a hybrid, multi-cluster shared-data architecture that separates compute resources from centralized storage.

**Q2. How many main layers are present in Snowflake architecture?**

Three:
- Database Storage Layer
- Compute Layer
- Cloud Services Layer

**Q3. What is the Database Storage Layer?**

It stores data in managed cloud storage using compressed columnar formats and micro-partitions.

**Q4. What is the Compute Layer?**

It executes SQL queries and processes workloads using virtual warehouses.

**Q5. What is a Virtual Warehouse?**

A virtual warehouse is a collection of independent compute resources used to process SQL queries and data operations.

**Q6. What is the Cloud Services Layer?**

It manages authentication, access control, metadata, query parsing, optimization and coordination.

**Q7. Can multiple virtual warehouses access the same database?**

Yes. Multiple independent virtual warehouses can access the same centralized storage.

**Q8. What is MPP?**

MPP stands for Massively Parallel Processing. It allows multiple compute nodes to process workloads in parallel.

**Q9. What is the difference between vertical and horizontal scaling?**

Vertical scaling increases the size of a warehouse, whereas horizontal scaling increases the number of compute clusters in a multi-cluster warehouse.

**Q10. Why is Snowflake architecture called Hybrid Architecture?**

Because it combines centralized shared storage with independent compute resources, providing the benefits of both shared-data and independent-processing approaches.

---