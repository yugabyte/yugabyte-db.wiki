In this tutorial, you’ll learn how to use YugaByte DB’s PostgreSQL-compatible YSQL interface to query data from a table using the SELECT and FROM clauses.

To start, make sure you have all the necessary [prerequisites](https://github.com/YugaByte/yugabyte-db/wiki/Prerequisites) and have logged into the YSQL shell.

Let's begin!

**SELECT data from one column**

```
select company_name from customers;
```
_The query should return 91 rows._

**SELECT data from multiple columns**

```
select employee_id,first_name,last_name,birth_date from employees;
```
_The query should return 9 rows._

**SELECT data from all the columns and rows in a table**

```
select * from order_details;
```
_The query should return 2155 rows._

**SELECT with an expression**

```
select first_name || '' || last_name as full_name,title from employees;
```
_The query should return 9 rows._

**SELECT with an expression, but without a FROM clause**

```
SELECT 5 * 3 AS result;
```
_The query should return 1 row with a result of 15._

_**Note:** These instructions last tested with YugaByte DB 1.3_