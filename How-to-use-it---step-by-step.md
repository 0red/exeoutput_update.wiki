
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

2. add the following files:

* dane.2.txt
* enc_data.php
* exe_start.php
 
![image](https://user-images.githubusercontent.com/11916804/98683778-baf1a600-2365-11eb-9482-3e03e1957b39.png)

3. Build the Project


# Prepare the production version
1. **Disable Chrome console** in the production version 
Application Settings --> Components --> Rendering Enginde --> Developer Tools OFF 

    otherwise the updated javascript code could be hacked and visible in the console and people have the easy access to some console hacking --> i.e. executing php scripts making AJAX query and so on.

    ![image](https://user-images.githubusercontent.com/11916804/98099992-8a56cb80-1e90-11eb-8801-2f7e46c2dc37.png)

2. You can also think about OFF PHP debugging using the following settings:
    * Php Settings->Debugging-->Store requests and errors to log files --> I put it **OFF** in my production 
    * Php Settings->Debugging-->Enable PHP  error logging --> I personally kept it **ON** to have ability to track claims/bugs
    * Php Settings->Debugging-->Display PHP  error messaging at runtime--> I personally kept it **ON** to have ability to track claims/bugs
