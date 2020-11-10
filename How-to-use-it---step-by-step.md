
***
# Prepare server
1. On the server where the [Apache Werb Server](https://httpd.apache.org/) is avaiable create directory i.e. `exeoutput_updater` in the www files location (`/var/www/html`)
1. copy `server/pmo.php` to the `exeoutput_updater/`
1. copy `server/htaccess` to the `exeoutput_updater/.htaccess`
1. check the ownership for the files and dir. (i.e.`chown www-data:www-data . .. .htaccess pmo.php`)
1. check if it's working - type in Web Browser something like: `http://<server>/<dir>/exeoutput_updater/php.php`
1. You can ban/allow users by updating pmo.php: check_user() function
```
function check_user() {
	//if ($_POST && in_array($_POST['d'],array("HOME","WORK"))) return false;   // You can limit the access to You application here
	return false; // update allowed
	return true; //no update allowed
}
```
You can use some $_POST variabes i.e.
* $_POST['o'] - operation u-pdate, v-erify
* $_POST['u'] - PC user login name
* $_POST['d'] - domain/workgroup
* $_POST['v'] - exe app version
* $_POST['c'] - cpu id
* $_POST['t'] - actual update file (ts)

which also be saved in the pmo. log file (accesible via i.e. pmo.php?s=1)

In case it return `true` on the system all update files will be deleted and application will be close, so You can do some access control here !!!

 **please be aware of CORS  [https://enable-cors.org/server.html](https://enable-cors.org/server.html)**


***
# Prepare update file

1. Create directory for the `project`
1. copy files from `exeoutput/` to this `project` directory
1. edit `enc_data.php`:266 for changing the encryption password `$pass_buduj_plik="my_new_pass";` <-- enter new password here.  Server has no knowledge of unencrypted version of Your software. 
1. edit `enc_data.php`:449 for server url location `$url = 'https://<server>/exeoutput_updater/pmo.php?upp';`
1. edit `enc_data.php`:2 You can change the time zone `$defaultTimeZone='Europe/Warsaw'  
1. edit `enc_data.php`:267/268 **Setting the local PC directory**
 `$up_dir='C:\Users\<username>\AppData\Local\ExeOutput\UserApplication\{APP GUID}'."\\";` 

![image](https://user-images.githubusercontent.com/11916804/98693777-0198cd80-2371-11eb-878e-7dba5755947f.png)

{APP GUID} - ExeOutput --> Application Output --> Output Settings --> Application GUID

i.e. 

`$up_dir='C:\Users\<username>\AppData\Local\ExeOutput\UserApplication\{3AE5192C-F8CC-477F-B0E0-73D6D84D5BF2}'."\\"; // for windows cmd`

 `$up_dir="/mnt/c/Users/<username>/AppData/Local/ExeOutput/UserApplication/{3AE5192C-F8CC-477F-B0E0-73D6D84D5BF2}/"; // for windoes subsystem for Linux (WSL)`

update file will be stored as **`dane5.txt`** in that directory

7. edit `enc_data.php`:282 function **buduj_plik()** (sorry for my Polish --> in English **build_a_file**) 

add here all Your files which You would like to update. For the demo below are requested files

```
$ar=array(
 # mandatory files for demo with toast
  "jquery.toast.css",
  "jquery.toast.js",
  "update.php",
  "main.php",
  "exe_update.js"
 );
```

**Please remember that script now canNOT create directories.** 

So if You need to use subdirs minumum of file in each directories You want to use should be added into ExeOutput test.exop to create the virtual files system with such directory. If such subdir exists You can overwrite or add new files in such subdir, if not - files will not be created, so update will not work.

8. edit `enc_data.php`:313 `$w=array('files'=>$w,'ts'=>$t,'main'=>"main.php");`   // **put  HERE the YOUR INITIAL PAGE** 'main' => my main page is in 'main.php
1. open console (i.e. WIN-key then `cmd`+ENTER)
1. go to the proper `project` directory (`cd <dirs>/project`)
1. execute `php.exe enc_data.php build_file1` (in case php.exe is not in path use proper i.e. `"c:\Program Files\PHP\php.exe"` instead of `php.exe`
1. in Your directory should **`dane.2.txt`** appears.
1. now You have Your initial version. Files from this file will override the ones inside ExeOutput `test.exe` !!

***
# prepare exe

1. Open ExeOutput and create NEW Project i.e `test.exop` in the `project` directory

    ![image](https://user-images.githubusercontent.com/11916804/98686599-0a85a100-2369-11eb-9a32-d7e3f550d3f5.png)

2. set exe_start.php as the `index page`

    ![image](https://user-images.githubusercontent.com/11916804/98686835-546e8700-2369-11eb-93e9-53c2c02e77d5.png)

3. add the following files (as the requested minimum) to the `test.exop` :

    * dane.2.txt
    * enc_data.php
    * exe_start.php
 
    ![image](https://user-images.githubusercontent.com/11916804/98683778-baf1a600-2365-11eb-9482-3e03e1957b39.png)

4. Add menu
* To add Menu in ExeOutput

![image](https://user-images.githubusercontent.com/11916804/98719760-70395380-2390-11eb-922e-3e84b832df36.png)

* Delete updates: `exe_start.php?noupdate=2`

![image](https://user-images.githubusercontent.com/11916804/98720200-bd1d2a00-2390-11eb-9050-3c5a5850b14e.png)

* Check for Updates: `jr_check_update('https://www.jr.pl/projects/exeoutput_updater/pmo.php')`

![image](https://user-images.githubusercontent.com/11916804/98721407-0ec5b480-2391-11eb-9e80-078483c374d6.png)

* Start without updates (sometimes fails): `exe_start.php?noupdate=1`

![image](https://user-images.githubusercontent.com/11916804/98721939-446a9d80-2391-11eb-805b-20a0d2674605.png)

* To Reload (F5) use normal ExeOutput menu  `Navigate` then `Home` or `main.php` (in my example)

![image](https://user-images.githubusercontent.com/11916804/98722606-8d225680-2391-11eb-9d9b-f09d9cfb24a9.png)

5. Build the Project
6. Check if it's working
    * the application should initially starting with the minimum version
    * look and find the update
    * download update and restart
    * now should be the final version
7. Enjoy the application


##  Changes to be done to the production version
1. **Disable Chrome console** in the production version 
Application Settings --> Components --> Rendering Enginde --> Developer Tools OFF 

    otherwise the updated javascript code could be hacked and visible in the console and people have the easy access to some console hacking --> i.e. executing php scripts making AJAX query and so on.

    ![image](https://user-images.githubusercontent.com/11916804/98099992-8a56cb80-1e90-11eb-8801-2f7e46c2dc37.png)

2. You can also think about OFF PHP debugging using the following settings:
    * Php Settings->Debugging-->Store requests and errors to log files --> I put it **OFF** in my production 
    * Php Settings->Debugging-->Enable PHP  error logging --> I personally kept it **ON** to have ability to track claims/bugs
    * Php Settings->Debugging-->Display PHP  error messaging at runtime--> I personally kept it **ON** to have ability to track claims/bugs


***
# create the update

1. open console (i.e. WIN-key then `cmd`+ENTER)
1. go to the proper `project` directory (`cd <dirs>/project`)
1. execute `php.exe enc_data.php build_file` (in case php.exe is not in path use proper i.e. `"c:\Program Files\PHP\php.exe"` instead of `php.exe`)
1. see it data.5.txt exists and "is newly" created
1. execute `php.exe enc_data.php update_server`
1. in case You are in the network 10.x.x.x use build_file1 instead build_file or comment line 467 (see below for proxy)

## quicker 
1. open console (i.e. WIN-key then `cmd`+ENTER)
1. go to the proper `project` directory (`cd <dirs>/project`)
1. execute `php.exe enc_data.php do_all` (in case php.exe is not in path use proper i.e. `"c:\Program Files\PHP\php.exe"` instead of `php.exe`)

***

# some enc_data.php tips 
1. use `php.exe enc_data.php help` for showing help
1. in case of using proxy please update `enc_data.php` proxy settings change line 467 according to Your proxy settings

    `if ($possible_proxy && preg_match('/^10\\./',$ip)) $options['http']['proxy']='proxy.default.in.case.pc.is.in.net10.x.x.x:8080';`

    **WARNING !!!. The app checking by default if PC is in the network 10.x.x.x** --> if Yes add the proxy settings - put Yours


3. You can force not to use proxy using `php.exe enc_data.php build_file1` instead `php.exe enc_data.php build_file` (not working with `php.exe enc_data.php do_all` by default)
4. Some tips are added in [Issue 2](https://github.com/0red/exeoutput_update/issues/2)
1. See also main [Wiki](https://github.com/0red/exeoutput_update/wiki) 
1. And the best - server has no knowledge of unencrypted version of Your software. You crypt it on Your PC, upload encryted to the server. User download it and it's unencrypt in the virtual ExeOutput space for the execution time only.

I hope it will help to use.

***
# "Customer support"
In case of any problems please ask the Your Customer to:

1. delete update file (menu see in demo)
1. and restart the app....
1. [sometimes also do update and restart again :-)] --> In my app is the worst scenario to recover i.e. in case of buggy update

