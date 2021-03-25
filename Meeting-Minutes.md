## Team David Meeting Minutes:

### Meeting 09:00pm 23/03/2021 <br>

Write test for Game.js and socket.js - david <br>
Write test for backend sockets, also delete update restaurant and set preferences - tianren <br>
Write test for frontend sockets - andrew <br>
Double check Pull requests and Issues - daniel <br>

Everyone = add to wiki contributions <br>
Prahb is MIA <br>

### Meeting 08:00pm 19/03/2021 <br>
Todo <br>
David <br>
Test frontend sockets: countDown, endGame, joinRoom, newUser, nextRound,  <br>

Tianren <br>
Test frontend sockets: setPreferences, start  <br>
Test backend sockets: disconnect, joinRoom  <br>

Andrew <br>
Integrate with React: Even if it means editing the front end code, but most stuff should be there <br>
Have a ‘TEST’ game entity in backend for easy testing purposes <br>

Daniel <br>
Create Game Object in session.js api call <br>
Emit setPreferences can be added to api call <br>
Test Start.js in backend <br>

Prabh <br>
Test Game.js <br>

### Meeting 08:00pm 18/03/2021 <br>
We can try to integrate <br>
Test/Figure out how to mock? <br>

Apart from that there is not much left to do <br>

TODO: <br>
Import frontend socket Listeners into App.js <br>
Add socket function for join as user <br>
Add socket function for create group / host user <br>

Test cases <br>
backend/src/domain/models/Game.js - prabh <br>
backend/src/domain/models/SocketSession - andrew <br>
backend/src/domain/Games - tianren <br>

### Meeting 08:00pm 16/03/2021 <br>
Standup <br>
What's left <br>
What can we also do <br>

Andrew - consolidate naming for the sockets <br>
Daniel - start game 3 2 1 go, commit update preferences <br>
Tianren - smoke testing sockets <br>
David - Add sockets <br>

### Meeting 01:00 pm 14/03/2021 <br>
Went over generic backend architecture <br>
Assign Tasks <br>
Sockets <br>
Backend -> Frontend <br>

Daniel <br>
Update_preferences 4  <br>
Game_start 4 <br>

Andrew <br>
Next_round 4 <br>
finish_game/disconnect 2 <br>

Frontend -> Backend  <br>
Tianren <br>
join_room - roomid username 4 <br>
Send_vote 2 <br>
Game_start - host 2 <br>

Backend  <br>
David <br>
Games.js - [Game] 1 <br>
Game.js - Session 3 <br>
Session.js - class [users], preferences, host user id, restaurant votes, timer 2 <br>

### Meeting 05:00 pm 11/03/2021 <br>
After discussion of ideas and direction the project is going to go, our group will work on the websockets and backend architecture for the project. <br>
Demo of web sockets <br>

Action Items: <br>
Everyone go and learn sockets <br>
Meeting 08:00 pm 08/03/2021 <br>
Discuss ideas <br>
Machine Learning (recommender system) - we can't do it in a week <br>
Filter - cuisine, dietary requirements, age, cost, km, capacity, max number in list <br>

Tinder swiping to discover restaurants <br>
Info to display on a card: Google esque, stars, reviews, price, photos, menu <br>
	List is generated with filters (most important filter would be km) - when filtering, show the number of restaurants in stack. <br>
Google Map Browser to manually add restaurants  <br>
Super like function - if other people dislike, this still gets bumped <br>
So results of the entire swipe poll <br>
Randomizer - if they cant come to a conclusion, or are just hungry, we instantly give them a restaurant <br>

Shareable link <br>
Chats/Group <br>
Profiles - maybe, not needed for the moment, but that is the only negative <br>

### Meeting 11:59 am 08/03/2021 <br>

Go through Leader Miro <br>
Go through Group Miro <br>
Do MoodBoarding <br>

Go off and do 4 step sketch individually <br>
Next meeting 8pm 08/03/2021 <br>

