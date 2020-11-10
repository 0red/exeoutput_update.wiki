
***
# Prepare server
1. On the server where the [Apache Werb Server](https://httpd.apache.org/) is avaiable create directory i.e. `exeoutput_updater` in the www files location (`/var/www/html`)
1. copy `server/pmo.php` to the `exeoutput_updater/`
1. copy `server/htaccess` to the `exeoutput_updater/.htaccess`
1. check the ownership for the files and dir. (i.e.`chown www-data:www-data . .. .htaccess pmo.php`)

***
# Prepare update file

***
# prepare exe

1. Open ExeOutput and create NEW Project 

1. add the following files:

* dane.2.txt
* enc_data.php
* exe_start.php
