In this tutorial you’ll learn how to use YugaByte DB’s PostgreSQL-compatible YSQL interface to query data from the Northwind sample database using a variety of JOINs. For detailed information concerning JOINs, please refer to the official [PostgreSQL documentation](https://www.postgresql.org/docs/).

To start, make sure you have all the necessary [prerequisites](https://github.com/YugaByte/yugabyte-db/wiki/YSQL-Tutorial:-Prerequisites) and have logged into the YSQL shell.fetch

_**Note:** These instructions last tested with YugaByte DB 1.3_

Let's begin!

## INNER JOIN

**SELECT with an INNER JOIN**

In this exercise we will query the _employees_ table using an _INNER JOIN_ with the _orders_ table.

```
SELECT DISTINCT employees.employee_id,
       employees.last_name,
       employees.first_name,
       employees.title
FROM employees
INNER JOIN orders ON employees.employee_id = orders.employee_id;
```
_The query should return 9 rows._
