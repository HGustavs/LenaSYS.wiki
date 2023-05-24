# Installing required packages

Install the packages listed below for the base LenaSYS installation.

* apache2
* php
* libapache2-mod-php
* mysql-server
* php-mysql
* php-odbc
* sqlite3
* php-sqlite3
* php-curl

This can be done with the following command:

```shell
sudo apt-get install apache2 php libapache2-mod-php mysql-server php-mysql php-odbc sqlite3 php-sqlite3 php7.4-curl php-xml
```
When installing mysql, write down your chosen root password. Windows users may download the WAMP stack (https://bitnami.com/stack/wamp) which contains all of the above packages. The LenaSYS repository may then be cloned to the wampstack-7.3.16-0\apache2\htdocs folder and the installation file can be run from http://localhost/LenaSYS/install/install.php.

# Configuring apache

The default configuration is fine for current LenaSYS requirements, just make sure that php is enabled.

# Configuring PHP

In your PHP installation folder, locate ini.php and make the following changes:
* Change upload_max_filesize to 128M.
* Uncomment, or add manually if not already commented, the lines that include the following drivers (dll-files): php_pdo.dll, php_pdo_mysql.dll, php_pdo_odbc.dll and php_pdo_sqlite.dll.

php.ini location:\
Ubuntu 18.04 - /etc/php/php.ini.\
Windows with WAMP stack - Bitnami\wampstack-7.3.16-0\php\php.ini (Path changes with WAMP stack version).

# Packages for Push notifications

Some extra packages are needed for push notifications, install them by checking your php version, and replacing the 7.0 in the command below with your php version.

```shell
sudo apt-get install php7.0-mbstring php7.0-curl php7.0-gmp
```

make sure the packages are enabled (use phpenmod ).