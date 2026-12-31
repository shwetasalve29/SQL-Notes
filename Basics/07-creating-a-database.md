 # Creating a database

How to create a database from scratch, how a comment is written in front of a command, and how to check that it worked.


## The question

How do we create a database, and the table inside it? Which command creates any database?

The answer is create.

## Writing a comment

Three dashes in front of a line make it a comment, the same way an apostrophe does in VBA. The line is not run.

sql
--- create database zepto


Ctrl+N opens a new query window, which clears the command you were working on.

## The command

sql
create database zepto


create database stays the same and only the name changes. zepto is the name here. The two words are separated by a space, and pressing Enter between them also works.

## Checking that it worked

Refresh, then go back to the database pane. zepto will be in it.

## Going into the new database

Leave one space after the previous command, then:

sql
use zepto


Any database is entered with use.
