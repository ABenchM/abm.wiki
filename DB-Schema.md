ABM Database Schema

"**user**" table is modified to add more fields, the “name” field is made the PRIMARY key to uniquely identify every user.

a. For the > User Profile> , to edit the data.
The following fields are saved in the database:
* affiliation
* email
* firstname
* lastname

b. To lock and unlock the user account, the following field is added:
* locked

***

“**reset_token**” table is newly added for the “Reset password API” which will allow the user to reset the password if forgotten. 
The following fields are included
* username – the user requesting the password reset, also the foreign key referencing the "name" column of "user" table.
* expired_period- the time limit for the user to reset the password.
* token- the reset password token

***
"**collection**" table is modified to 1 field:
* isActive - the status whether this collection is activated(1) / deactivated(0) 

Whereas the other fields in the "**collection**" table are as follows:

| Field         | Type         | Null | Key | Default |

+---------------+--------------+------+-----+---------+

| id            | varchar(255) | NO   | PRI | NULL    |       
| description   | tinytext     | YES  |     | NULL    |       
| name          | varchar(255) | YES  |     | NULL    |       
| user          | varchar(255) | YES  |     | NULL    |       
| privateStatus | tinyint(4)   | YES  |     | 0       |       
| creation_date | datetime     | YES  |     | NULL    |       

***
