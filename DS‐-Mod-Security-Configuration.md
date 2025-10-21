## Launch Apache Web VM (Rocky 1 VM)

**Deal's choice: You can revert snap prior to vhosts, keep vhost as is and navigate differences, or recall how many index.html's you have & where they are at in order to undo vhosts.**

## Create an index.html file in /var/www/html

* cd /var/www/html
* ls

If there isn't one already:

* simply typing: echo "Hello World" >/var/www/html/index.html will suffice

This will create an index.html file if it doesn't exist (I already have one) and paste "Hello World" as the content

* I'm just going to type: echo "Hello World" >/var/www/html/index2.html

To compare with later results, try the following simulated URLs attacks (read: not real) to your **server** from a **browser** and record what happens:

* http://10.0.17.151/index2.html?../../boot
<img width="869" height="230" alt="image" src="https://github.com/user-attachments/assets/acce5cb1-9a0a-4ccb-9018-0b99b60abfb7" />

* http://10.0.17.151/index2.html??<script>XSS Attack</script>
<img width="1030" height="181" alt="image" src="https://github.com/user-attachments/assets/13e59686-dd52-497c-9b1a-6c6cbac2d30e" />

## Disable the Apache "Testing 123" sample page
It is good practice to **disable sample web pages on web servers**.  The Apache sample page is loaded by the welcome.conf file. 

## To disable
Rename /etc/httpd/conf.d/welcome.conf to something that does not end in "conf" so that Apache does not load it.

* sudo mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/welcome.conf.bak

* sudo — needed because /etc/httpd/conf.d/ requires admin privileges.
* mv — the move (rename) command.
* welcome.conf — the current filename.
* welcome.conf.bak — the new name (does not end in .conf).

## 1. Download & Installation
Install Mod_Security package

* sudo dnf install mod_security -y

This will install the mod_security on my server. Now I need to configure it on my server

