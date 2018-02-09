# Installation
First, go to the "Code" page of the GitHub project, then click on "Releases".   
Here, you'll see a list of releases, just download a version that you like.

Once you've done this, open the zip-file and drag the folder called 'ScautDB' into the folder where you want to start coding.
# Creating a database
Open a command line in the folder where you want to start coding.  
Now, execute the command; `python`.  

After that, enter the following line of code;
```python
import ScautDB
```
This imports the ScautDB library into your environment.

Now, run this line of code;
```python
db = ScautDB.Database('MyDB.db')
```
This creates a `Database` object that is connected to the file `MyDB.db`.   
In this case, ScautDB actually creates a new file with that name, because it doesn't exist yet.

Alright, we've created a database, now we'll create a table;
```python
table = db.create_table('people', [('name', 'TEXT'), ('age', 'INTEGER', 0)])
```
Okay, this might seem a bit complicated, but I'll run you through it.

The first argument that we pass to the ```create_table``` method is the name of table, in this case it's 'people'.

The second argument is an array of tuples, which requires a slightly longer explanation.   
The tuple has to consist of two or three elements.

The first element contains the name of the column, for example; 'age'.

The second element contains the datatype, for example; 'INTEGER' ([Click here for a list of datatypes](https://www.sqlite.org/datatype3.html))

The third element is optional, it contains the default value of the column, for example; `0`.   
This means that, if no value is provided, the value will be `0`.

So, now we've created a table called `people`, containing two columns;   
One column is called `name` and has a datatype; `TEXT`.   
The other column is called `age` and has a datatype; `INTEGER`. It also has a default value of `0`
# Inserting rows
First, we'll have to import ScautDB;
```python
import ScautDB
```

After that, we'll have to open the database;
```python
db = ScautDB.Database('MyDB.db')
```

Once we're done with that, we'll have to get the table;
```python
table = db['people']
```

Now we can insert a row;
```python
row = table.insert({'name':'Albert', 'age':13})
```
We just used the `insert` function to insert a row into `table`.

The `insert` function takes one argument; A dictionary containing the fields that you want to assign to.  
Each key-value pair in the dictionary corresponds to a field, where the key corresponds to the name of the field, and the value will be assigned to said field.

Any fields that are left empty will be assigned to their default values.   
If a default value hasn't been set, the field's value will be Null.
# Retrieving rows:
First, import ScautDB;
```python
import ScautDB
```

Then, get the database;
```python
db = ScautDB.Database('MyDB.py')
```

After that, get the table;
```python
table = db['people']
```

Now, get the row by it's `rowid`;
```python
row = table[1]
```
We just retrieved the row with rowid; 1.

And then we'll print the row's fields;
```python
print(row['name']);
print(row['age']);
```
This probably speaks for itself, on the first line, we're printing the field; `name`, and on the second line; `age`
# Deleting rows
Import ScautDB;
```python
import ScautDB
```

Now, get the database;
```python
db = ScautDB.Database('MyDB.db')
```

Then, get the table;
```python
table = db['people']
```

After that, get the row you want to delete;
```python
row = table[1]
```

Now we can delete the row;
```python
row.delete()
```
We've just deleted a row!
# Iteration
Many classes in ScautDB are iterable, let's see how!

**Note**   
The code in this segment contains for-loops, this means it has to be written in a file, not in the console!

First, we'll have to import ScautDB;
```python
import ScautDB
```

After that, we'll get ourselves a database;
```python
db = ScautDB.Database('MyDB.db')
```

Now, we'll use a for-loop to print the names of each table;
```python
for table in db:
    print(table.name)
```
If you run the code you just wrote, you should get the following;
```
people
```
You just printed the name every table in the database!

Let's try printing all the rows in each table, just replace the line `print(table.name)` with the following code;
```python
for row in table:
    print(row)
```
Just run that code, as you see, it doesn't provide us with much information, to get more information, we'll try printing the fields, just replace the line `print(row)` with the following code;
```python
for field in row:
    print(field)
```
If you run this code, you should get a result like this;
```
Albert
13
```
Now that is more like it, by now, your code should look like this;
```python
import ScautDB

db = ScautDB.Database('MyDB.db')

for table in db:
    for row in table:
        for field in row:
            print field
```
# Oneliners
You can actually simplify a lot of this code;
## Inserting rows;
```python
row = db[table].insert(values)
```
## Getting fields;
```python
value = db[table][rowid][column]
```
## Deleting fields;
```python
db[table][rowid].delete()
```