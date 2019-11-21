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

In this exercise we will create a _HASH_ index on the _customers_ table using _company\_name_.

```
CREATE INDEX "customers_hash_index" ON customers USING HASH (company_name);
```

**CREATE UNIQUE INDEX on a single column**

In this exercise we will create a unique index on the _products_ table using _product\_id__.

```
CREATE UNIQUE INDEX "products_unique_index" ON products USING btree(product_id);
```

**CREATE UNIQUE INDEX on multiple columns**

In this exercise we will create a unique index on the _products_ table using _product\_id__ and _product\_name_.

```
CREATE UNIQUE INDEX "products_unique_index" ON products USING btree(product_id, product_name);
```

**CREATE INDEX with expression**

In this exercise we will create an index on the _shippers_ table using _company\_name_ and the _lower_ expression.

```
CREATE INDEX "shipper_expr_index" ON shippers USING btree (lower(company_name))
```
**CREATE a partial INDEX**

In this exercise we will create a partial index on the _orders_ table using only employee's whose ID is equal to 4.

```
CREATE INDEX "order_partial_index" ON orders USING btree (employee_id)
WHERE employee_id=4;
```

**CREATE a multicolumn INDEX with a WHERE clause**

In this exercise we will create a multicolumn index on the _products_ table where the _category\_id_ is greater than 2.

```
CREATE INDEX "products_index_multi_expr" ON products USING btree(product_id, product_name)
WHERE category_id > 2;
```