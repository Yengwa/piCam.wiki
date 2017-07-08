Welcome to the piCam wiki!
First tgibg s to update 

STEP 1: Get Your Raspberry Pi Up to Date:<br />
sudo apt-get update <br />
sudo apt-get upgrade<br />

STEP 2: Install Lighttpd Web Server:<br />
sudo apt-get install lighttpd lighttpd-doc php5-common php5-cgi php5 zip

STEP 3: Enable Server to Process PHP Scripts
Apache
sudo lighty-enable-mod fastcgi-php<br />
sudo lighty-enable-mod cgi<br />
sudo lighttpd-enable-mod fastcgi<br />

STEP 4: Create a PHP WEB Page:<br />
sudo nano /var/www/html/php.php

STEP 12: Save and Exit 
Ctrl O
Enter
Ctrl X

