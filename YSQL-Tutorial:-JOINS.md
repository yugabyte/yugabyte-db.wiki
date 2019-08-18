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

**SELECT with an INNER JOIN and ORDER BY**

In this exercise we will query the _employees_ table by using an _INNER JOIN_ with the _orders_ table and order the results by _product\_id_ in a descending order.

```
SELECT DISTINCT products.product_id,
                products.product_name,
                order_details.unit_price
FROM products
INNER JOIN order_details ON products.product_id = order_details.product_id
ORDER BY products.product_id DESC;
```
_The query should return 156 rows._

**SELECT with an INNER JOIN and WHERE clause**

In this exercise we will query the _products_ table by using an _INNER JOIN_ with the _order\_details_ table where the _product\_id_ equals 2.

```
SELECT DISTINCT products.product_id,
                products.product_name,
                order_details.order_id
FROM products
INNER JOIN order_details ON products.product_id = order_details.product_id
WHERE products.product_id = 2;
```
_The query should return 44 rows._

**SELECT with an INNER JOIN and three tables**

In this exercise we will query the _orders_ table by using an _INNER JOIN_ with the _customers_ and _employees_table.

```
SELECT customers.company_name,
       employees.first_name,
       orders.order_id
FROM orders
INNER JOIN customers ON customers.customer_id = orders.customer_id
INNER JOIN employees ON employees.employee_id = orders.employee_id;
```
_The query should return 830 rows._

## OUTER JOIN

**SELECT with a LEFT OUTER JOIN**

In this exercise we will query the _customers_ table using a _LEFT JOIN_ with the _orders_ table.

```
SELECT DISTINCT customers.company_name,
                customers.contact_name,
                orders.ship_region
FROM customers
LEFT JOIN orders ON customers.region = orders.ship_region
ORDER BY company_name DESC;
```
_The query should return 91 rows._

**SELECT with a LEFT OUTER JOIN with rows only from the left table**

In this exercise we will query the _customers_ table XXX.

```
TBD
```
_The query should return XX rows._

##

**SELECT with a RIGHT OUTER JOIN**

In this exercise we will query the _customers_ table using a _RIGHT JOIN_ with the _orders_ table.

```
SELECT DISTINCT customers.company_name,
                customers.contact_name,
                orders.ship_region
FROM customers
RIGHT JOIN orders ON customers.region = orders.ship_region
ORDER BY company_name DESC;
```
_The query should return 33 rows._

**SELECT with RIGHT OUTER JOIN**

In this exercise we will query _customers_ table using a _FULL OUTER JOIN_ on _orders_.

```
SELECT DISTINCT customers.company_name,
                customers.contact_name,
                orders.ship_region
FROM customers
RIGHT OUTER JOIN orders ON customers.region = orders.ship_region
ORDER BY company_name DESC;
```
_The query should return 33 rows._

**SELECT with FULL OUTER JOIN**

In this exercise we will query the _customers_ table using a FULL OUTER JOIN with the _orders_ table.

```
SELECT DISTINCT customers.company_name,
                customers.contact_name,
                orders.ship_region
FROM customers
FULL OUTER JOIN orders ON customers.region = orders.ship_region
ORDER BY company_name DESC;
```
_The query should return 93 rows._

**SELECT with FULL OUTER JOIN with only unique rows in both tables**

In this exercise we will query the _employees_ table using a _FULL OUTER JOIN_ on the _orders_ table using only the unique rows in each table.

```
SELECT DISTINCT employees.employee_id,
                employees.last_name,
                orders.customer_id
FROM employees
FULL OUTER JOIN orders ON employees.employee_id = orders.employee_id;
```
_The query should return 464 rows._

## SELF JOIN
**SELECT with a self JOIN**

In this exercise we will query the _orders_ table using a self _JOIN_.

```
SELECT a.employee_id AS employee_id_1,
       b.employee_id AS employee_id_2,
       a.customer_id
FROM orders a,
     orders b
WHERE a.employee_id <> b.employee_id
  AND a.customer_id=b.customer_id
ORDER BY a.employee_id;
```
_The query should return 8,704 rows._

## CROSS JOIN
**SELECT with a CROSS JOIN**

In this exercise we will query the _customers_ table using a _CROSS JOIN_ with the _suppliers_ table.

```
SELECT customers.customer_id,
       customers.contact_name,
       suppliers.company_name,
       suppliers.supplier_id
FROM customers
CROSS JOIN suppliers;
```
_The query should return 2,639 rows._

## NATURAL JOINs

**SELECT with a NATURAL INNER JOIN**

In this exercise we will query the _products_ table using a _NATURAL INNER JOIN_ with the _order\_details_ table.

```
SELECT DISTINCT products.product_id,
                products.product_name,
                order_details.unit_price
FROM products
NATURAL INNER JOIN order_details
ORDER BY products.product_id;
```
_The query should return 76 rows._

**SELECT with a NATURAL LEFT JOIN**

In this exercise we will query the _customers_ table using a _NATURAL LEFT JOIN_ with the _orders_ table.

```
SELECT DISTINCT customers.customer_id,
                customers.contact_name,
                orders.ship_region
FROM customers NATURAL
LEFT JOIN orders
ORDER BY customers.customer_id DESC;
```
_The query should return 91 rows._

**SELECT with a NATURAL RIGHT JOIN**

In this exercise we will query the _customers_ table using a _NATURAL RIGHT JOIN_ with the _orders_ table.

```
SELECT DISTINCT customers.company_name,
                customers.contact_name,
                orders.ship_region
FROM customers NATURAL
RIGHT JOIN orders
ORDER BY company_name DESC;
```
_The query should return 89 rows._



