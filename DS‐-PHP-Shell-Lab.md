Lab Prep - Install PHP

On Rocky Web VM, to obtain a list of available PHP versions:
* dnf module list php

Activate (enable) a newer module:
* dnf module enable php:8.2

Install PHP with modules usually installed with it:
* dnf install php php-cli php-gd php-curl php-zip php-mbstring

Validate installed version:
* php -v

Looks like:
<img width="604" height="129" alt="image" src="https://github.com/user-attachments/assets/114b2df4-feb6-441e-9e08-bd534ed97af6" />

Create the file /var/www/html/info.php:
* nano /var/www/html/info.php

With the following syntax:
<img width="149" height="73" alt="image" src="https://github.com/user-attachments/assets/8902d758-40b0-47d6-8722-c60717cce3e6" />

* Control s
* Control x




