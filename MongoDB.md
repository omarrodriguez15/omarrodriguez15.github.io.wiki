##For now
$(xxx) will denote a variable with xxx denoting a description of what should take its place.  

Mongodb is a NoSQL Database it is not relational and has different terminology compared to sql based databases. I will try and relate the terminology the best I can here.

    Database     ==    Database
    Table        ==    Collection
    Tuple/Row    ==    Document   
    Column       ==    Field
    Table Join   ==    Embedded Documents
    Primary Key  ==    ~Primary Key  

######Mognod
Make sure the mongo daemon is running in the background. To check run mongo,
if you don't get an error and you go into the CLI the daemon is running.
Run exit to get out. However if you get an error run

    sudo mongod

 Once it is running you need to either close terminal or open a new terminal
 window. DO NOT STOP THE MONGOD PROCESS. When you close the terminal window
 the mongo daemon should continue to run in the background.

Show all the databases that exist

    show dbs

Switch to a different database

    use $(databaseName)

Show all the collections or tables within a database first you must be using the database you are trying to look into using the previous use cmd  

    show collections

Display the data in a collection(pretty() is tacked on to give a pretty JSON formatting to the output if you just use find() w/o pretty it won't look too pretty :D)

    db.$(collectionName).find().pretty()



###Notes
To get mongodb running run mongod. This will start the mongo daemon which is basically the background service for mongodb. To start the mongo CLI(Command Line Interface) run mongo command.

####Show Databases
    show dbs
####Switch to a specific database  

    use <databaseName>
####Show the collections in a database  

    show collections
####Show all documents in a collection  

    db.collectionName.find()
    or
    db.collectionName.find().pretty()

####IMPORT/EXPORT  
Use [mongoexport or mongoimport](https://docs.mongodb.org/manual/reference/program/mongoimport/) from the command line not the mongo cli.

    mongoimport --db users --collection contacts --file contacts.json
    mongoexport --db test --collection traffic --out traffic.json