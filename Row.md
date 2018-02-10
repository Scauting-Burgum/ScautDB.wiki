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
## `__setitem__`
This method can be used to set a specific field in the row.   
**In general, you should use the square bracket-notation. (See examples)**
### Arguments
#### `key`
A string that corresponds to the name of the field you want to set.
#### `value`
An object that corresponds to the new value of the field, can be any type.
### Throws
A `KeyError`, if no field is found with said name.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Add a row
row = table.insert({'name':'Albert', 'age':13})

# RECOMMENDED: Setting the value of a field using the square bracket-notation
row['name'] = 'Joran'

# NOT RECOMMENDED: Setting the value of a field using the __setitem__-method
row.__setitem__('name', 'Joran')
```
## `__getitem__`
This method can be used to retrieve the value of a specific field in the row.   
**In general, you should use the square bracket-notation. (See examples)**
### Arguments
#### `key`
A string specifying the name of the field you want to retrieve.
### Returns
The value of the field, can be of any type.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Add a row
row = table.insert({'name':'Albert', 'age':13})

# RECOMMENDED: Getting the value of a field using the square bracket-notation
print(row['name']) # Should print: 'Albert'

# NOT RECOMMENDED: Getting the value of a field using the __getitem__-method
print(row.__getitem__('name')) # Should print: 'Albert'
```
## `__iter__`
This method can be used to get an iterator that iterates over each field in the row.   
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

# Add a row
row = table.insert({'name':'Albert', 'age':13})

# RECOMMENDED: Leaving the __iter__-method out
# Print the value of each field in the row
for field in row:
    print(field)

# NOT RECOMMENDED: Leaving the __iter__-method in
# Print the value of each field in the row
for field in row.__iter__():
    print(field)
```
## `__eq__`
Checks if the row is equal to another object.   
**In general, you should use the `==`-operator. (See examples)**
### Arguments
#### `other`
The object that you want to compare to the row.
### Returns
A boolean value, `True` if the row is equal to the provided object, otherwise `False`.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Add a row
row1 = table.insert({'name':'Albert', 'age':13})
row2 = table.insert({'name':'Joran', 'age':13})

# RECOMMENDED: Using the ==-operator
print(row1 == row1) # Should print True
print(row1 == row2) # Should print False

# NOT RECOMMENDED: Using the __eq__-method
print(row1.__eq__(row1)) # Should print True
print(row1.__eq__(row2)) # Should print False
```
## `__ne__`
This method checks if the row is not equal to another object.
**In general, you should use the `!=`-operator. (See examples)
### Arguments
#### `other`
The object that you want to compare to the row, can be any type.
### Returns
A boolean value, `True` if the provided object is not equal to the row, otherwise `False`.
### Examples
```
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Add a row
row1 = table.insert({'name':'Albert', 'age':13})
row2 = table.insert({'name':'Joran', 'age':13})

# RECOMMENDED: Using the !=-operator
print(row1 != row1) # Should print False
print(row1 != row2) # Should print True

# NOT RECOMMENDED: Using the __ne__-method
print(row1.__ne__(row1)) # Should print False
print(row1.__ne__(row2)) # Should print True
```
## `delete`
This method permanently deletes the row from it's table.
### Examples
```python
# Import ScautDB
import ScautDB

# Get a database
db = ScautDB.Database('MyDB.db')

# Create a table
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])

# Add a row
row1 = table.insert({'name':'Albert', 'age':13})
row2 = table.insert({'name':'Joran', 'age':13})

# Print a list containing every row in the table
print(table.rows) # Should contain 2 elements

# Delete a row
row2.delete()

# Print another list containing every row in the table
print(table.rows) # Should contain 1 element
```