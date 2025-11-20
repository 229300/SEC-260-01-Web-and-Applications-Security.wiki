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
For this challenge, I will create an html form to look up a cat's birthday from my **'pets'** database.  

To do this, I must exit (type: exit) **MariaDB** and create two files in my **/var/www/html** directory:

1. **birthday.html: this file has the form that I can browse to and enter a cat's name**
* Type: nano birthday.html
* <img width="502" height="343" alt="{341E2355-E20D-498D-83FC-FE27F2D33184}" src="https://github.com/user-attachments/assets/d5e8542d-0126-4dee-9d50-c6db98b0ae68" />
* Mine looks like: 
<img width="747" height="235" alt="{DCE7D1F0-7A4B-44C1-B9BD-548D734C1509}" src="https://github.com/user-attachments/assets/d73fd73d-6ec2-4037-9499-31fa6fab21e2" />



2. **birthday.php: the php script that the birthday.html form calls and performs a query in the mysql database**

* Type: nano birthday.php
* Follow Teacher example:
<img width="1618" height="1600" alt="image" src="https://github.com/user-attachments/assets/c62b05de-0ff8-457d-9075-c75ec3568eb6" />
* Mine looks like:
<img width="1570" height="1624" alt="image" src="https://github.com/user-attachments/assets/7bf7786b-decd-4058-ae60-caa66050e4fd" />
* Successful Lookup:
<img width="581" height="202" alt="image" src="https://github.com/user-attachments/assets/03ddaf06-0f8c-4e54-aec5-1a96e9c69668" />
***


## Challenge 2
1. It is easiest to modify the birthday page/script for this challenge so make copies of birthday.html and birthday.php as owner.html and owner.php
* cd /var/www/html
* sudo cp birthday.html owner.html
* sudo cp birthday.php owner.php

***

##### You can also copy multiple files at once: 
##### sudo cp /var/www/html/birthday.html /var/www/html/owner.html
##### sudo cp /var/www/html/birthday.php /var/www/html/owner.php
***



2. Modify owner.html so that the form asks for owner's last name and then **calls owner.php** / In addition to the text changes, **update name="name" to name="owner"** for the input box.
* nano owner.html
* When done script looks like:
<img width="817" height="293" alt="image" src="https://github.com/user-attachments/assets/d1f75332-cf48-456f-88c4-2dfce05bc853" />
* Control s
* Control x
* Successful lookup:
<img width="531" height="185" alt="image" src="https://github.com/user-attachments/assets/d47ee5ac-338c-4c10-9d03-f5ed63bfd3c9" />





3. Modify owner.php so it looks up and displays the cat record for that owner.

* The POST parameter is now called "owner"
* Update the echo line to have the different fields from the database display for the cat's record.
* <img width="118" height="45" alt="image" src="https://github.com/user-attachments/assets/1ec3e50d-5bb9-4a05-bc8d-c98934e5f6db" /> adds a line break if you want them on different lines.

* Complete script looks like:
<img width="1453" height="1624" alt="image" src="https://github.com/user-attachments/assets/c250a3ac-8f22-4ddd-a1e3-f9baf942528c" />

* Successful lookup: 
<img width="541" height="194" alt="image" src="https://github.com/user-attachments/assets/11dffbbd-44c3-4e00-875c-34c99d1cbac3" />


## Challenge 3 - SQL Injection

The forms and scripts we have created are vulnerable to SQL injection!  The challenge is to see if you can display all cat's birthdays (birthdate form) and/or records (owner form) using SQL injection.

Hints:

The key is closely reviewing the "$query = syntax" section.  Spend some time writing out what the query would look like as it is passed to the database.

You will want to add an OR statement to the WHERE clause that is always true.

Pay attention to the single quotes!


Reasoning: 
* <img width="1416" height="1276" alt="image" src="https://github.com/user-attachments/assets/ea714775-5b59-477f-98cb-e19928030de3" />
* <img width="1387" height="821" alt="image" src="https://github.com/user-attachments/assets/216ec656-6836-4ccd-9a9a-fe4a639bcda4" />
* <img width="1373" height="641" alt="image" src="https://github.com/user-attachments/assets/dff7ff40-acec-4801-9c52-85315e01a19a" />


On birthday.html:
* Mine: After typing ' OR '1'='1 it does in fact list all cats:
<img width="558" height="160" alt="image" src="https://github.com/user-attachments/assets/6da7362e-3327-41ac-9368-1d04d806e5fa" />

On owner.html:
* Type: ' OR '1'='1 (it does in fact list all owners):
<img width="544" height="316" alt="image" src="https://github.com/user-attachments/assets/7ed64dc0-b2b1-4937-a4a0-0fdff2b17b49" />
* Successful SQL Injection: <img width="549" height="317" alt="image" src="https://github.com/user-attachments/assets/fa4990c2-2d0c-43db-b8da-9f08f71ca0ee" />





