Welcome to the exeoutput_update wiki!

Hi 
To create update php/js application in exeoutput You can try my scripts.

# enc_file.php 
this file canNOT be update via script later !!!

Setting update file AES password
`$pass_buduj_plik='password'  `

You can change the zone
`$defaultTimeZone='Europe/Warsaw' `

Setting the local PC directory
 `$up_dir='C:\Users\<username>\AppData\Local\ExeOutput\UserApplication\{APP GUID}'."\\";` 


i.e.
` $up_dir='C:\Users\<username>\AppData\Local\ExeOutput\UserApplication\{3AE5192C-F8CC-477F-B0E0-73D6D84D5BF2}'."\\"; // for windows cmd`
 `$up_dir="/mnt/c/Users/<username>/AppData/Local/ExeOutput/UserApplication/{3AE5192C-F8CC-477F-B0E0-73D6D84D5BF2}/"; // for windoes subsystem for Linux (WSL)`
