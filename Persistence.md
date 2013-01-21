# Prepare

Create a Database, and possibly an user with permissions to work with the database unless
you can use the default user 'root' (not recommended).

Create a class, that represents the data you want to store.

    import basium_model

    class Contacts(basium_model.Model):
        name = basium_model.VarcharCol()
        age = basium_model.IntegerCol()


Initalize Basium and register the classes that should be persisted, and start (connects to the database).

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

Now Basium is ready to be used.

## Store objects

Create instances of the object .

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

## Retrieve objects

There are two ways to retrieve a contact, by example and Querys.

### By example

Each Class that is registred in Basium automatically gets a column called 'id'
added, this column is the primary column, type integer and auto-assigned. When creating
an instance of the Contact class the id is initialized to -1 (not persisted).
After the db.store() the id has a positive value. If you know the ID it is very
simple to retrieve the row.

    contact = Contact()
    contact.id = 1
    contact = db.load(obj)

contact now contains the contact1 stored above (assuming the database table contacts was empty)

### Querys

To support more complex filtering of object, the Query object can be used. Remember to prepend
the coluumn that should be filtered on with q. Example:

If you want to match on "customer.age", you specify "customer.q.age". The attribute customer.age
just returns the current age, while the customer.q.age is the IntegerCol() used when defining
the Customer class and the Query object needs the instance, so it can find out what table to
query etc.

    import basium_orm
    query = basium_orm.Query(db)
    query.filter(contact.q.age, '>=', 100)
    contacts = db.load(query)
    
    for contact in contacts:
       print contact.name, contact.age

This retrieves and prints out all contacts in the table that is 100 years or older

Query objects can be chained, the resulting query is the individual querys ANDed together.

    query = basium_orm.Query(db)
    query.filter(contact.q.age, '>', 18).filter(contact.q.age, '<', 24)
    contacts = db.load(query)
    for contact in contacts:
       print contact.name, contact.age

This retrieves and prints out all contacts in the table that is 100 years or older, where 
their age is over 18 and less than 24 years.

You can even make it shorter, by specifying the filter directly on the constructor.

    query = basium_orm.Query(db).filter(contact.q.age, '>=', 18)


If you want to retrieve all objects, just pass the object you want to retrieve to the constructor

    query = basium_orm.Query(db, customer)
    contacts = db.load(query)
    for contact in contacts:
       print contact.name, contact.age

This retrieves and prints all contacts.
