In this tutorial, you’ll learn how to use YugaByte DB’s PostgreSQL-compatible YSQL interface to query data from a table using the SELECT and FROM clauses.

To start, make sure you have all the necessary [prerequisites](https://github.com/YugaByte/yugabyte-db/wiki/Prerequisites) and have logged into the YSQL shell.

Let's begin!

**SELECT data from one column**

```
select company_name from customers;
```

**SELECT data from multiple columns**

```
select employee_id,first_name,last_name,birth_date from employees;
```

**SELECT data from all the columns and rows in a table**

```
select * from order_details;
```

**SELECT with an expression**

```
select first_name || '' || last_name as full_name,title from employees;
```

**SELECT with an expression, but without a FROM clause**

```
SELECT 5 * 3 AS result;
```

_**Note:** YugaByte DB version tested in this tutorial - 1.3.0_