# sprint 2

In beginning of the Sprint 2 we decided to switch from wikijs library to doing queries to wikidata's own endpoint (https://query.wikidata.org/).
Wikidata uses SPARQL query language to get data from their datasets. Here is more information of that (https://www.w3.org/TR/sparql11-query/)

This made getting information from query better in a way that we didn't need to parse page for information we needed
Even though it's still not perfect because some aspects of the data is not in standard way so quite often need to check if data we are getting is somewhat correct. 

One of the big changes we added during Sprint 2 was the functionality enabling players to create several rooms(games). We also added more features to the game for game creator to choose from on game creation, such as number of questions, length of timers and whether the players lose points on incorrect answers.

Also, due to some problems with query restrictions to the endpoint and in order to get rid of having to do queries every time a game was created, we made a cache system that cache the data fetched from Wikidata. So every time a game is created the cached data will be used for question creation.
