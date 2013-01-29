# ---Draft---

The version 1.1 is now complete. The code has gone through major rewrites, cleanups and
has some improved functionality. There are still things that should be done, but the code
is working and can be used in production.

# Changes

## Web framework

* python modules (pages) can be loaded dynamically. Any output generated is returned to the browser
* the generic REST API is now a dynamic loaded python module
* the generic REST API now POST/PUT data to the server in x-form-urlencoded format instead of JSON, more "standardized" 
* new dynamic page "init.py", displays information about the HTTP Request

## Object Persistence

* Added support for PostgreSQL
* Each driver is subclassed from base driver with common functionality
* SQL debugging is enabled/disabled in driver
* Moved SQL specific code to driver
* Implemented delete, either object or query
* Querys now uses basium_model column instances to specify columns instead of strings

## Test

* Added more functional test, update, delete
* test_api has an embedded WSGI server running as a separate thread, no need to start a WSGI server in a separate session

## Other

* Improved documentation
* Major cleanup of the source code, removed debug code etc.
* Replaced "from <module> import *" with more explicit "import module"
* Newstyle python classes is used everywhere
* fixed some bugs
* used pychecker to find and fix issues


