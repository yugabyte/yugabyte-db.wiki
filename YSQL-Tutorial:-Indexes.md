In this tutorial you’ll learn how to use YugaByte DB’s PostgreSQL-compatible YSQL interface to query data and create database objects using the Northwind sample database. For detailed information concerning specific clauses or operators, please refer to the official [PostgreSQL documentation](https://www.postgresql.org/docs/).

To start, make sure you have all the necessary [prerequisites](https://github.com/YugaByte/yugabyte-db/wiki/YSQL-Tutorial:-Prerequisites) and have logged into the YSQL shell.fetch

_**Note:** These instructions last tested with YugaByte DB 2.0_

Let's begin!

## CREATE INDEX

**CREATE an INDEX on a table**

In this exercise we'll create an index on the _ORDERS_ table using the _employee\_id_ table.

```

CREATE INDEX "order_table_index" ON orders USING btree (employee_id);

```

## DROP INDEX

**DROP an INDEX on a table**

In this exercise we'll drop an index on the _ORDERS_ table.

```

DROP INDEX "order_table_index";

```

