1. Connect to your mysql configuration 
* Type: mysql -u root -p

2. Check to see that the pets database is present
* Type: SHOW DATABASES;

3. First, we need to create a new MySQL user that Apache/PHP will use to access the DB
* Example:  CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';

* Mine:  CREATE USER 'daniel'@'localhost' IDENTIFIED BY 'ilovemygirlsomuch';

Looks like: 
<img width="708" height="49" alt="{A132B619-190C-4E80-B888-DB44F9FF5875}" src="https://github.com/user-attachments/assets/981e14be-fe65-40e7-bb88-ce8f1f536e95" />


4. Next:
* Example:
* GRANT ALL PRIVILEGES ON pets.* To 'user'@'localhost' IDENTIFIED BY 'password';

* GRANT ALL PRIVILEGES ON pets.* To 'daniel'@'localhost' IDENTIFIED BY 'ilovemygirlsomuch';

Looks like: 
<img width="872" height="46" alt="{7BDAD1B2-E6C4-4110-83E8-1C03EBF9CC02}" src="https://github.com/user-attachments/assets/5d9fe407-b4ea-4c4d-bfbb-c23418ec22be" />

5. Exit MySQL **(type: exit)** and then log back in as my new user **(mysql -u user -p)** to verify the account works and that I can access the pets database.
* Type: mysql -u daniel -p
* I'm prompted for a password (I use the password i set for **daniel** not root

Once I'm in, it looks like: 
<img width="706" height="180" alt="{45B59F48-4CFB-45BA-A838-1BDEE209A2D0}" src="https://github.com/user-attachments/assets/aec7c626-dab3-4455-859c-6366a0053fd8" />



## Challenge 1 - Cat birthday lookup form and script