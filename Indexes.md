In this tutorial you’ll learn how to use YugaByte DB’s PostgreSQL-compatible YSQL interface to create and use Indexes using the Northwind sample database. For detailed information concerning Indexes, please refer to the official [PostgreSQL documentation](https://www.postgresql.org/docs/).

To start, make sure you have all the necessary [prerequisites](https://github.com/YugaByte/yugabyte-db/wiki/YSQL-Tutorial:-Prerequisites) and have logged into the YSQL shell.

_**Note:** These instructions last tested with YugaByte DB 2.0.1_

Let's begin!

## INDEXES

**CREATE INDEX**

In this exercise we will create an index on the _orders_ table using the _employee\_id_ column.

```
CREATE INDEX "order_table_index" ON orders USING btree (employee_id);
```

**DROP INDEX**

In this exercise we will drop the index _order\_table\_index_.

```
DROP INDEX "order_table_index";
```

**LIST INDEXES**

In this exercise we will list all the indexes in the database.

```
SELECT tablename,
       indexname,
       indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename,
         indexname;
```

**CREATE HASH INDEXES**

In this exercise we will create an _HASH_ index on the _customers_ table using _company_name_.

```
CREATE INDEX "customers_hash_index" ON customers USING HASH (company_name);
```
