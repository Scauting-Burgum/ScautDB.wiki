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
table = 