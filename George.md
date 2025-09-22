# 09/12
Installed PostgreSQL and created a database on there called poker_db. Was able to get that set up to VS Code CLI and have "pgAdmin 4" as a GUI to visualize the database and entries. Set up a server folder to handle requests from front end (specifically focuses on users signing up as a start), as well as a connection from PostgreSQL to the database (server.js and db.js respectively). Also updated the registration form to send a POST request to the server with the user's username, email, and password (just a start). Next steps will be to validate the sign up / sign in forms and start sending the actual data to the database. Need to create a consistent schema for the user's profile, as well as the poker data. Thinking about breaking down the hand information by tables for now (aka different $ stakes), but also per player is not a bad idea.

jdob: ✅ 

# 09/19
Planned out the scope and idea of our main home page after log in where we will host our different tables of different stakes. I worked on the sign up and sign in validation, to make sure our users and entering valid information for both processes. We are now hashing the user's passwords with bcrypt, and would be checking the password hashes for the sign in process. We are also checking that all fields are present/filled in before a sign up/in and confirming that the username and emails don't already exist in the database. We verify that the email format is [something@something.something] and require the password to be at least 6 characters with no restriction on allowed characters. The front end checks that the password and confirm password fields in the sign up match.

jdob: ✅ 

# 09/26

# 10/03

# 10/10

# 10/17

_Fall Break, no status needed_

# 10/24

# 10/31

# 11/07

# 11/14

# 11/21

# 11/28

_Thanksgiving Break no status needed_

# 12/05