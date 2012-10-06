# Welcome to the basium wiki!

Basium is the latin word for Kiss, as in Keep It Simple Stupid!

Basium is a Python object persistence framework that makes it simple to work with  database tables from naitive Python code.

Initial support is for MySQL but the database is handled in a separate
driver so it should not be that hard to support other databases.

Also included is a wsgi module, when running in Apache or similar the
database can be accessed remotely. This is the same code and the same
functionality, except the database driver is called 'json' instead of 'mysql'

The code automatically verifies the tables and the attributes, automatically
updating the database tables if needed. This greatly simplifies the usage.

# Getting started.

Create a Database, and possibly an user with permissions to work with the database.

Create a class, that represents the data you want to store.

    import basium_model

    class Contacts(basium_model.Model):
        name = basium_model.VarcharCol()
        age = basium_model.IntegerCol()


Connect to the database

    basium = basium_init.Basium(
        driver='mysql', checkTables=True, 
        conn={'host':'localhost',
              'port':'8051', 
              'user':'basium_user', 
              'pass':'secret', 
              'name': 'basium_db'}
        )
    basium.addClass(Contacts)
    db = basium.start()
    if db == None:
       sys.exit(1)

Now Basium is ready.

Create instances of the object

    contact1 = Contact()
    contact1.name = 'Anders Lowinger'
    contact1.age = 21
    
    contact2 = Contact()
    contact2.name = 'Albert Einstein'
    contact2.age = 133

Store the object in the database

    res1 = db.store(contact1)
    res2 = db.store(contact2)

Easy, isn't it?

There are two ways to retrieve a contact, the simple one is shown here.

Each Class that is registred in Basium automatically gets a column called 'id'
added, this column is the primary column, type integer and auto-assigned. When creating
an instance of the class Contacts abobe the id is initialized to -1 (not persisted).
After the db.store() the id has a positive value. If you know the ID it is very
simple to retrieve the row.

    contact = Contact()
    contact.id = 1
    contact = db.load(obj)

obj now contains the contact1 stored above (assuming the database table contacts was empty)

## Querys

To support more complex querys, the Query object can be used.

    query = db.Query(db, Contact)
    query.filter('age', '>=', 100)
    contacts = db.load(query)
    
    for contact in contacts:
       print contact.name, contact.age

This prints out all contacts in the table that is 100 years or older

Query objects can be chained, the resulting query is the individual querys ANDed together.

    query = db.Query(db, Contact)
    query.filter('age', '>', 18).filter('age', '<', 24)
    contacts = db.load(query)

Contacts now contains all the customers, where their age is over 18 and less than 24 years.
