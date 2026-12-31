# Creating a table

Creating a table inside a database, giving every column a name and a data type, and viewing what you created.

## The command

sql
create table cust_data (cust_code int, cust_name varchar(50), amount money);


cust_data is the table name. Inside the brackets are the columns, each one a name followed by its data type:

| Column | Data type |
| --- | --- |
| cust_code | int |
| cust_name | varchar(50) |
| amount | money |

## No comma between a column name and its data type

It is cust_name varchar(50), with nothing between the name and the type. The commas separate one column from the next, and the statement ends with a semicolon.

## Viewing the table

sql
select * from cust_data


## Viewing a single column

If you want to see just one column:

sql
select cust_name from cust_data


This one is optional.

## Homework

Design a table with these columns:

| Name | Data type |
| --- | --- |
| cust_id | int |
| custname | varchar(50) |
| custaddress | varchar(100) |
| custphone | varchar(10) |

varchar(100) is used for text and numbers.
