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