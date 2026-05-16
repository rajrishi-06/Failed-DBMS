# Simple Custom DBMS

A simple custom Database Management System written in C++.

## Compilation

To compile the project, you can use g++:

```bash
g++ *.cpp -o main
```

Run the application:

```bash
./main
```

## Supported Commands

Here are the possible commands and how you can use them:

* **init [database_name]** - Initialize / Create a new database.
  * *Example*: `init mydb`
* **erase [database_name]** - Delete an entire database.
  * *Example*: `erase mydb`
* **enter [database_name]** - Use or switch to a specific database.
  * *Example*: `enter mydb`
* **make [table_name]** - Create a new table.
  * *Example*: `make students` (Prompts for schema usually, depending on implementation)
* **insert** - Insert a new row of data into a table.
* **show** - Show data or structure.
  * *Example*: `show table_name`
* **list** - List databases or tables.
* **choose [table_name]** - Use/select a specific table.
  * *Example*: `choose students`
* **describe** - Describe the schema of a table.
* **where / and / or / like** - Filters and conditions for queries.
* **commit** - Save the current transaction.
* **rollback** - Revert the current transaction.
* **exit** - Exit the DBMS program.

*Note: The exact syntax for commands like `insert`, `make`, `change`, and `del` may require providing attributes, column names, and row values according to the internal parser (`parser.cpp`).*
