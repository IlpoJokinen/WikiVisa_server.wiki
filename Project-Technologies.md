Project is divided into 2 repositories [Wikivisa_Client](https://github.com/IlpoJokinen/WikiVisa_Client) & [Wikivisa_server](https://github.com/IlpoJokinen/WikiVisa_server). The reason behind this was only to get the project started fast even though later it would been better to have it all in one repository in github.


## Socket technology
Project uses socket to communicate between client annd server which in turn renders required inforrmation to the browser with React




Web server is based on node's Express library which in our case statically serves ReactJs client side.
Node server have socket.io module which takes care of socket traffic between client and server. Socket server side takes care of creating “rooms” which in this case are games like picture below shows. Users (players) can basically create unlimited amount of rooms too which other players can join to play created games. 
