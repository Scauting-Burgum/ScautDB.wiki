This is the `Row`-class, each instance corresponds to a specific row in a table.
# Methods
## `__init__`
This is the constructor for the `Row`-class.   
**In general, you should use the `insert`-method or the square bracket-notation on a `Table`-object to retrieve a row. (See examples)**
### Arguments
#### `table`
A `Table`-object that corresponds to the table that the row is part of.
#### `id`
An `int` that corresponds to the `rowid` of the row.
### Returns
A `Row`-object.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# RECOMMENDED: Creating a row using the insert-method
row = table.insert({'name':'Albert', 'age':13})

# RECOMMENDED: Getting a row using the square-bracket notation
row = table[1]

# NOT RECOMMENDED: Getting a row using the constructor
row = ScautDB.Row(table, 1)
```