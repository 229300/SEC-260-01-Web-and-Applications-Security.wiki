### Installing MySQL on an Apache PHP Server (LAMP Stack)

Using my VM from the PHP Shell Lab (Rocky VM 1)
1. Need to install the php-mysql package:
* Type: dnf install php-mysqlnd

2. Make sure that your server has an IP address and Internet Connectivity (it does)

### Install MySQL
1. Install MariaDB, which is a community-developed fork of MySQL:
* Type: dnf install mariadb-server mariadb

2. Start the service:
* Type: systemctl start mariadb

3. Set MySQL to start on server boot:
* Type: systemctl enable mariadb.service

4. Run this command to finish setting up the installation:
* Type: mysql_secure_installation

5. You will be asked for the root password. Because you didn't set it earlier, press Enter to set a password now. **Remember your password!**

6. Type "Y" to set the root password.

7. Enter and confirm the new password.

8. You will be asked more questions as part of the security configuration. It is a best practice to respond "Y" to these system prompts