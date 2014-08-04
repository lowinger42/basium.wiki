Basium is a
* Python object persistence framework
* Framework for dynamic web pages, using WSGI

### Functionality

Persistence
* Supports Python 2.6, 2.7, 3.2 and 3.3 using the same source code
* The database support is implemented in a separate driver
  * Drivers included: PostgreSQL, MySQL, sqlite and JSON (remote rest API)
* Automatic database management
  * Table creation
  * Insertion and removal of table columns
  * Modification of table columns, to the correct type
* object functions
  * load, with support for filtering and ordering of result
  * store
  * delete
  * count 

Web framework
* Full UTF-8 support
* Python modules (pages) can be loaded dynamically. Any output generated is returned to the browser

REST framework
* JSON database driver
* Dynamic web page with API matching the JSON driver

More reading at
* [Object Persistence](wiki/Persistence)
* [Web framework](wiki/Web framework)
* [Remote Persistence](wiki/Remote-Persistence)
* [Deployment](wiki/Deployment)

