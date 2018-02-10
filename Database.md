The `Database` represents a SQLite database, it is at the core of ScautDB.
# Methods
## `__init__`
This is the constructor for the `Database` class.
### Arguments
#### `filename`
A string corresponding to the filename of the database.   
**If the database-file does not exist yet, it will be created automatically when an action is performed on the database.**
### Returns
A `Database` object.
### Examples
```python
import ScautDB

db = ScautDB.Database('MyDB.db')
```
## `get_connection`
This method is used to get an SQLite-connection to the database.
### Returns
A `Connection` from SQLite.
### Examples
```python
import ScautDB

db = ScautDB.Database('MyDB.db')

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
# Import ScautDB
import ScautDB

# Get a database called "MyDB.db"
db = ScautDB.Database('MyDB.db')

# Create a table called "people" containing two columns.
# The first column is called "name" and has the datatype "TEXT".
# The second column is called "age", has the datatype "INTEGER", and has the default value; 0.
table = db.create_table('People', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
```
## `__contains__`
This method can be used to check if a database contains a specific table.   
**Under normal circumstances, you should use the `in` keyword, instead of this method. (See examples)**
### Arguments
#### `table`
An object of the class; `Table`.
### Returns
A boolean value, `True` if the provided table exists in the database, `False` if not.   
### Examples
```python
# Import ScautDB
import ScautDB

# Get two databases
db = ScautDB.Database('MyDB.db')
db2 = ScautDB.Database('MyOtherDB.db')

# Create a table in each database
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
table2 = db2.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# RECOMMENDED: Using the in-keyword.
print(table in db) # Should print True
print(table in db2) # Should print False

print(table2 in db) # Should print False
print(table2 in db2) # Should print True

# NOT RECOMMENDED: Using the __contains__-method
print(db.__contains__(table)) # Should print 1
print(db2.__contains__(table)) # Should print False

print(db.__contains__(table2)) # Should print False
print(db2.__contains__(table2)) # Should print 1
```
## `__getitem__`
This method retrieves the table with the provided name.   
**Under normal circumstances, you should use the square-bracket notation instead of this method. (See examples)**
### Arguments
#### `key`
A string, corresponding to the name of the table you want to retrieve.
### Returns
A `Table` object.
### Throws
A `KeyError`, if there is no table with a matching name.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# RECOMMENDED: Get the table using the square-bracket notation
table = db['people']

# NOT RECOMMENDED: Get the table using the __getitem__ method
table = db.__getitem__('people')
```
## `__iter__`
This method returns an iterator that can be used to iterate over the tables in the database.   
**In general, you shouldn't need this method. (See examples)**
### Returns
A `list_iterator`-object.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a few tables
db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
db.create_table('companies', [('name', 'TEXT'), ('address', 'TEXT')])

# RECOMMENDED: Leaving the __iter__-method out
# Print the name of each table
for table in db:
    print(table.name)

# Print a list containing the name of each table
print([table.name for table in db])

# NOT RECOMMENDED: Leaving the __iter__-method in
# Print the name of each table
for table in db.__iter__():
    print(table.name)

# Print a list containing the name of each table
print([table.name for table in db.__iter__()])
```
## `__eq__`
This method checks if the database is equal to another object.
**In most circumstances, you should use the `==`-operator. (See examples)**
### Arguments
#### `other`
The object to compare to the database, may be an object of any type.
### Returns
A boolean value, `True` if the provided object is equal to the database, otherwise `False`.
### Examples
```python
# Import ScautDB
import ScautDB

# Get two databases
db = ScautDB.Database('MyDB.db')
db2 = ScautDB.Database('MyOtherDB.db')

# RECOMMENDED: Using the ==-operator
print(db == db) # Should print True
print(db == db2) # Should print False

# NOT RECOMMENDED: Using the __eq__-method
print(db.__eq__(db)) # Should print True
print(db.__eq__(db2)) # Should print False
```
## `__ne__`
This method checks if another object is not equal to the database.   
**In most circumstances, you should use the `!=`-operator. (See examples)**
### Arguments
#### `other`
The object to be compared to the database, can be any type.
### Returns
A boolean value, `True` if the object is not equal to the database, otherwise `False`.
### Examples
```python
# Import ScautDB
import ScautDB

# Get two databases
db = ScautDB.Database('MyDB.db')
db2 = ScautDB.Database('MyOtherDB.db')

# RECOMMENDED: Using the !=-operator
print(db != db) # Should print False
print(db != db2) # Should print True

# NOT RECOMMENDED: Using the __ne__-method
print(db.__ne__(db)) # Should print False
print(db.__ne__(db2)) # Should print True
```
# Properties
## `tables`
A read-only property that returns a list with all tables in the database.   
### Contains
A `list`-object containing `Table`-objects.