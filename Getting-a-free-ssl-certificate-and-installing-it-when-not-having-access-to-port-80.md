# Why is this guide needed?

Letsencrypt provides free ssl certificates. This is nice, but it only works if you have access to port 80 on the test machine. The LenaSYS test server does not have this access, and because of this this guide is needed.

# Getting a ssl certificate

1. Find someone with a personal domain, we will assume one of your classmates has glennglennson.se.
2. Have that person create a subdomain webblabb that points to your home ip address
3. Set up an apache2 server on your computer and make sure that you can access it from webblabb.glennglennson.se
4. Follow the guide on https://letsencrypt.org/ to generate ssl keys
5. Find your generated ssl certificate somewhere around /etc/letsencrypt/archive/webblabb.glennglennson.se . The files needed are listed below:
```
cert.pem
chain.pem
fullchain.pem
privkey.pem
```

# Installing the ssl certificate

1. Have your classmate with glennglennson.se change the ip of the webblabb subdomain to the true webblabb server
2. Copy the files found above to a good place on the server, in this guide we assume /etc/webblabbssl/
3. Create a new conf file in /etc/apache2/sites-available/ and fill it with this, replacing webblabb.glennglennson.se and /etc/webblabbssl/ with your configuration
```
<IfModule mod_ssl.c>
        <VirtualHost _default_:443>
                ServerName webblabb.glennglennson.se

                DocumentRoot /var/www/html

                ErrorLog ${APACHE_LOG_DIR}/error.log
                CustomLog ${APACHE_LOG_DIR}/access.log combined

                SSLEngine on

                SSLCertificateFile /etc/webblabbssl/cert.pem
                SSLCertificateKeyFile /etc/webblabbssl/privkey.pem
                SSLCertificateChainFile /etc/webblabbssl/fullchain.pem

                <FilesMatch "\.(cgi|shtml|phtml|php)$">
                                SSLOptions +StdEnvVars
                </FilesMatch>
        </VirtualHost>
</IfModule>

```

Now enable the site by creating a symlink in sites-enabled to this site and restart apache and the installation should work.