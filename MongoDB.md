##For now
$(xxx) will denote a variable with xxx denoting a description of what should take its place.  

Mongodb is a NoSQL Database it is not relational and has different terminology compared to sql based databases. I will try and relate the terminology the best I can here.

    Database     ==    Database
    Table        ==    Collection
    Tuple/Row    ==    Document   
    Column       ==    Field
    Table Join   ==    Embedded Documents
    Primary Key  ==    ~Primary Key  

Show all the databases that exist

    show dbs

Switch to a different database

    use $(databaseName)

Show all the collections or tables within a database first you must be using the database you are trying to look into using the previous use cmd  

    show collections

Display the data in a collection(pretty() is tacked on to give a pretty JSON formatting to the output if you just use find() w/o pretty it won't look too pretty :D)

    db.$(collectionName).find().pretty()