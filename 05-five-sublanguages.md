# 5.1 The five sub-languages of SQL

The five groups that SQL commands are divided into, with the purpose and the commands of each.

SQL syntax is structurally broken into five sub-languages based on functional capacity.

## 5.2 The five, with their commands

| # | Sub-language | Full name | Primary purpose | Common commands |
| --- | --- | --- | --- | --- |
| 1 | DQL | Data Query Language | Fetching and viewing data from the database | SELECT |
| 2 | DML | Data Manipulation Language | Modifying, adding and removing row data | INSERT, UPDATE, DELETE |
| 3 | DDL | Data Definition Language | Creating, altering and dropping database structures | CREATE, ALTER, DROP |
| 4 | DCL | Data Control Language | Managing security, permissions and access levels | GRANT, REVOKE |
| 5 | TCL | Transaction Control Language | Managing multi step operations to guarantee data safety | COMMIT, ROLLBACK, SAVEPOINT |

## 5.3 The commands, grouped by sub-language

sql
-- DQL: fetching and viewing data from the database
SELECT

-- DML: modifying, adding and removing row data
INSERT
UPDATE
DELETE

-- DDL: creating, altering and dropping database structures
CREATE
ALTER
DROP

-- DCL: managing security, permissions and access levels
GRANT
REVOKE

-- TCL: managing multi step operations to guarantee data safety
COMMIT
ROLLBACK
SAVEPOINT


Each sub-language keeps to its own job: DQL reads, DML changes the rows, DDL changes the structure, DCL changes who is allowed to do what, and TCL decides whether a set of changes is kept.
