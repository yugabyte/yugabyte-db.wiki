In this tutorial you’ll learn how to use YugaByte DB’s PostgreSQL-compatible YSQL interface to query data from the Northwind sample database using SELECT, FROM, ORDER BY, LIMIT and other basic clauses and operators. For detailed information concerning specific clauses or operators, please refer to the official [PostgreSQL documentation](https://www.postgresql.org/docs/).

To start, make sure you have all the necessary [prerequisites](https://github.com/YugaByte/yugabyte-db/wiki/YSQL-Tutorial:-Prerequisites) and have logged into the YSQL shell.fetch

_**Note:** These instructions last tested with YugaByte DB 1.3_

Let's begin!

## SELECT

**SELECT data from one column**

In this exercise we will select all the data in the _company\_names_ column from the _customers_ table.

```
select company_name from customers;
```
_The query should return 91 rows._

**SELECT data from multiple columns**

In this exercise we will select all the data in three columns from the _employees_ table.

```
select employee_id,first_name,last_name,birth_date from employees;
```
_The query should return 9 rows._

**SELECT data from all the columns and rows in a table**

In this exercise we will select all the data, from all columns in the _order_details_ table.

```
select * from order_details;
```
_The query should return 2155 rows._

**SELECT with an expression**

In this exercise we will combine the _first\_name_ and _last\_name columns_ to give us full names, along with their titles from the _employees_ table.

```
select first_name || '' || last_name as full_name,title from employees;
```
_The query should return 9 rows._

**SELECT with an expression, but without a FROM clause**

In this exercise we will use an expression, but omit specifying a table because it doesn't require one.

```
SELECT 5 * 3 AS result;
```
_The query should return 1 row with a result of 15._

**SELECT with a column alias**

In this exercise we will use the alias _title_ for the _contact_title_ column and output all the rows.

```
SELECT contact_title AS title FROM customers;
```

_The query should return 91 rows._

**SELECT with a table alias**

In this exercise we will use the alias _details_ for the _order_\__details_ table and output all the rows.

```
SELECT product_id, discount FROM order_details AS details;
```

_The query should return 2155 rows._

## ORDER BY

**SELECT with an ascending ORDER BY**

In this exercise we sort _employees_ by _first\_name_ in ascending order.

```
SELECT first_name,
       last_name,
       title,
       address,
       city
FROM employees
ORDER BY first_name ASC;
```

_The query should return 9 rows._

**SELECT with an descending ORDER BY**

In this exercise we sort _employees_ by _first\_name_ in descending order.

```
SELECT first_name,
       last_name,
       title,
       address,
       city
FROM employees
ORDER BY first_name DESC;
```

_The query should return 9 rows._

**SELECT with a ascending and descending ORDER BYs**

In this exercise we sort _employees_ by _first\_name_ in ascending order and then by last name in descending order.

```
SELECT first_name,
       last_name
FROM employees
ORDER BY first_name ASC,
         last_name DESC;
```

_The query should return 9 rows_

## SELECT DISTINCT

**SELECT with DISTINCT on one column**

In this exercise we query the _orders_ table and return only the distinct values in the _order\_id_ column.

```
SELECT DISTINCT order_id
FROM orders;
```

_The query should return 830 rows_

**SELECT with DISTINCT including multiple columns**

In this exercise we query the _orders_ table and return only the distinct values based on combining the specified columns.

```
SELECT DISTINCT order_id,
                customer_id,
                employee_id
FROM orders;
```

_The query should return 830 rows_

**SELECT with DISTINCT ON expression**

In this exercise we query the _orders_ table and ask to keep just the first row of each group of duplicates.

```
SELECT DISTINCT ON (employee_id)employee_id AS id_number,
                   customer_id
FROM orders
ORDER BY id_number,
         customer_id;
```

_The query should return 9 rows_

## WHERE

**WHERE clause with an equal = operator**

In this exercise we'll query the _orders_ table and return just the rows that equal the _employee\_id_ of 8.

```
SELECT order_id,
       customer_id,
       employee_id,
       order_date
FROM orders
WHERE employee_id=8;
```

_This query should return 104 rows._

**WHERE clause with an AND operator**

In this exercise we'll query the _orders_ table and return just the rows that have an _employee\_id_ of 8 and a _customer\_id_ equal to "FOLKO".

```
SELECT order_id,
       customer_id,
       employee_id,
       order_date
FROM orders
WHERE employee_id=8
  AND customer_id= 'FOLKO';
```

_This query should return 6 rows._

**WHERE clause with an OR operator**

In this exercise we'll query the _orders_ table and return just the rows that have an _employee\_id_ of 2 or 1.

```
SELECT order_id,
       customer_id,
       employee_id,
       order_date
FROM orders
WHERE employee_id=2
  OR employee_id=1;
```

_This query should return 219 rows._

**WHERE clause with an IN operator**

In this exercise we'll query the _order\_ details_ table and return just the rows with an _order\_id_ of 10360 or 10368.

```
SELECT *
FROM order_details
WHERE order_id IN (10360,
                   10368);
```

_This query should return 9 rows._

**WHERE clause with a LIKE operator**

In this exercise we'll query the _customers_ table and return just the rows that have a _company_name_ that starts with the letter "F".

```
SELECT customer_id,
       company_name,
       contact_name,
       city
FROM customers
WHERE company_name LIKE 'F%';
```

_This query should return 8 rows._

**WHERE clause with a BETWEEN operator**

In this exercise we'll query the _orders_ table and return just the rows that have an _order\_id_ between 10,985 and 11,000.

```
SELECT order_id,
       customer_id,
       employee_id,
       order_date,
       ship_postal_code
FROM orders
WHERE order_id BETWEEN 10985 AND 11000;
```

_This query should return 16 rows._

**WHERE clause with a not equal <> operator**

In this exercise we'll query the _employees_ table and return just the rows where the _employee\_id_ is not eqal to "1".

```
SELECT first_name,
       last_name,
       title,
       address,
       employee_id
FROM employees
WHERE employee_id <> 1;
```

_This query should return 8 rows._

## LIMIT

**SELECT with a LIMIT clause**

In this exercise we'll query the _products_ table and return just the first 12 rows.

```
SELECT product_id,
       product_name,
       unit_price
FROM products
LIMIT 12;
```

_This query should return 12 rows._

**SELECT with LIMIT and OFFSET clauses**

In this exercise we'll query the _products_ table and skip the first 4 rows before selecting the next 12.

```
SELECT product_id,
       product_name,
       unit_price
FROM products
LIMIT 12
OFFSET 4;
```

_This query should return 12 rows._

**SELECT with LIMIT and ORDER BY clauses**

In this exercise we'll query the _products_ table, order the results in a descending order by _product\_id_ and limit the rows returned to 12.

```
SELECT product_id,
       product_name,
       unit_price
FROM products
ORDER BY product_id DESC
LIMIT 12;
```

_This query should return 12 rows._

## FETCH

**SELECT with FETCH and ORDER BY clauses**

In this exercise we'll query the _customers_ table and order the results by _company\_name_ in ascending order, while limiting the rows returned to 7.

```
SELECT customer_id,
       company_name,
       contact_name,
       contact_title
FROM customers
ORDER BY company_name ASC FETCH NEXT 7 ROWS ONLY;
```

_This query should return 7 rows._

**SELECT with FETCH, OFFSET and ORDER BY clauses**

In this exercise we'll query the _customers_ table and order the results by _company\_name_ in ascending order, while limiting the rows returned to the 7 that come after the first 2.

```
SELECT customer_id,
       company_name,
       contact_name,
       contact_title
FROM customers
ORDER BY company_name ASC
OFFSET 2 FETCH NEXT 7 ROWS ONLY;
```

_This query should return 7 rows._

## IN

**SELECT with an IN clauses**

In this exercise we will query the _shippers_ table and return only the rows that have a _shipper\_id_ of 1, 2, 3 or 4.

```
SELECT *
FROM shippers
WHERE shipper_id IN (1,2,3,4);
```

_This query should return 4 rows_

**SELECT with a NOT IN clause**

In this exercise we will query the _shippers_ table and return all the rows, except those that have a _shipper\_id_ of 3 or 4.

```
SELECT *
FROM shippers
WHERE shipper_id NOT IN (3,4);
```

_This query should return 4 rows_

**SELECT with an IN clause in a subquery**

In this exercise we will query the _orders_ table and return all the rows using a subquery to find all the orders who have an _order\_date_ of 1998-05-06.

```
SELECT
   customer_id
FROM
   orders
WHERE
   CAST (order_date AS DATE) = '1998-05-06';
```

_This query should return 4 rows_

## BETWEEN

**SELECT with BETWEEN**

In this exercise we will query the _products_ table and find all the products who have a _product\_id_ between 10 and 20.

```
SELECT product_id,
       product_name,
       quantity_per_unit
FROM products
WHERE product_id BETWEEN 10 AND 20
```

_This query should return 11 rows_

**SELECT with NOT BETWEEN**

In this exercise we will query the _products_ table and find all the products who have a _product\_id_ that is not between 10 and 20.

```
SELECT product_id,
       product_name,
       quantity_per_unit
FROM products
WHERE product_id NOT BETWEEN 10 AND 20
```

_This query should return 66 rows_

## LIKE

**SELECT with a LIKE operator**

In this exercise we will query the _products_ table and find all the products whose names have the letter C in them.

```
SELECT product_id,
       product_name,
       quantity_per_unit
FROM products
WHERE product_name LIKE '%C%'
```

_This query should return 17 rows_

**SELECT with a LIKE operator using % and \_**

In this exercise we will query the _products_ table and find all the products whose names have a single character before the letter E appears in them.

```
SELECT product_id,
       product_name,
       quantity_per_unit
FROM products
WHERE product_name LIKE '_e%'
```

_This query should return 5 rows_

**SELECT with a NOT LIKE operator**

In this exercise we will query the _products_ table and find all the products whose names do not start with the letter C.

```
SELECT product_id,
       product_name,
       quantity_per_unit
FROM products
WHERE product_name NOT LIKE 'C%'
```

_This query should return 68 rows_

**SELECT with an ILIKE operator**

In this exercise we will query the _products_ table using the ILIKE operator (which acts like the LIKE operator) to find the products that have the letter C in them. In addition, the ILIKE operator matches value case-insensitively.

```
SELECT product_id,
       product_name,
       quantity_per_unit
FROM products
WHERE product_name ILIKE '%C%'
```

_This query should return 37 rows_

## IS NULL

**SELECT with a IS NULL operator**

In this exercise we will query the _customers_ table and find all the customers who do not have a region assigned to them.

```
SELECT contact_name,
       contact_title,
       city,
       country,
       region
FROM customers
WHERE region IS NULL;
```

_This query should return 60 rows_

**SELECT with a IS NOT NULL operator**

In this exercise we will query the _customers_ table and find all the customers who do have a region assigned to them.

```
SELECT contact_name,
       contact_title,
       city,
       country,
       region
FROM customers
WHERE region IS NOT NULL;
```

_This query should return 31 rows_

## GROUP BY

**SELECT with a GROUP BY**

In this exercise we will query the _products_ table and group the results by _product\_id_, then _product\_name_, and finally _unit\_price_.

```
SELECT product_id,
       product_name,
       unit_price
FROM products
GROUP BY product_id,
         product_name,
         unit_price;
```

_This query should return 77 rows_

**SELECT with a GROUP BY and a function**

In this exercise we will query the _orders_ table and group the results by _employee\_id_, while only returning the total counts of _order\_id_.

```
SELECT count(order_id),
       employee_id
FROM orders
GROUP BY employee_id;
```

_This query should return 9 rows_

## HAVING

**SELECT with a HAVING clause**

In this exercise we will query the _products_ table, group the results and return only those that have a _category\_id_ of "5".

```
SELECT product_id,
       product_name,
       unit_price,
       category_id
FROM products
GROUP BY product_id,
         product_name,
         unit_price,
         category_id
HAVING category_id=5;
```

_This query should return 7 rows_

**SELECT with a HAVING clause and a function**

In this exercise we will query the _products_ table, group the results and return only those _unit\_price_ when multiplied by _units\_in\_stock_ is greater than $2800.

```
SELECT product_name,
       sum(unit_price * units_in_stock),
       units_in_stock
FROM products
GROUP BY product_name,
         unit_price,
         units_in_stock
HAVING unit_price * units_in_stock > 2800;
```

_This query should return 7 rows_

**SELECT with a HAVING clause and COUNT**

In this exercise we will query the _products_ table, group the results and return only those _unit\_price_ greater than 28.

```
SELECT product_name,
       sum(unit_price) units_in_stock
FROM products
GROUP BY product_name,
         unit_price,
         units_in_stock
HAVING unit_price > 28
```

_This query should return 26 rows_

**SELECT with a HAVING clause and a less than operator**

In this exercise we will query the _products_ table, group the results and return only those whose _category\_id_ is less than 4.

```
SELECT product_id,
       product_name,
       unit_price,
       category_id
FROM products
GROUP BY product_id,
         product_name,
         unit_price,
         category_id
HAVING category_id < 4;
```

_This query should return 37 rows_

## UNION

**SELECT with a UNION**

In this exercise we will query the _suppliers_ and _customers_ table and combine the result sets while removing duplicates it finds.

```
SELECT company_name
FROM suppliers
UNION
SELECT company_name
FROM customers;
```

_This query should return 120 rows_

**SELECT with a UNION ALL**

In this exercise we will query the _suppliers_ and _customers_ tables and combine the result sets without removing duplicates if they exist.

```
SELECT company_name
FROM suppliers
UNION ALL
SELECT company_name
FROM customers;
```

_This query should return 120 rows_

**SELECT with a UNION and ORDER BY**

In this exercise we will query the _suppliers_ and _customers_ tables, combine the result sets without removing duplicates if they exist and ordering them in descending order.

```
SELECT company_name
FROM suppliers
UNION ALL
SELECT company_name
FROM customers
ORDER BY company_name DESC
```

_This query should return 120 rows_

## INTERSECT

**SELECT with an INTERSECT**

In this exercise we will query the _orders_ and _country_ tables and return the result sets that are found in both tables.

```
SELECT ship_country
FROM orders INTERSECT
SELECT country
FROM suppliers;
```

_This query should return 12 rows_

**SELECT with an INTERSECT AND ORDER BY**

In this exercise we will query the _orders_ and _country_ tables, return the result sets that are found in both tables and oder them by _ship\_country_.

```
SELECT ship_country
FROM orders INTERSECT
SELECT country
FROM suppliers
ORDER BY ship_country;
```

_This query should return 12 rows_

## EXCEPT

**SELECT with an EXCEPT**

In this exercise we will query the _orders_ and _country_ tables and return the distinct rows from the first query that are not in the output of the second.

```
SELECT ship_country
FROM orders
EXCEPT
SELECT country
FROM suppliers;
```

_This query should return 9 rows_

## GROUPING SETS

**SELECT with a GROUP BY and GROUPING SETS**

In this exercise we will query the _suppliers_ table and group the _number\_of\_people_ results into _city_, _country_ and _contact\_title_ sets.

```
SELECT contact_title,
       count(contact_title) AS number_of_people,
       city,
       country
FROM suppliers
GROUP BY GROUPING
SETS (city,
      country,
      contact_title);
```

_This query should return 60 rows_

## CUBE

**SELECT with a GROUP BY and CUBE**

In this exercise we will query the _products_ table, group the results and then generate multiple grouping sets from the results.

```
SELECT product_id, supplier_id, product_name, 
       SUM(units_in_stock)
FROM products
GROUP BY product_id, cube(product_id, supplier_id)
```

_This query should return 154 rows_

**SELECT with a GROUP BY and a partial CUBE**

In this exercise we will query the _products_ table, group the results and then generate a subset of grouping sets from the results.

```
SELECT product_id, supplier_id, product_name, 
       SUM(units_in_stock)
FROM products
GROUP BY product_id, cube(supplier_id)
```

_This query should return 200 rows_

## ROLLUP

**SELECT with a GROUP BY and ROLLUP**

In this exercise we will query the _products_ table, group the results by _product\_id_ and then generate multiple grouping sets from the results using ROLLUP.

```
SELECT product_id,
       supplier_id,
       product_name,
       SUM(units_in_stock)
FROM products
GROUP BY product_id, ROLLUP(supplier_id, product_id);
```

_This query should return 154 rows_

**SELECT with a GROUP BY and PARTIAL ROLLUP**

In this exercise we will query the _products_ table, group the results by _product\_id_ and then generate multiple grouping sets from the results using ROLLUP.

```
SELECT product_id,
       supplier_id,
       product_name,
       SUM(units_in_stock)
FROM products
GROUP BY product_id,
         ROLLUP(supplier_id);
```

_This query should return 154 rows_

## SUBQUERY

**SELECT with a Subquery and an IN operator**

In this exercise we will query the _products_ table and specify a subquery in the WHERE clause which limits the results to those who have a _supplier\_id_ greater than 5.

```
SELECT product_id,
       product_name,
       unit_price
FROM products
WHERE unit_price >
    (SELECT avg(unit_price)
     FROM products
     WHERE supplier_id > 5)
```

_This query should return 25 rows_

**SELECT with a Subquery and an IN operator**

In this exercise we will query the _products_ table and specify a subquery in the WHERE clause which limits the results to those who have a _quantity_ greater than 100.

```
SELECT product_id,
       product_name,
       quantity_per_unit
FROM products
WHERE product_id IN
    (SELECT product_id
     FROM order_details
     WHERE quantity > 100)
```

_This query should return 12 rows_

**SELECT with a Subquery and an EXISTS operator**

In this exercise we will query the _customers_ table and specify a subquery in the WHERE clause which limits the results to those who EXIST in both the _customers_ and _suppliers_ tables.

```
SELECT company_name,
       contact_name,
       phone,
       fax
FROM customers
WHERE EXISTS
    (SELECT a.country,
            b.country
     FROM customers AS a,
          suppliers AS b
     WHERE a.country=b.country)
```

_This query should return 12 rows_

## ANY

**SELECT with a Subquery and an IN operator**

In this exercise we will query the _products_ table and specify a subquery in the WHERE clause which limits the results to _suppliers_ from 'Japan'.

```
SELECT product_name
FROM products
WHERE supplier_id=any
    (SELECT supplier_id
     FROM suppliers
     WHERE country='Japan');
```

_This query should return 6 rows_

## ALL

**SELECT with an ALL Operator**

In this exercise we will query the _products_ table and specify a subquery in the WHERE clause which limits the results to _suppliers_ with a _supplier\_id_ of 7.

```
SELECT product_name,
       product_id,
       supplier_id
FROM products
WHERE supplier_id=all
    (SELECT supplier_id
     FROM suppliers
     WHERE supplier_id=7);
```

_This query should return 5 rows_

## INSERT

**INSERT one row**

In this exercise we will insert one row into the _shippers_ table.

```
INSERT INTO shippers
VALUES (7, 'UPS', '(800) 888-8888');
```

_This query should insert 1 row_

**INSERT multiple rows**

In this exercise we will insert multiple rows into the _shippers_ table.

```
INSERT
	INTO
	shippers (shipper_id,
	company_name,
	phone)
VALUES (9,'United Postal Service','(800) 888-8889'),
       (10,'Le Poste','(800) 888-8810'),
       (11,'Deutsche Post','(800) 888-8811'),
       (12,'Royal Mail','(800) 888-8812');
```

_This query should insert 4 rows_

**INSERT with a DEFAULT value**

In this exercise we will first ALTER the _shippers_ table to have defauly values on several columns. Next, we'll INSERT data into the table making use of the default values.

```
ALTER TABLE shippers
ALTER phone
SET DEFAULT '+978 93937650'

ALTER TABLE shippers
ALTER company_name
SET DEFAULT 'Adidas Sports'

ALTER TABLE shippers
ALTER shipper_id
SET DEFAULT 10

INSERT INTO shippers (shipper_id, company_name, phone)
VALUES ('15','Nelson Technologies', DEFAULT);
INSERT INTO shippers (shipper_id, company_name, phone)
VALUES (DEFAULT, 'Amazon', '+91 968611321');
INSERT INTO shippers (shipper_id, company_name, phone)
VALUES ('43', DEFAULT, '+53 456558521');

```

_This query should insert 3 rows_

**INSERT with data from another table**

In this exercise we will insert multiple rows into the _shippers_ table by first selecting data from the _suppliers_ table.

```
INSERT INTO shippers
SELECT supplier_id,
       company_name,
       phone
FROM suppliers
WHERE supplier_id = 24
```

_This query should insert 1 row_

**INSERT with a RETURNING clause**

In this exercise we will insert a row into the _shippers_ table and return the last _shipper\_id_ .

```
INSERT INTO shippers (shipper_id, company_name, phone)
VALUES ('52', 'Flipkart', '+91 8861009134') RETURNING shipper_id;
```

_This query should insert and return 1 row_

## UPDATE

**UPDATE with a WHERE clause**

In this exercise we will update the _customers_ table with a new _company\_name_ where the _customer\_id_ equals FAMIA.

```
UPDATE customers
SET company_name='Family Agriculture'
WHERE customer_id='FAMIA';
```

_This query should update 1 row_

**UPDATE all rows in a table**

In this exercise we will update the _shippers_ table and set the phone number for all the companies to '1-999-999-9999'.

```
UPDATE shippers
SET phone='1-999-999-9999'
```

_This query should update 16 rows_

## DELETE

**DELETE with a WHERE clause**

In this exercise we will create a simple table, add values and delete a specific row.

```
CREATE TABLE employeestest (
    employee_id smallint not NULL,
    last_name character varying(20) NOT NULL,
    first_name character varying(10) NOT NULL
);

INSERT into employeestest
VALUES
	(1, 'Smith', 'Bill'),
	(2, 'McKay', 'Sally');

DELETE FROM employeestest WHERE employee_id = '1';
```

_This final query should delete 1 row_

**DELETE all rows**

In this exercise we will delete all the rows in the _employeestest_ table.

```
DELETE FROM employeestest;
```

_This query should delete all rows_

## EXISTS

**SELECT with an EXISTS Operator**

In this exercise we select data from the _customers_ table that meets the conditions of our subquery using the EXISTS operator.

```
SELECT company_name,
       contact_name,
       phone,
       fax
FROM customers
WHERE EXISTS
    (SELECT a.country,
            b.country
     FROM customers AS a,
          suppliers AS b
     WHERE a.country=b.country)
```

_This query should return 91 rows_

**SELECT with a NOT EXISTS Operator**

In this exercise we select data from the _customers_ table that meets the conditions of our subquery using the NOT EXISTS operator. From the result we can see that all countries are represented in the _customers_ and _suppliers_ tables.

```
SELECT company_name,
       contact_name,
       phone,
       fax
FROM customers
WHERE NOT EXISTS
    (SELECT a.country,
            b.country
     FROM customers AS a,
          suppliers AS b
     WHERE a.country=b.country);
```

_This query should return no rows_

**SELECT with EXISTS and NULL Operators**

In this exercise we select data from the _customers_ table that meets the conditions of our subquery using the EXISTS and NULL operators.

```
SELECT company_name,
       contact_name,
       phone,
       fax
FROM customers
WHERE EXISTS
    (SELECT NULL);
```

_This query should return 91 rows_

**SELECT with EXISTS and AND Operators**

In this exercise we select data from the _products_ table that meets the conditions of our subquery using the EXISTS and AND operators.

```
SELECT product_id,
       product_name,
       quantity_per_unit,
       unit_price
FROM products a
WHERE EXISTS
    (SELECT a.supplier_id,
            b.supplier_id
     FROM suppliers AS b
     WHERE a.supplier_id=b.supplier_id
       AND unit_price > 30)
```

_This query should return 24 rows_

**UPDATE with an EXISTS Operator**

In this exercise we UPDATE data in the _suppliers_ table that meets the conditions of our subquery using the EXISTS operator.

```
UPDATE products
SET product_name=
  (SELECT suppliers.company_name
   FROM suppliers
   WHERE products.product_id = suppliers.supplier_id)
WHERE EXISTS
    (SELECT 1
     FROM suppliers
     WHERE products.product_id = suppliers.supplier_id);
```

_This query should update 29 rows_

## UPSERT

**INSERT ON CONFLICT**

In this exercise we will insert data into the _customers_ table specifying that if there is a conflict on _customer_id_ to execute a DO UPDATE statement.

```
INSERT INTO customers
VALUES ('ALFKI', 'Alfreds Futterkiste Inc.', 'Maria Anders', 'Sales Representative', 'Obere Str. 57', 'Berlin', NULL, '12209', 'Germany', '030-0074321', '030-0076545') ON conflict (customer_id) DO
UPDATE
SET company_name = EXCLUDED.company_name;
```

_This statement should update one row_

## VIEWS

**Create a View**

In this exercise we will create a view using data from the _products_ table.

```
CREATE VIEW suppliers_by_id AS
SELECT product_id,
       product_name,
       supplier_id
FROM products
WHERE supplier_id > 5;
```
**Dropping a View**

In this exercise we will drop the view we just created.

```
DROP VIEW suppliers_by_id;
```

**Create an Updatable View**

In this exercise we will create an updatable view.

```
CREATE VIEW us_states_view AS
SELECT *
FROM us_states;

DELETE
FROM us_states_view
WHERE state_id > 4;
```
