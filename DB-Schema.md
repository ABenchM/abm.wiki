ABM Database Schema

1. "**user**" table is modified to add more fields, the “name” field is made the PRIMARY key to uniquely identify every user.

1. a. For the > User Profile> , to edit the data.
The following fields are saved in the database:
* affiliation
* email
* firstname
* lastname

1. b. To lock and unlock the user account, the following field is added:
* locked

***

2. “**reset_token**” table is newly added for the “Reset password API” which will allow the user to reset the password if forgotten. 
The following fields are included
* username – the user requesting the password reset, also the foreign key referencing the "name" column of "user" table.
* expired_period- the time limit for the user to reset the password.
* token- the reset password token

***
