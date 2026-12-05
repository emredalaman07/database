# In-Memory Database Engine (Python)

A command-driven in-memory relational database engine written in Python using only the standard library (`sys`, `json`). It reads table and query instructions line by line from an input text file, validates table/column names, and prints formatted ASCII tables to standard output.

## Supported Operations

- `CREATE_TABLE <table_name> <col1,col2,...>`
  Creates a new in-memory table with the given columns.
- `INSERT <table_name> <val1,val2,...>`
  Appends a row to the table and prints the updated ASCII table.
- `SELECT <table_name> <col1,col2|*> WHERE {"col": "value"}`
  Filters rows matching the JSON condition and returns the selected columns as tuples.
- `UPDATE <table_name> {"col": "new_value"} WHERE {"col": "value"}`
  Updates matching rows and prints the updated table along with the affected row count.
- `DELETE <table_name>` or `DELETE <table_name> WHERE {"col": "value"}`
  Clears all rows or deletes rows matching the JSON filter.
- `COUNT <table_name> WHERE *` or `COUNT <table_name> WHERE {"col": "value"}`
  Prints total row count or count of rows matching a condition.
- `JOIN <table1,table2> ON <column>`
  Performs an inner join across two tables on a shared column and renders the combined ASCII table.

## Usage

Requires Python 3.x (no third-party packages).

```bash
python database.py sample_input.txt
```

On Windows, use the Python launcher if `python` is not on your `PATH`:

```powershell
py database.py sample_input.txt
```

To save the output to a file:

```bash
python database.py sample_input.txt > output.txt
```

## Example

```text
CREATE_TABLE plants id,name,country,type,status
INSERT plants 1,Wollemi Pine,Australia,Tree,Critically Endangered
INSERT plants 2,Oriental Sweetgum,Turkey,Tree,Endangered
SELECT plants name,status WHERE {"type": "Tree", "country": "Turkey"}
UPDATE plants {"status": "Vulnerable"} WHERE {"name": "Oriental Sweetgum"}
COUNT plants WHERE *
```

[`sample_input.txt`](sample_input.txt) contains a longer rare-plant conservation scenario (plants, seed bank records, and countries) covering all seven commands, multi-condition filters, multi-column updates, one-to-many joins, and error cases (missing tables and columns).

## Input Rules

- Separate `INSERT` values and column lists with commas and no extra spaces (`1,Emre`, not `1, Emre`). Values may contain spaces (`Computer Engineering`).
- `WHERE` conditions must be valid JSON with double quotes (`{"id": "1"}`). Multiple keys are combined with `AND`.
- `SELECT` and `COUNT` always require a `WHERE` clause. Use `WHERE *` with `COUNT` to count all rows, or `WHERE {}` with `SELECT` to return every row.
- `JOIN` requires the join column to have the same name in both tables.
- All values are stored as strings; numeric JSON values such as `{"id": 1}` are compared as `"1"`.
- Commands referencing a missing table or column print an error message and leave the data unchanged.

## Project Structure

```text
database/
├── database.py        # Command parser, CRUD/JOIN handlers, and dynamic ASCII table formatter
└── sample_input.txt   # Example command file covering all operations and error cases
```
