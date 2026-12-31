# Inserting data

Adding a row to a table, why the values follow the column order, and why an insert should be run only once.


## The command

sql
insert into cust_data values (101, 'saloni kumar', 25000)


## The values follow the column order

The values are written in the same order the columns were created: cust_code, then cust_name, then amount. Text goes inside single quotes, commas separate the values, and you can insert as much data as you want in one statement.

## Checking the insert

sql
select * from cust_data


Execute it.

## Saving the file

File, then Ctrl+S. The first time it opens Save As, so save it first.

## Run an insert only once

While inserting data, execute the statement only once. Running it twice inserts the same row twice.
