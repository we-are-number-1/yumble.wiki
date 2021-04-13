All Listeners will have corresponding emitters on frontend/backend either as a function itself or nested in other functions
# Frontend Listeners 

`'countdown'` <br>
- This listener is used to move all the players from the lobby screen to the countdown screen to begin the game. <br>

`'end_game'` <br>
- This listener is used to notify the users that the game has ended and disconnects them from the socket connection and sends them to the results page <br>

`'invalid_code'` <br>
- This Listener is used to notify the user whether the code they entered is valid or not, or if the room is full <br>

`'new_user'` <br>
- This Listener is used to sync the people in the lobby with all the clients. users join and leave in realtime. <br>

`'next_round'` <br>
- This Listener is used so the server can sync the rounds for all players and tell them when a round ends and when the next should begin. <br>

`'update_restaurants'` <br>
- This listener is used to send the preferences and restaurant data to all clients. This helps reduce the number of API calls to the Restaurants API <br>

# Backend Listeners

`'disconnect'` <br>
- when a user disconnects from a socket, they must also disconnect from any game lobby they are in

`'join_room'` <br>
- When a user joins a room the server must check if the room code is valid and also not full, then all other users are notified of a new joiner and the new joiner is sent the list of restaurants <br>

`'leave_room'` <br>
- When a user manually leaves the room, it should do similar things to disconnect^

`'set_restaurants'` <br>
- When a host decides on preferences and the list of restaurants are loaded, it is saved in the server

`'start'` <br>
- When a host press starts, this starts the game cycle in the backend

`'vote'` <br>
- When players vote the votes are sent though this socket and recorded in the backend

`'host_room'` <br>
- When a host creates a room, should be called to associate the host socket with the room