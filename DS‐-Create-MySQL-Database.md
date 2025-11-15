## Basic Operations with MySQL
Logging into my MySQL Server:

* Type: mysql -u root -p

Showing existing databases:
* Type: SHOW DATABASES;

Looks like:
<img width="1059" height="426" alt="image" src="https://github.com/user-attachments/assets/7e05dcd2-3b87-4417-9393-9a8d97d4d526" />

* [SHOW DATABASES](http://dev.mysql.com/doc/refman/5.7/en/show-databases.html)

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

Now looks like:
<img width="305" height="219" alt="image" src="https://github.com/user-attachments/assets/f3627116-7f8d-43be-9f41-bb0af24365b0" />

Creating a table inside a database.  First, pick the database in which you want to create the table with a [USE](http://dev.mysql.com/doc/refman/5.7/en/use.html) statement:

Change the Database (to pets):
* Type: USE pets

Looks like:
<img width="254" height="61" alt="image" src="https://github.com/user-attachments/assets/4ee0cb38-0bfc-488d-b6c4-3fb3585d45cc" />

The **USE** statement tells MySQL to use **pets** as my current database for the next statements I type. Next, create a table with a [CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/create-table.html) statement:

Teacher example:
<img width="1370" height="272" alt="image" src="https://github.com/user-attachments/assets/d1fe54e7-5ebf-4948-b38d-72aa4c853579" />


* Type: CREATE TABLE cats

* Now I am prompted with a new arrow every time I hit Enter.  This signifies the separate lines: ->. Also the commas [,] are at the end of every line except the last.

* With big gaps I'm using 3 spaces (they might not be necessary, one space may work)

Looks like:
<img width="464" height="204" alt="image" src="https://github.com/user-attachments/assets/b18ed403-b477-41ee-9d43-1bda5c0bae6f" />


# If I create a table by mistake and want to delete it:
* Type: DROP TABLE [blank];

***

# It seems a table won't be created unless all the syntax is correct which means if there's a mistake the table won't be created

***

##### Note: Data types you can use in each column are explained in [Data Types](http://dev.mysql.com/doc/refman/5.7/en/data-types.html). [Using Primary Keys](http://dev.mysql.com/doc/refman/5.7/en/optimizing-primary-keys.html) explains the concept of a primary key. What follows a **# on each line is a comment, which is ignored by the mysql client**; see [Comment Syntax](http://dev.mysql.com/doc/refman/5.7/en/comments.html) for other comment styles.

***

Check if the table has been created with a [SHOW TABLES](http://dev.mysql.com/doc/refman/5.7/en/show-tables.html) statement:

* Type: SHOW TABLES;

Looks like:
<img width="361" height="172" alt="image" src="https://github.com/user-attachments/assets/b79e942d-dbad-4d0d-8e0a-7ea64944401a" />
***


[DESCRIBE](http://dev.mysql.com/doc/refman/5.7/en/explain.html) shows information on all columns of a table:

* Type: DESCRIBE cats;

Looks like:
<img width="624" height="234" alt="image" src="https://github.com/user-attachments/assets/a4f0a946-d9dc-4374-a02e-f0f1af903c83" />
***

Adding records into a table.  Use, an [INSERT...VALUES](http://dev.mysql.com/doc/refman/5.7/en/insert.html) statement:

Teacher example:
<img width="713" height="168" alt="image" src="https://github.com/user-attachments/assets/f5d5668a-8bd6-4047-863c-45a94adc6028" />

* Type: INSERT INTO cats ( name, owner, birth ) VALUES

When complete mine looks like:
<img width="581" height="161" alt="image" src="https://github.com/user-attachments/assets/b43ea545-1e77-4f82-9092-3e44fdd5199d" />


##### Note: See [Literal Values](http://dev.mysql.com/doc/refman/5.7/en/literals.html) for how to write string, date, and other kinds of literals in MySQL.
***


Retrieving records from a table.  Use a [SELECT](http://dev.mysql.com/doc/refman/5.7/en/select.html) statement, and [*] to match all columns:

Teacher example:
<img width="734" height="301" alt="image" src="https://github.com/user-attachments/assets/e64e8cf4-1ce2-40b5-8407-c5db5cbe93cf" />

* Type: SELECT * FROM cats;

When complete mine looks like:
<img width="354" height="212" alt="image" src="https://github.com/user-attachments/assets/a5300716-c2fd-4e4e-85e7-2750b0fd0fb4" />
***

To select specific columns and rows by a certain condition using the WHERE clause:

* Type: SELECT name FROM cats WHERE owner = 'Charlie';

Should look like:
<img width="560" height="181" alt="image" src="https://github.com/user-attachments/assets/5e0dba3c-90cd-4bb7-a3c1-97712f4e9951" />
***

Deleting a record from a table.  Use a [DELETE](http://dev.mysql.com/doc/refman/5.7/en/delete.html) statement to delete a record from a table, specifying the criterion for deletion with the WHERE clause:

* Type: DELETE FROM cats WHERE name= 'Freya';

Looks like:
<img width="481" height="93" alt="image" src="https://github.com/user-attachments/assets/3384cd52-76f2-467c-8d74-a68cec4eb360" />


* Type: SELECT * FROM cats;

Looks like:
<img width="361" height="196" alt="image" src="https://github.com/user-attachments/assets/2f57ff23-9ed6-446a-b5c7-a11e6ba2bcfd" />


***

#### To add the cat "Freya" back to my cats table after deleting it, use the INSERT INTO statement in MariaDB.  Since my table’s ID column is set to auto-increment, I don't need to specify the ID value. It will be automatically assigned the next available number, being 4 (I believe).

Research: 
<img width="1337" height="549" alt="image" src="https://github.com/user-attachments/assets/230d9672-7bf0-4e1a-a883-4294a968db13" />


#### But in my case Freya was cat number 2 and I want it to return as such.  

Research:
<img width="1386" height="623" alt="image" src="https://github.com/user-attachments/assets/634aeeff-cbad-4db6-ba6d-a47521562b24" />

Check back:
* Type: SELECT * FROM cats;

Should look like:
<img width="949" height="470" alt="image" src="https://github.com/user-attachments/assets/59af9b73-be02-4d87-83df-0398c8fc2a99" />

***



Adding or deleting a column from a table.  Use an [ALTER TABLE...ADD](http://dev.mysql.com/doc/refman/5.7/en/alter-table.html) statement to add a column. You can use, for example, an AFTER clause to specify the location of the new column:

* Type: ALTER TABLE cats ADD gender CHAR(1) AFTER name;

Looks like:
<img width="571" height="103" alt="image" src="https://github.com/user-attachments/assets/dfd9a689-ea73-4219-a6a9-fadd61e088c7" />


***
Use [DESCRIBE](http://dev.mysql.com/doc/refman/5.7/en/explain.html) to check the result:

* Type: DESCRIBE cats;

Looks like:
<img width="637" height="247" alt="image" src="https://github.com/user-attachments/assets/30f9d464-b4a2-4521-b484-63a635710ab4" />

***

[SHOW CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/show-create-table.html) shows a [CREATE TABLE](http://dev.mysql.com/doc/refman/5.7/en/create-table.html) statement, which provides even more details on the table:

* Type: SHOW CREATE TABLE cats\G

Should look like:
<img width="734" height="266" alt="image" src="https://github.com/user-attachments/assets/751355ea-88ef-4a74-9eb8-3f5acce466f3" />


***

Now Use [ALTER TABLE...DROP](http://dev.mysql.com/doc/refman/5.7/en/alter-table.html) to **delete** a column:

* Type: ALTER TABLE cats DROP gender;

Now looks like:
<img width="648" height="301" alt="image" src="https://github.com/user-attachments/assets/0b86ff74-e97c-4e3d-81af-ba7900f393de" />

***

### How to exit

To exit the MySQL or MariaDB prompt after using mysql -u root -p, you can use any of these commands:

Type: 
* exit
* quit
* \q