## Pre-Lab Work
For this lab I use the Apache server from the Mod_Security Lab (Rocky 1)

1. If you have not done so already- Remove the "123 Testing Page"

edit the file /etc/httpd/conf.d/welcome.conf

Comment out all the lines (put a # at start of line) between

# I have already disabled it by: Renaming /etc/httpd/conf.d/welcome.conf to something that does not end in "conf" so that Apache does not load it.

* sudo mv /etc/httpd/conf.d/welcome.conf /etc/httpd/conf.d/welcome.conf.bak

## Introduction
* sudo dnf install -y httpd httpd-devel gcc
* sudo dnf search mod_qos

If a mod_qos RPM exists install it

* sudo dnf install -y mod_qos
* sudo systemctl restart httpd
* sudo systemctl status httpd
* sudo httpd -M | grep qos

Should print: qos_module (shared)

### Create /etc/httpd/conf.d/mod_qos.conf

* sudo vi /etc/httpd/conf.d/mod_qos.conf

## Paste or type your mod_qos directives into this file, then save and exit the editor:

<img width="1418" height="896" alt="image" src="https://github.com/user-attachments/assets/6e3fda9f-50c6-4d6f-8088-92efd1c5a616" />


### Restart Apache
* apachectl -t

Syntax OK:
<img width="1418" height="112" alt="image" src="https://github.com/user-attachments/assets/3348219e-1e07-4985-b9a3-75d9e385bfa7" />

* sudo systemctl restart httpd

### Test from another VM (Windows/Kali):

Browser: open http://10.0.17.151/, then press Ctrl+R or click refresh multiple times quickly.


***

# SECOND TRY
