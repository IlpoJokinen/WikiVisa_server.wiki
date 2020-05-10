# sprint 2

In beginning of the Sprint 2 we decided to switch from wikijs library to doing query to wikidata's own endpoint (https://query.wikidata.org/).
Wikidata uses SPARQL query language to get data from their datasets. Here more information of that (https://www.w3.org/TR/sparql11-query/)

This made getting information from query better in way that we didn't need to parse page for information we needed
Even though its still not perfect because some aspects of the data is not in standard way so quite often need check if data we getting is somewhat correct. 

Bigger changes from Sprint 1 was also when we in Sprint 1 had only one "Room". We built during Sprint2 functionality to actually have several rooms(games) which players could create.

Also some problems with query restrictions to endpoint and to get rid of doing query every time game is beginning we made cache system that cache the data so don't need query the wikidata every time only the cache.
