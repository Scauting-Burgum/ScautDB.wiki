The `Database` represents a SQLite database, it is at the core of ScautDB.
# Methods
## `__init__`
This is the constructor for the `Database` class.
### Arguments
#### `filename`
A string corresponding to the filename of the database.
### Returns
A `Database` object.
### Examples
```python
db = Database('MyDB.db')
```
## `get_connection`
This method is used to get an SQLite-connection to the database.
### Returns
A `Connection` from SQLite.
### Examples
```python
connection = db.get_connection()
```
## `create_table`
This method is used to create a new table in the database.
### Arguments
#### `name`
The name of the table.
#### `columns`
A list containing tuples, where each tuple corresponds to a column.
Each tuple consists of two or three elements.

The first element has to be a string that corresponds to the name of the column.

The second element has to be a string that corresponds to the datatype of the column.
([Click here for a list of datatypes](https://www.sqlite.org/datatype3.html))

The third element is optional, it contains the default value for the column.
### Returns
A `Table` object.
### Examples
```python
# Create a table called "people" containing two columns.
# The first column is called "name" and has the datatype "TEXT".
# The second column is called "age", has the datatype "INTEGER", and has the default value; 0.
table = db.create_table('People', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
```