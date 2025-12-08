# 09/12
This week, I updated the UI and made changes where we had issues. While debugging, there was a problem on the home page with the Sign-in/Sign-up buttons, where when "Sign Up" was clicked, the login form would pop up instead of the registration form. I fixed this by changing the React logic to ensure that the buttons function properly, allowing a user to input an email, username, and password. We still need to get authentication working, but once that's done, I'll add a Profile page, where users will be able to see their data and progress.

jdob: ✅ 

# 09/19
For this week, I downloaded PostgreSQL and setup the database using the structure that George made last week. I have my own database locally now that I've been using to test the app. On the frontend, I made some fixes in the UI to correctly display a user's username on the Profile page, and I added the ability for a user to edit their profile and update their information (username and email), while also handling the changes in the database. On the backend, I added an API route and integrated it with the frontend to ensure that changes can be made directly from the Profile page. I tested it in pgAdmin to make sure that the changes were being saved. I've also been looking into how we are going to deploy our app, so I'll keep working on that next week.

jdob: ✅ 

# 09/26
This week, I spent a lot of time researching on how to deploy a full-stack web app, and I finally tried deploying our app with Railway, but I ran into a couple issues throughout the process. I started by creating a new service and connecting our repository for Railway to handle the building process, and I got the frontend working, but I couldn't get the frontend and backend to work at the same time. I also created a separate PostgreSQL database in Railway and uploaded my existing tables from my local database to match the structure. I tried updating the backend code to match the variables given on Railway for the database, but I kept on getting errors. I also helped debug the game logic this week and we were able to get a little further in a game, but there were still a lot of issues that need to be resolved. Next week, I'm going to keep working on deploying the app on Railway and make sure it is up and running.

jdob: ✅ 

# 10/03
This week, I kept on having issues with Railway, so I decided to look for different ways to deploy the app. I made a copy of our repo on my GitHub so that I could test deploying it and make changes without messing up our main repo. I did a lot of research on AWS, and I finally got the app deployed with our code. I made an environment on Elastic Beanstalk and a PostgreSQL database on AWS and linked them with each other. I also needed to update the server.js and database.js code to get the backend to work on AWS. Now, the app is functional for the most part, but there's still a couple issues. The frontend is working and a user can sign in and create an account, but the tables aren't loading in the dashboard, which I assume means there's something wrong with the table I made for the poker tables in the database. Next week, I'm going to focus on getting the poker tables to appear and make sure games are working.

jdob: ✅ 

# 10/10
This week, I continued with trying to fix the issues I had with AWS from last week. I worked with Fatih to fix the tables in our PostgreSQL database on AWS, and I added in the data for each poker table to make sure it matched the database we had locally. The database should be fine now, but there's still some issues. The sign-in and user profile pages are working and are able to communicate with the database, but it's still showing errors for the different games. After break, I'll keep working to figure out what's causing the issues to make sure it's running smoothly.

jdob: ✅ 

# 10/17

_Fall Break, no status needed_

# 10/24
This week, I finally got our app deployed on AWS. I was having lots of issues with Elastic Beanstalk, so I abandoned that completely and I switched to using an EC2 instance and building the app on a Ubuntu virtual machine. I connected it with our AWS database, so now a user can log in or sign up and the tables are being displayed correctly. Overall, the app is running on AWS without issues now. Now that it's deployed, we can focus on updating the database to be able to store specific hands for each user and track their gameplay. As we make changes to our app, we'll be able to rebuild and redeploy it on AWS to make sure that everything is up to date.

jdob: ✅ 
This is cool, happy to see you guys getting experience with a public cloud.

# 10/31
This week, I got a free subdomain for our app to use, so our project is now reachable on the internet over HTTPS. I also added the ability for a user to leave a table and rejoin. Since our app is deployed now, this has made it a lot easier and faster for us to test games with multiple players. We all were able to go to the URL on our own laptops, make accounts, and start testing games together. Right now, there's a lot of bugs when more than 2 people are playing, especially when we tried leaving and rejoining in the middle of a game. For example, there was an issue where the third player was dealt cards, but wasn't able to see them on their screen. Next week, we can work on fixing these issues and getting games with multiple players to run more smoothly.

jdob: ✅ 

# 11/07
This week, I worked with Fatih to update our database on AWS. Fatih added a lot of new functionality that required a couple updates to the database, so I added the necessary tables from the command line, and now user statistics are updating normally and a user can visit their profile page to view past played hands. This includes what moves were made, how much each player won, and other info. I uploaded all of the updated code to AWS, so the latest version of our app is deployed now. Next week, I'm going to keep looking into how to get multiplayer games working and try to fix the remaining bugs that we still have with that.

jdob: ✅ 

# 11/14
This week, I fixed some of the game logic with checking and calling. Right now, there are a few instances where a player needs to press the "check" button twice in a row to give the turn to the next player. I also ran into a couple instances where a user calls, and then has to press check again in the same turn. I fixed an instance where it was forcing the big blind to press check twice in a row in a game with two players, and so far I haven't run into this issue with more 3 or more players. Next week, I'm going to keep on testing games to find other instances where a player needs to make two moves in a row, and fix the logic from there.

jdob: ✅ 

# 11/21
I made a couple updates to the table UI, but I ran into a couple issues, especially with trying to move the cards around the user avatar. I fixed an issue where when a player joined in the middle of the game, they were still being dealt cards, despite not being an active player. Now, the cards are being dealt correctly and it follows the logic of waiting to play a hand at a poker table. The cards are still overflowing off the table a bit, especially for the user at the bottom of the table. Next week, I'm going to keep trying to get the cards to stay on the table for each player and get rid of the overflow, and possibly make the layout cleaner for mobile.

jdob: ✅ 

# 11/28

_Thanksgiving Break no status needed_

# 12/05
Working on this project this semester was a great experience. I'd played poker a little bit before this year, so I liked the idea, and I think our end product was great. I enjoyed getting more experience and improving my skills using AWS, PostgreSQL, and React. I'm glad I got to use AWS for the first time when deploying our application. It was very challenging at the beginning when using it for the first time, but I think it's cool we got it up and running with a free domain. Overall, I definitely learned a lot and it would be fun to work on it more.

jdob: ✅ 