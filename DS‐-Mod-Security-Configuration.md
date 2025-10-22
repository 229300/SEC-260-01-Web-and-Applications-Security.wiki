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
* sudo systemctl reload httpd

* sudo — needed because /etc/httpd/conf.d/ requires admin privileges.
* mv — the move (rename) command.
* welcome.conf — the current filename.
* welcome.conf.bak — the new name (does not end in .conf).

## 1. Download & Installation
Install Mod_Security package

* sudo dnf install mod_security -y

This will install the mod_security on my server. Now I need to configure it on my server

## 2. Check and confirm the integration of the module into Apache
Check for the configuration file generated with the default set of rules. The configuration file will be located inside the Apache custom modules folder "/etc/httpd/conf.d/mod_security.conf"

* cd /etc/httpd/conf.d
* ls
* pwd
* ll mod_security.conf
* httpd -M | grep security

Final command should display: security2_module (shared)
<img width="453" height="92" alt="image" src="https://github.com/user-attachments/assets/1117c012-39f5-49e4-8113-5869cf37d4b5" />

**Now restart the Apache and verify whether the Mod_security module is loaded on restart in the Apache logs.**

* sudo systemctl restart httpd
* sudo systemctl status httpd
* tail /etc/httpd/logs/error_log

## 3. Reviewing Configuration and Log Files
The Mod_Security configuration file contains the include path for the rules which we can add for customization and also identify the log file path for further analysis.

Inspect  /etc/httpd/conf.d/mod_security.conf and look for the following and then verify that the activated_rules folder was created:

* vi /etc/httpd/conf.d/mod_security.conf

Should look like: 
<img width="540" height="96" alt="image" src="https://github.com/user-attachments/assets/27a7cb0e-7dd9-4a4d-887d-d6885af82685" />

* cd ..
* ls

Should see **modsecurity.d**

* cd modsecurity.d
* pwd
* ll

Should look like:
<img width="514" height="78" alt="image" src="https://github.com/user-attachments/assets/e94813fb-25f9-43a4-85a7-534b3bb323b3" />

**And we can also verify that the log file was created at /var/log/httpd/modsec_audit.log**

* ls -l /var/log/httpd/modsec_audit.log

## 4a. Core Ruleset Configuration
I can get the custom rule sets from the official repo. These rule sets are automatically symlinked to the activated rules and are made effective on install by default

* cd ..
* cd conf.d
* sudo dnf -y install mod_security_crs

Now I review the directory /etc/httpd/modsecurity.d/activated_rules to make sure that the rules were loaded.

## 4b. Core Ruleset Modification
Go to /etc/httpd/modsecurity.d/activated_rules and do the following:

* cd /etc/httpd/modsecurity.d/activated_rules
* vi modsecurity_crs_21_protocol_anomalies.conf

Find and comment out (#) the rule to "Check that the host header is not an IP address" 

