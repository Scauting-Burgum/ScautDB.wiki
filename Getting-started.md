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