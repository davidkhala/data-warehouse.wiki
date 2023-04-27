A temporary result set available for use until the end of SQL script execution. 
- You can think of a CTE as a separate, smaller query within the larger query you’re building up.
  - like making a temporary [view](https://docs.getdbt.com/terms/view) that you can access throughout the rest of the query you are writing.
- Use CTEs by the `with` keyword

# implementation
- [Teradata](https://docs.teradata.com/r/Teradata-VantageTM-SQL-Data-Manipulation-Language/March-2019/Select-Statements/WITH-Modifier/Examples/Example-Common-Table-Expression)
- [IBM](https://www.ibm.com/support/pages/implementation-changes-shared-common-table-expressions)
- [MySQL](https://dev.mysql.com/doc/refman/8.0/en/with.html)
- [SQL Server]()
  - CTE first came with SQL server 2005
- [MySQL 8](https://dev.mysql.com/doc/refman/8.0/en/with.html)
# Tutorial
- https://www.tutorialspoint.com/sql/sql-common-table-expression.htm

# Limit
- CTE can only be referenced once by the recursive member.
- The number of columns in the CTE and the number of columns in the query must be the same.
- We cannot use the table variables and CTEs as parameters in a stored procedure.
- CTE members cannot use keyword clauses such as "distinguish," "group by," "have," "join," and so on.
- A CTE can be used in place of a view, but a CTE cannot be nested while views can.