Welcome to the apiServices wiki for the enSeven online multi-player game!

ApiServices, Client, and Game Engine teams are working together to build out our game. The ApiServices team is James Denton, Hai Le, Ed Puzino, and Kevin O'Halloran.

The enSeven API layer supports the enSeven game product by providing sign up and login services, as well as game play history services. 

The API server provides the interface to the persistence layer, which is implemented using MongoDb. When users sign up to play, or return to play again, the API is accessed. The game engine uses API services to persist and retrieve information about wins and losses. 

Get and Post routes are protected by Auth middleware where appropriate. In most cases this middleware checks for appropriate authorization permissions ("capabilities") as well as authenticating the user's identity, before granting access to the requested service.

The API layer implements a simple Access Control List (ACL) architecture for tracking users and their permissions. Users are assigned a role (typically "gamer"), which has a specific list of privileges (called  "capabilities.")

The Auth layer supports regular authorization (name + password) as well as "bearer auth", passing an encoded token back to the game engine which the game engine can then use in subsequent writes and reads from the API. 

The game client communicates directly only with the game engine. The API communicates directly only with the game engine. Consequently in certain cases, such as signup, the game engine passes along requests from the client to the API and vice versa. 

After signing in with user name and password, the Bearer Auth token allows the client to identify the gamer on subsequent requests without requiring the gamer to type in his or her credentials more than once per session. 

Furthermore, the game engine can use the bearer auth token on the gamer's behalf as necessary as it writes data or requests data from the API layer.

The first supported routes are as follows:

* **/signup (Post)**
This route is used to persist a new user such as a gamer to the system; it returns a token to be used by subsequent calls.
* **/signin (Post)**
This route checks a returning user's credentials. If the user's name and password match, a token is returned that can be used for subsequent calls. 
* **/api/v1/singlestat (Get and Post)**
The game engine uses this post route to post the gamer's results to the database. This route also automatically updates the aggregated player stats. The get route could be used to retrieve all results. 
* **/api/v1/playerstats (Get and Post)**
The post route could be used to update aggregated player data, although currently this is handled automatically via a post save hook on the post singlestat route. The get route could be used by the game engine to return all aggregated stats.
* **/api/v1/my/singlestat/(playername) (Get)**
This route can be used to get all the individual gaming records for an individual gamer.
* **/api/v1/my/playerstats/(playername) (Get)**
This route can be used to retrieve the single aggregate record for an individual gamer.
This route can be used to retrieve the single aggregate record for an individual gamer.
