#Installing required packages

These packages below are required to install for the base LenaSYS installation.

* apache2
* php
* libapache2-mod-php
* mysql-server
* php-mysql
* php-odbc
* sqlite3
* php-sqlite3
* php-curl

## linux/ubuntu:

This can be done with the following command:
```shell
sudo apt-get install apache2 php libapache2-mod-php mysql-server php-mysql php-odbc sqlite3 php-sqlite3 php7.4-curl php-xml
```
When installing mysql, write down your chosen root password. 

## Windows & co:

download the XAMPP stack containing all the packages needed: https://www.apachefriends.org/download.html?pubDate=20250331 
The next step is to clone the LenaSYS repository to the "xampp\htdocs" folder. Keep in mind that the installation file can and should be run from http://localhost/LenaSYS/install/install.php.

# Configuring apache

The default configuration is fine for current LenaSYS requirements, just make sure that php is enabled.

# Configuring PHP

php.ini location:
Ubuntu 18.04 - /opt/lampp/etc/php/php.ini.\
Windows with XAMPP stack - easiest is to use the app and open the config, there you will see the php.ini file.
![](https://imgur.com/yBKiH28)

In your PHP installation folder, locate ini.php and make the following changes:
* Change upload_max_filesize to 128M.
* Uncomment, or add manually if not already commented, the lines that include the following drivers (dll-files): 
php_pdo.dll, php_pdo_mysql.dll, php_pdo_odbc.dll and php_pdo_sqlite.dll.

Easiest is to copy and paste these lines: 
* extension=php_pdo.dll
* extension=php_pdo_mysql.dll
* extension=php_pdo_odbc.dll
* extension=php_pdo_sqlite.dll

Restart apache if you change the config files while its running, so that the changes can take place.

# Packages for Push notifications - (optional, unsure if needed)

Some extra packages are needed for push notifications, install them by checking your php version, and replacing the 7.0 in the command below with your php version.

```shell
sudo apt-get install php7.0-mbstring php7.0-curl php7.0-gmp
```

make sure the packages are enabled (use phpenmod ).