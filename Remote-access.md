To use the remote access functionality you need to setup a server. This can be done in
several ways, of which two are described here.

1. Apache2
2. Python standalone


# Apache2

To use apache2 an included wsgi handler called basium_wsgihandler.py can be used. Assuming basium is installed at /opt/basium

A typical configuration of apache:

    <VirtualHost *:80>
        ServerAdmin webmaster@localhost
        ServerName basium.example.com

        DocumentRoot /var/www/basium
        WSGIScriptAlias / /opt/basium/basium_wsgihandler.py
        WSGIDaemonProcess basium user=www-data group=www-data home=/opt/basium processes=5 maximum-requests=10000

        # static files do not need WSGI
        <LocationMatch "Ë†(/[\w_]*/static/.*)">
            Order Allow,Deny
            Allow from all
        </LocationMatch> 
    
        # everything else goes to basium via wsgi
        <Location "/">
            Order deny,allow
            Allow from all
            WSGIProcessGroup basium
        </Location> 
    
        # Log. Can be disabled
        LogFormat "%h %l %u %t \"%r\" %>s %b" common
        LogLevel notice
        CustomLog /var/log/apache2/basium.access.log common 
        ErrorLog  /var/log/apache2/basium.error.log

    </VirtualHost>

If you want to use authentification, you need to configure apache to do this.


# Python standalone

By just executing the basium_wsgihandler.py, an server is started that can handle remote access from basium clients.

