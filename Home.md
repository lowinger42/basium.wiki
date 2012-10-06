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

[Getting started]
