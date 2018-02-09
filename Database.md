The `Database` represents a SQLite database, it is at the core of ScautDB.
# Properties
## `tables`
This property is read-only, getting this property returns a list containing all tables in the database.
# Methods
## `get_connection()`
This method gets an SQLite connection to the database.
## `__init__(filename)`
This is the constructor for the `Database` class, it takes one argument; `filename`,  
which corresponds to the name of the database-file that you want to connect to.
## `create_table(name, columns)`
This method creates a new table in the database, it returns the table that has been created.   
It takes two arguments, `name` and `columns`, the `name` argument corresponds to the name of the table you want to create.

The second argument; `columns` should be a list of tuples, with each tuple corresponding to a column.   
Each tuple can have two or three elements.   
The first element should contain a string that corresponds to the name of the column.   
The second element should contain a string that corresponds to the datatype of the column.  
The third, and optional, element corresponds to the default value for the column, it may contain any datatype.

For more information on using `create_table` see the [[Getting Started|Getting-Started]] page.