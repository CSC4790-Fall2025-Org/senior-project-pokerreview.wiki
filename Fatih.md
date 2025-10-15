
# 09/12

For the frontend, I focused on creating a UI using React with TypeScript as the core framework. I implemented an authentication system with reusable components, including custom Button, Input, and Modal components, and then I styled them all with Tailwind CSS. I created a home page with a hero section and integrated authentication modals that allow users to switch between login and registration. The plan is to have this as the first page the user sees. For new users, they can get some information about the website, and then they can sign in. (Might have a monthly subscription, and we can list different pricing plans, but not sure if we’ll go down that line.) Main issues I ran into were setting up the right TypeScript configurations. Also, getting Tailwind to work was really annoying. Currently, the authentication is mocked with simulated API calls, but the entire structure is designed to easily integrate with the actual backend API that George is working on. I think, for the most part, the front end is ready to connect to real endpoints. Once the database schema and server routes are finalized, we should start working on game logic

jdob: ✅ 

# 09/19

For this week, I started by installing PostgreSQL and implementing the database setup that George created. Right now, we all have our own databases, and we’re running everything locally, but Mark is researching how we can deploy all of this to the cloud so we have one database that every user can interact with. After I had the database set up and working, I decided to work on the dashboard that the user will be greeted with once they log in and are authorized. George is working on implementing the authentication side of things, so currently, it doesn’t detect who the user is; it just says testuser. I created a working version of what the dashboard will look like with the tables and all of the information listed for each table, like the stakes, number of players, and other information about the table. We decided that there will always be active tables, but I added a “create new table” button too, which I will work on implementing next week. I plan to keep working on the dashboard once we have a working table view and implement the game logic. Additionally, I got a profile page set up as well. On the dashboard, the user can click on the top right section to be taken to their profile or to sign out. In the profile page, the user can change their information and see information on how they have been performing. We plan to use all of this info to send prompts to the AI poker coach to get a detailed review and look for areas to improve. Currently, user performance information is not being stored in the database, but that’s something we plan to work on.

jdob: ✅ 

# 09/26
This week, I focused on implementing the table view and the game logic. After I finished the dashboard last week, I moved on to creating the actual poker interface where users can join and play games. The table view includes a visual presentation of the poker table with player positions and betting controls. I implemented the basic game mechanics, betting rounds, hand evaluation, and pot management, but there are still a lot of bugs, and the game isn't fully playable yet. We can still play simple games, but a lot of the time, it gets into a weird loop where it can't detect whose turn it is. Spent hours debugging this issue, and I got it working to an extent, but certain actions still cause it to get stuck in the loop. Determining the winner was also tricky, especially handling edge cases. Currently, the game works. Once the second player joins a table, the game starts, and you can see the cards that you are dealt. After I finished implementing the basics of the game logic, George started working on getting animations going and adding some card images. For next steps, we want to deploy it and fix the game logic. Then we will have a proper logging strategy to log every player's moves, so we can prompt that and send it to GPT for analysis

jdob: ✅ 

# 10/03
This week, I worked on fixing some game logic bugs that I had left unfixed from last week, and I also expanded the database schema to properly track game information. After George reworked the pre-flop betting logic and removed the all-in button, I had to update several parts of the game flow to accommodate these changes. The main issue was that the action validation system wasn't properly distinguishing between scenarios where a player faced aggression vs no aggression, which was causing the turn detection loop we've been dealing with for weeks. Also, I created new database tables to log all game actions and hand histories. Before this week, we were only storing basic user information, but now we have proper tables for games, hands, actions, and participants. Still not at the level of information we need to be able to make prompts to an AI model, but we're making progress to get there. I also added foreign key relationships between these tables to maintain data integrity and make queries more efficient. There are still some edge cases to go over, especially around the river and determining winners when multiple players are all-in, but the game is much more stable now, and we're getting closer to having something we can actually deploy and test with real users.

jdob: ✅ 

# 10/10
For this week, I'm starting to turn my attention more toward logging the game events. At least for now, I want to start focusing on the logging aspect of it and leave the game logic to George. So I was working on finalizing some of the table data that we have and started saving actual values in the database so that we can start logging the game information to send to GPT. I also got a new file to get information from the database and log the game information to send to GPT. I also worked together with Mark to get the tables aligned on AWS because Mark is currently working on getting everything deployed. I also did some research into prompt engineering so that we get the best output after sending over the log to GPT.  My next goal is to refine the structure of the logs to make them more readable and complete to send to GPT.

jdob: ✅ 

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