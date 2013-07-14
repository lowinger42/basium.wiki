# ---Draft---

The version 1.1 is now complete. The code has gone through major rewrites, cleanups and
has some improved functionality. There are still things that should be done, but the code
is working and can be used in production.

The release is tagged in git, and will only get bug fixes.

# Changes

## Overall

* Supports Python 2.6, 2.7, 3.2 and 3.3 using the same source code
* Improved documentation

## Web framework

* Full utf-8 support (mandatory)
* Python modules (pages) can be loaded dynamically. Any output generated is returned to the browser
* the generic REST API is now a dynamic loaded python module
* the generic REST API now POST/PUT data to the server in x-form-urlencoded format instead of JSON, more REST "compilant"
* new dynamic page "init.py", displays information about the HTTP Request. Handy when developing code

## Object Persistence

* Implemented delete, either object or query
* Querys now uses basium_model column instances to specify columns instead of strings

## Drivers

* Added support for PostgreSQL
* Added support for sqlite
* Each driver is subclassed from base driver with common functionality
* SQL debugging is enabled/disabled in driver
* Moved SQL specific code to driver

## Test

* Added more functional test, update, delete
* test_api has an embedded WSGI server running as a separate thread, no need to start a WSGI server in a separate session

## Other

* Major cleanup of the source code, removed debug code etc.
* Replaced "from <module> import *" with more explicit "import module"
* Newstyle python classes is used everywhere
* fixed some bugs
* used pychecker to find and fix issues
