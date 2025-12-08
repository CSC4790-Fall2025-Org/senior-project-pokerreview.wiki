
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
This week, I focused on building out the game logging system that I started working on before the break. I now have a logging service that tracks every action in a poker hand with timestamps. Things like when a hand starts, who posts blinds, every bet/call/raise/fold, when cards are dealt, etc. The log format matches what we were seeing on professional poker sites, which is exactly what we need for sending to GPT for analysis. I started working on the frontend to show the players the log during the game, but I'm still working on bugs with that. Currently struggling with balancing capturing enough detail for GPT without making the data too cluttered. Also, I think the amount of tokens we send with each prompt is really important, so I'm trying to structure it in a way to send us as much data while keeping the prompt as short as possible. I also had to make sure the logging doesn't slow down the game and that it captures actions at exactly the right moments. The next step is connecting this to the GPT API so we can actually start generating AI analysis of hands.

jdob: ✅ 

# 10/31
This week, I unfortunately had to work on the frontend again with implementing a visual aspect to the logging feature I have been working on for the last few weeks. But we now have a gorgeous modal on the frontend that shows exactly what happened after every hand that is played and who did what in detail. I also added an API route that fetches this data. I was stuck on a bug that was failing to detect the end of a hand, and I would have the data printing to the terminal, but struggled to save the data after the hand ended. But now the API works fine and returns a JSON format that we will now start sending to GPT, and we also have the data showing on the front end to the users in an appealing format as well. At this point, I think I can say we're done with logging, and next week I will finish the database side of logging and make our first calls to GPT.

jdob: ✅ 
 
# 11/07
After discussing with George and Mark, we decided to move the hand history modal to the profile page and instead list the game events on the side while in the table view. So I had to restructure the backend to remove hand history from being in the table view and put it in the profile page, and I had to change the database structure too, because for each hand history, we need to keep track of which table it was played at. I also added a new section on the table view that lists the game events, and it's even color-coded with important actions being displayed in red and other actions being displayed in gray. I also worked on the profile page to update actual user statistics. Now our users can see how they are performing, how much money they have made or lost, and other stats on their profile page, along with their hand history. This data is consistent among all tables and all hands played by the player. We decided to put a chatbot feature for each hand history, so I will start working on that next week.

jdob: ✅ 

# 11/14
This week, I got the multiple-player issue fixed. I prioritized this because we wanted to demo with real players in class during the sprint review. Our game would allow multiple players to join, but they would not be allowed to join the next hand. After fixing that game logic issue, I realized how having multiple players was causing some players to overfill the table, so I had to change the table dimensions. After fixing that, I changed the layout for the action buttons as well because the user would have to scroll down to see them. Then I made changes to the profile page, mainly with the layout of the stats that are displayed. For next week, I want to get back to working on connecting GPT.

jdob: ✅ 

# 11/21

This week, I finally got the AI feature working. I started with the front end and created a nice chat ui. The main issue that I got stuck on was that I couldn't call the OpenAI API directly from the frontend because of security reasons, so I had to create a backend route to handle the API calls instead. It works great now. We can have a full conversation about each specific hand. It is a bit slow, which I'm investigating, and also I think we need to capture more data during the game because the model keeps saying "with this limited data," so that's what I plan on looking into next week

jdob: ✅ 

# 11/28

_Thanksgiving Break no status needed_

# 12/05
In the past, our frontend was making calls to the backend every 10 seconds to check for updates on other players' moves and updates. This was very slow, and our deployed server was constantly under load. So I restructured the entire logic to use websockets instead of constantly making calls to the backend. This alleviated stress from the server and allowed for instant updates for everyone. I also completely changed the way that users are displayed on the table. The cards are bigger, and the user and their cards are put on a rectangle, so it's easier to associate which cards belong to whom. I also improved the visuals of the table view by improving the table visuals and bringing the action buttons to the side so the user doesn't have to scroll down anymore. I also started tracking more game events, like hole cards, along with community cards. This also helped me restructure the prompt we send to GPT, so now we get a better analysis response and can ask a wider range of questions. 

Overall, I liked the tech stack that we used. I learned about Typescript and Express for the first time and got to improve my skills with React and PostgreSQL. I would say the hardest part of the entire project was changing the entire logic to use websockets instead of the primitive approach we had going. I liked the clean separation between frontend/backend and the poker engine logic, but keeping game state synchronized between the server, database, and multiple clients was tricky and caused most of the bugs and headaches. I think the poker review idea is pretty cool, and I think we built a great website that has the potential to actually make money if we were to fine-tune some aspects of it.

jdob: ✅ Pivoting to websockets was an great -- albeit annoying -- experience. It happens quite a bit, changing a tech decision later on down the line. It's impossible to fully plan for, but at least you have one story where you likely figured out a way to better section things off in the future to try to mitigate something like this.