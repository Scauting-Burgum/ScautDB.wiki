The `Table`-class corresponds to a table in an SQLite-database.
# Methods
## `__init__`
This is the constructor for the `Table`-class.
**This method does not create a new table in a database, to do so, use the `create_table`-method on the database.**

**In most circumstances, you should use the `create_table`-method on the database
### Arguments
#### `database`
A `Database`-object corresponding to the database which contains the table.
#### `name`
A string corresponding to the name of the table.
### Returns
A `Table`-object.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# RECOMMENDED: Getting a table through other methods.
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
table = db['people']

# NOT RECOMMENDED: Getting a table using the constructor
table = Table(db, 'people')