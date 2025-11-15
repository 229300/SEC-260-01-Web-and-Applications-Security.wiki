## Basic Operations with MySQL
Log into your MySQL Server:

* Type: mysql -u root -p

Showing existing databases:
* Type: SHOW DATABASES;

Looks like:
<img width="1059" height="426" alt="image" src="https://github.com/user-attachments/assets/7e05dcd2-3b87-4417-9393-9a8d97d4d526" />

* [SHOW DATABASESLinks to an external site.](http://dev.mysql.com/doc/refman/5.7/en/show-databases.html)

### Examples using LIKE:
<img width="1416" height="1157" alt="image" src="https://github.com/user-attachments/assets/b51cb88a-8d9c-4fd3-ad08-8f90c2aa16f2" />

### Examples using WHERE:
<img width="1416" height="754" alt="image" src="https://github.com/user-attachments/assets/558a002d-1f0b-4d21-9a42-1f9f0004c14e" />

Looks like:
<img width="816" height="176" alt="image" src="https://github.com/user-attachments/assets/035b8097-91d0-4bb0-bfc5-86676025e37d" />

Creating a new database (Pets in this case):
* Type: CREATE DATABASE pets;

Looks like:
<img width="351" height="56" alt="image" src="https://github.com/user-attachments/assets/9f83dac1-31a3-4ea8-9211-b504ca5fb0c4" />


Check if the database has been created:
* Type: SHOW DATABASES;

Looks like:
<img width="305" height="219" alt="image" src="https://github.com/user-attachments/assets/f3627116-7f8d-43be-9f41-bb0af24365b0" />

Creating a table inside a database.  First, pick the database in which you want to create the table with a [USELinks to an external site.](http://dev.mysql.com/doc/refman/5.7/en/use.html) statement