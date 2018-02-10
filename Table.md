The `Table`-class corresponds to a table in an SQLite-database.
# Methods
## `__init__`
This is the constructor for the `Table`-class.   
**This method does not create a new table in a database, to do so, use the `create_table`-method on the database.**

**In most circumstances, you should use the `create_table`-method, or the square bracket-notation on a database.**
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
```
## `__contains__`
Checks if the table contains the provided object.   
**Under most circumstances, you should use the `in`-notation, instead of this method. (See examples)**
### Arguments
#### `row`
The object for which to check if the table contains it.
### Returns
A boolean value, `True` if the table contains the object, otherwise `False`.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create two tables
table1 = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
table2 = db.create_table('companies', [('name', 'TEXT'), ('address', 'TEXT')])

# Add some rows to these tables
table1.insert({'name':'Albert', 'age':13})
table2.insert({'name':'Generic INC', 'address':'Generic City, Boring Street 42'})
```
## `__iter__`
This method can be used to get an iterator that iterates over each row in the table.   
**In general, you shouldn't use this method. (See examples)**
### Returns
A `list_iterator`-object.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Add some rows
table.insert({'name':'Albert', 'age':13})
table.insert({'name':'Joran', 'age':13})

# RECOMMENDED: Leaving the __iter__-method out
# Print the names of all people in the table
for row in table:
    print(row['name'])

# Print a list containing all names in the table
print([row['name'] for row in table])

# NOT RECOMMENDED: Leaving the __iter__-method in
# Print the names of all people in the table
for row in table.__iter__():
    print(row['name'])

# Print a list containing all names in the table
print([row['name'] for row in table.__iter__()])
```
## `__getitem__`
Gets a row with a specific `rowid` from the database.   
**Under normal circumstances, you should use the square bracket-notation. (See examples)**
### Arguments
#### `id`
An `int` corresponding to the `rowid` of the row you want to retrieve.
### Returns
A `Row`-object.
### Throws
A `KeyError` if the table doesn't contain a row with the provided `rowid`.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Add a row
table.insert({'name':'Albert', 'age':13})

# RECOMMENDED: Using the square bracket-notation
# Print the name of the person we just added
print(table[1]['name'])

# NOT RECOMMENDED: Using the __getitem__-method
# Print the name of the person we just added
print(table.__getitem__(1)['name'])
```
## `__eq__`
Checks if the table is equal to another object.   
**In general, you should use the `==`-operator. (See examples)**
### Arguments
#### `other`
The object to compare to the table, may be any type.
### Returns
A boolean value, `True` if the table is equal to the provided object, otherwise `False`.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create two tables
people_table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
company_table = db.create_table('companies', [('name', 'TEXT'), ('address', 'TEXT', 'Nowhere, void street -1')])

# RECOMMENDED: Using the ==-operator
print(people_table == people_table) # Should print True
print(people_table == company_table) # Should print False

# NOT RECOMMENDED: Using the __eq__-method
print(people_table.__eq__(people_table)) # Should print True
print(people_table.__eq__(company_table)) # Should print False
```
## `__ne__`
Checks if the table is not equal to another object.   
**In general, you should use the `!=`-operator. (See examples)**
### Arguments
#### `other`
The object to compare with the table, may be of any type.
### Returns
A boolean value, `True` if the table is not equal to the provided object, otherwise `False`.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create two tables
people_table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
company_table = db.create_table('companies', [('name', 'TEXT'), ('address', 'TEXT', 'Nowhere, Void street -1')])

# RECOMMENDED: Using the !=-operator
print(people_table != people_table) # Should print False
print(people_table != company_table) # Should print True

# NOT RECOMMENDED: Using the __ne__-method
print(people_table.__ne__(people_table)) # Should print False
print(people_table.__ne__(company_table)) # Should print True
```
## `insert`
This method is used to add rows to the database.
### Arguments
#### `dictionary`
A `dict`-object, where each key-value pair corresponds to a field in the row that you want to insert.   
If a value isn't provided for a field, the default value will be used, if that hasn't been set, `NULL` will be used.
### Returns
A `Row`-object.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('companies', [('name', 'TEXT'), ('address', 'TEXT', 'Nowhere, Void street -1')])

# Insert a row
row = db['companies'].insert({'name':'Generic INC.'})

# Print the row's fields
print(row['name']) # Should print: Generic INC.
print(row['address']) # Should print: Nowhere, Void street -1
```
# Properties
## `columns`
A read-only `list`-object containing strings that correspond to the name of each column in the table.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Print a list containing the name of each column
print(table.columns) # Should print: ['name', 'age']
```
## `rows`
A read-only `list`-object containing all rows in the table.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Add some rows
table.insert({'name':'Albert', 'age':13})
table.insert({'name':'Joran', 'age':13})

# Print a list containing these rows
print(table.rows)
```