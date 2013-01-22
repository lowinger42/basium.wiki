The WSGI server can handle files in addition of the REST API for accessing the database remotely.

If the file extension ends with .py, it is imported. This makes it possible to generate
dynamic HTML using python code.

**Example**

* documentroot is /var/www/basium
* wsgi server is up and running

A HTTP GET is done to url http://\<host\>/index.html.
The file at /var/www/basium/index.html is returned, unmodified

A HTTP GET is done to url http://\<host\>/custform.py
The file at /var/www/basium/custform.py is imported and then the run() function is called.
The custform.py should have a content similar to the following:

    import sys
    def run(request, response):
        sys.stdout = response
        print """
    <html>
    <head>
        <title>ErgoTime</title>
    </head>
    <body>
    """

        for i in range(1,11):
            print "<li>%s</li>" % i

        print """
    </body>
    </html>
    """"  
