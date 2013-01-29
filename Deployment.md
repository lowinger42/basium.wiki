# Draft

Basium contains two major functions, ORM and a Web framework. They can be used separate or together. The ORM both works locally and remote. This gives many different ways to deploy Basium, here are some of them described.

## Local ORM

The application using ORM and the database is directly communicating with each other. It is possible to have the database non-local, but from the Basium ORM standpoint this is transparent.

## Remote ORM

The application (client) using ORM and the database (server) is communicating using a HTTP REST API. Typically RIA applications, applets and web pages uses this model.

A server needs to be installed that is compatible with the REST dialect being used. The one included in Basium is a perfect match for this.

## Python web server

A server hands out Web pages, using static and dynamically generated content. Any .py file is included as a module and executed. The output is returned to the browser.

## Python web server with server ORM

Here the dynamic web pages on the server uses the ORM framework to access the database, using the database content to generate dynamic content

## Python web server with server ORM and remote ORM

In addition to the previous variant, this adds remote ORM so RIA clients can access database content, as well as the server generate web pages with dynamic content from the database.
