# 09/12
Installed PostgreSQL and created a database on there called poker_db. Was able to get that set up to VS Code CLI and have "pgAdmin 4" as a GUI to visualize the database and entries. Set up a server folder to handle requests from front end (specifically focuses on users signing up as a start), as well as a connection from PostgreSQL to the database (server.js and db.js respectively). Also updated the registration form to send a POST request to the server with the user's username, email, and password (just a start). Next steps will be to validate the sign up / sign in forms and start sending the actual data to the database. Need to create a consistent schema for the user's profile, as well as the poker data. Thinking about breaking down the hand information by tables for now (aka different $ stakes), but also per player is not a bad idea.

jdob: ✅ 

# 09/19
Planned out the scope and idea of our main home page after log in where we will host our different tables of different stakes. I worked on the sign up and sign in validation, to make sure our users and entering valid information for both processes. We are now hashing the user's passwords with bcrypt, and would be checking the password hashes for the sign in process. We are also checking that all fields are present/filled in before a sign up/in and confirming that the username and emails don't already exist in the database. We verify that the email format is [something@something.something] and require the password to be at least 6 characters with no restriction on allowed characters. The front end checks that the password and confirm password fields in the sign up match.

jdob: ✅ 

# 09/26
I worked on implementing the card visuals and dealing animations inside of the poker game. We now display images for the user's cards and for the community cards. The dealing animation shows an invisible deck in the center that deals one card at a time in the order of the player's positions, until all players have two. Users only see their own two cards, and see two face down cards for their opponents. I also started experimenting with our basic game logic, taking notes of the bugs and things that need to be Fixed. Players can currently raise, check, fold, or go all in. The standard way would be for players to be able to bet, check, or fold. Only raising is possible when facing a bet, and all in is not necessary as that can be handled through a bet. Right now, when a player gets stacked (loses all their chips), there is no ability to rebuy more chips at the current seat. When this happens heads up (two players), the game freezes. The leave seat is not currently being handled and when someone rejoins the table, it is as if they never left. Players should also be able to choose their specific seat at the table, and currently, this is being handled through a "join seat" button and the game randomly chooses. I'm sure we'll run into 700 more issues, but these were the initial things I picked up on.

jdob: ✅ 
The issues you mentioned that you ran into are great interview fodder. Don't be afraid to talk about the problems you ran into; it shows you put in the time to actually know what's going on.

# 10/03
Worked on poker game logic, specifically pre flop logic. Switched the buttons which affects the backend logic, so more work needed there. Removed the all-in button as that will be handled through betting or raising. When facing no aggression, changed to only fold, check, or bet. (Unless in the one scenario where it is a limped pot to the big blind, in the case fold, check, or raise - this works now). When facing action, changed to fold, call, raise. Issue is that now this triggered 7,000 bugs elsewhere, but this was necessary to move forward, so that is where my continued focus will be. Folding now acts the same as checking, and betting doesn't work as it did before. This was expected as betting was being handled through single raises, and there was reliance on the all in button.

jdob: ✅ "Issue is that now this triggered 7,000 bugs elsewhere, but this was necessary to move forward" -- welcome to the industry :)

# 10/10
Still on game logic, still ways to go. Fixed the issue with folding, and now that works where it removes the player from the hand when they fold. When heads up between two player, it ends the specific hand, and with some delay, proceeds to the next hand with the correct updated player $ amounts. That is what we wanted. Betting is giving issues (although raising works fine pre-flop), and there was a problem with the player ID being stored inconsistently either as string or number. I fixed that so they are being stored consistently as strings, and added some logging to help with the debugging.   

jdob: ✅ 

# 10/17

_Fall Break, no status needed_

# 10/24
Worked on game logic again. Was able to fix the betting logic through the validation which was previously ignoring that. Re-raising also works (raising a raise) but the math behind it was not set up to the default correctly. We want the default raise amount to be the smallest legal raise, which is at least equal to the size of the previous raise or bet, so I am implementing that logic as well. Checking, betting, raising, folding, re-raising all seem to be working at the moment, so we should have a functional game, even if it doesn't look super visually appealing. Going to keep trying to break it, but if it works, we can start to focus on storing the hands themselves in the database.

jdob: ✅ 

# 10/31
Said it before, but the re-raising logic actually works now. There was an issue with min clicking - I should be able to bet 10, get raised 20 (10 on the 10), then to 30 (10 on the 20), etc. All raising logic works now. There was also a bug where if one player covered another, when going all in, they wouldn't let the player with less chips call stating they didn't have enough money. Fixed this logic so it converts to an all in and returns the amount back to player. If I have 1500 and opponent has 500, if I bet 1500, he can call his 500, and the remaining 1000 gets sent back to me. I also make the betting/raising screen better as users have buttons now if they want to be min, 1/2 pot, 3/4 pot, or go all in. I also made it so if someone bets 999999 or something like that, it defaults to their chip stack or the max possible bet. Lot of bugginess when having several users join and leave the table, mid hand, and stuff like that.

jdob: ✅ 

# 11/07
Game logic should be good to go all around except for one specific bug dealing where all players check twice on the river. Looking to fix this, as well as being able to include players in the next hand if they join in a specific hand. Right now, as soon as 2 players join the table, the game starts and cards are dealt. If a third joins in the middle of the hand, they are incorrectly dealt 2 cards face down that they can't even see. Need to get rid of that. After the hand with 2 players finishes, the 3rd player should immediately join the next hand. This is not the case, and they are currently excluded. This is not just for a 3rd player, and it's for anyone else (3,4,5,6 people) that joins after 2 players. Want to tackle these bugs before sprint presentation. 

jdob: ✅ 

# 11/14
Get the UI to look better, make sure cards don't overlap. If you go to bet with multiple players, the cards appear on top of the betting screen, need to fix that so they appear in the background. Covering issue was semi-fixed where a player with more than you goes all in, but if they call, they take the entire pot which is incorrect. If I have 500 and you have 200, if you go all in for 500 it allows me to call my 200, but if the guy with 200 wins, he gets 700 instead of 400. So I fixed half of this last time, need to get it working entirely.

jdob: ✅ 

# 11/21
Fixing showdown issue where there is no longer a double check forced on players, and after river actions the hand goes straight to showdown and hand reveal. Now announces the correct winning hand and the 5 card hand made if it makes it to showdown (no 5 card hand shown if won off a fold). Fixed calculations with 1/2 and 3/4 and fixed min bet bug where user has less chips than BB. Adding feature to rebuy at the table if you lose your stack, want to add feature to toggle between $/BB.

jdob: ✅ 

# 11/28

_Thanksgiving Break no status needed_

# 12/05
I am biased because I love poker and have had this idea to review my hands for a while, so I thoroughly enjoyed the project. The game logic got tough at points and there were more edge cases that we had not thought about, but it turned out nicely. I think we planned it quite well, and surprisingly were able to achieve the goals we had set back in August. I would like to continue working on the project and hopefully scale it so we can get actual users.

jdob: ✅ I love watching people talk about things they love. I'm not into poker, but I couldn't help but get caught up in how much you knew about it. Jokes aside, I totally understand your self-critical sprint reviews; I'm very much the same way. Keep that sort of self-reflection... just know when to fake the excitement that everything went right :)