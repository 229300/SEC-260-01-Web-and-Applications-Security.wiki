### Installing MySQL on an Apache PHP Server (LAMP Stack)

Using my VM from the PHP Shell Lab (Rocky VM 1)
1. Need to install the php-mysql package:
* Type: dnf install -y php-mysqlnd

2. Make sure that your server has an IP address and Internet Connectivity (it does)

### Install MySQL
1. Install MariaDB, which is a community-developed fork of MySQL:
* Type: dnf install -y mariadb-server mariadb

2. Start the service:
* Type: systemctl start mariadb

3. Enable and Set MySQL to start on server boot, then check status:
* Type: systemctl enable mariadb.service
* Type: systemctl status mariadb | grep -i "active"

4. Run this command to finish setting up the installation:
* Type: mysql_secure_installation

5. You will be asked for the root password. Because you didn't set it earlier, press Enter to set a password now. **Remember your password!**

6. Type "Y" to set the root password **(I already had a password read the questions)**.

7. Enter and confirm the new password.

8. **You will be asked more questions as part of the security configuration. It is a best practice to respond "Y" to these system prompts**

9. Configure MySQL support for PHP
* Type: dnf install -y php php-mysqlnd
* Enter "Y" to install

10. Restart Apache:
* Type: systemctl restart httpd.service

11. Test PHP processing on Apache

## Already had step 12 completed
12. Create a new PHP file under the /var/www/html directory:
* Type: nano /var/www/html/info.php
When the file opens, type in the following code:

<img width="168" height="120" alt="image" src="https://github.com/user-attachments/assets/6dfc96e0-3f1b-4c29-a956-03b6a70f8235" />

Save and close the file:
* Control s
* Control x

To verify it worked, type this URL in your browser:
* Type: http://10.0.17.151/info.php

13. Submit Screenshot of PHP.Info File:
<img width="1418" height="1067" alt="image" src="https://github.com/user-attachments/assets/19f04343-f433-4cda-9e89-11f9c7fc0f9e" />

14. Screenshot of successful install of MySQL:
* Type: mysql --version
* Type: mysqladmin -u root -p version

Looks like:
<img width="951" height="304" alt="image" src="https://github.com/user-attachments/assets/caadc79b-af07-43e0-b069-ed68e1f9d68d" />