## Team Michael Meeting Minutes:
### Meeting 8pm 24/03/2021
Michaels Team:
Attendance: Everyone

Discussion: 

Project Cleanup:
* Michael (wiki migration)

Ensure all functionality is working for:
* Patch session (Sassindu & Blake)
* Get session (Cecilia)
* Post session (Yuxin)
* Sassindu & Blake(Patch session)

### Meeting 8pm 17/03/2021 <br>

Michaels Team:
Attendance: Everyone

Discussion:
* Create Room End point needs to be updated so that it creates the session code and ID and because there is no payload it will be a GET request.
* Make sure your code passes the lint before pushing.
* Everyone needs to read project requirements on discord.

TODO:<br>
* Implement your allocated endpoints and make a pull request. Then assign two members of the team to review your code.
* Create Session (blake)
* Join Room (Michael)
* Create Preferences (Sasindu)
* Create Results (Cecillia and lili)
* Get Results (Cecillia and lili)

* Look to join these endpoints into one single one, once they are all implemented. 

### Meeting 08:00pm 11/03/2021 <br>

Michaels Team:
Attendance: Everyone (Blake Hattingh has joined the team and swapped with David Huang)

* Discussed each of our designs, and decided which features we liked:
* Radius slider
* Animated lobby icons 
* No need for user accounts 
* Chat feature to be considered

Rest of meeting:<br>
* Session data will be stored in MongoDB
* Everyone needs to read Code of Conduct and the How To Contribute
* End points and allocations: everyone needs to finish their api contract by the next meeting
* Create Session (blake)
* Join Room (Michael)
* Create Preferences (Sasindu)
* Create Results (Cecillia and lili)
* Get Results (Cecillia and lili)
* General Notes:
* We need to improve our communication with David’s team as our work directly affects theirs and Vice Versa. This will mainly be done via comms between michael and david however it will be wise to read davids groups recent chats if you ever need an update.

### Meeting 08:00pm 08/03/2021 <br>

Michaels Team:
Attendance: Everyone

* Primary means of communication - Discord 

First Action point:
* Conduct 4 step design sprints (crazy eights etc) individually before the next meeting.
* Before coding:
* Write api contract tests (define exactly what the input/ output is)
* Create mock endpoint(fake data)
* Unit tests.
* Then create full endpoint:
* Unit test (think about edge cases)
* Starting issues or tickets (initial ideas for end points):
* Create/Join room?
* Create/edit preferences?

TODO:<br> 
* Talk to david’s team about which endpoints we need (michael)
* Every socket is backed up
* Initial creation of the system POST request
* API needs to interface with the data, functionality 
* What resources do we need(as a team) to complete our mission: 
* Web socket reading
Done: <br>
* Is everyone good with git?
* Everyone know how tickets work?

## Team Nate Meeting Minutes:

### Meeting 06:00pm 20/03/2021 <br>

All members present <br>

Meeting with some members of frontend team to clear issues <br>
Wrapping up bugs and such <br>

### Meeting 03:00pm 15/03/2021 <br>

All members present <br>

Retrieve Name, Type, Rating, Price, LAT and LONG from Google places <br>
Menu will be grabbed from Foursquare API <br>
LL from Google will be used for the map and searching in FourSquare <br>
* Finding the place photos from the ID string - Nate
* Foursquare + Axios - Aniket
* Google Maps - Pranay
* Nearby Places - Ben

### Meeting 03:00pm 12/03/2021 <br>

All members present <br>

Choosing which APIs to pull from, decided on a hybrid mix of Google places and Foursquare <br>
Foursquare API has call limits but should be fine <br>
Use Postman for API testing <br>
Discussed the details we would like to pull <br>
Created a subteam under Group 1 on Github <br>

### Meeting 08:00pm 7/03/2021 <br>

All members present <br>

Group Miro board <br>
Ideation and discussions on features and designs <br>
Compared separate designs and combined what we liked from each <br>

