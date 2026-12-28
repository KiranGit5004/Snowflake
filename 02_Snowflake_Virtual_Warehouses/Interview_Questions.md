# Important Interview Questions

**Q1. What is a Virtual Warehouse in Snowflake?**

A Virtual Warehouse is a collection of compute resources such as CPU, memory and temporary storage used to execute SQL queries and data processing operations.

**Q2. What are the types of Virtual Warehouses?**

Standard Warehouse and Snowpark-Optimized Warehouse.

**Q3. What are the available warehouse sizes?**

X-Small, Small, Medium, Large, X-Large, 2X-Large, 3X-Large, 4X-Large, 5X-Large and 6X-Large.

**Q4. What is Vertical Scaling?**

Increasing the size of an existing warehouse to obtain more compute resources.

**Q5. What is Horizontal Scaling?**

Adding more compute clusters to a Multi-Cluster Warehouse.

**Q6. What is a Multi-Cluster Warehouse?**

A warehouse that can use multiple compute clusters to handle changing query concurrency.

**Q7. What are the two Multi-Cluster operating modes?**

Maximized Mode and Auto-Scale Mode.

**Q8. What is Maximized Mode?**

A mode in which minimum and maximum cluster counts are equal and greater than one.

**Q9. What is Auto-Scale Mode?**

A mode in which the minimum cluster count is less than the maximum cluster count, allowing Snowflake to add or remove clusters automatically.

**Q10. What is Auto Suspend?**

Automatically suspends a warehouse after a specified period of inactivity.

**Q11. What is Auto Resume?**

Automatically resumes a suspended warehouse when a query requires it.

**Q12. What are the scaling policies?**

Standard and Economy.

**Q13. What is the difference between Standard and Economy scaling policies?**

Standard prioritizes reducing query queuing, whereas Economy prioritizes conserving credits.

**Q14. Which Snowflake edition supports Multi-Cluster Warehouses?**

Enterprise Edition or higher.

**Q15. Does suspending a warehouse delete stored data?**

No. Suspending a warehouse stops compute activity but does not delete permanent stored data.

**Q16. Does increasing warehouse size improve concurrency?**

It increases compute capacity per cluster and can improve query performance, but adding clusters is generally the more direct approach to handling higher concurrency.
