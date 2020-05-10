# sprint 1

In the first sprint our main goal was to demo a simple play from the perspective of the player. First the player should be able to give a code that allows him/her to access the gaming lounge so to speak. After that the players in the room were to jump into the game itself with one question at this point. 

The intention was that we could generate one question and its answer options to each player who are in the room playing so that everyone could see their own answers and the answers of their buddies. We quickly designed simple frames to how our little quiz game should look like with all the different screens. In this point we kind of knew what different components to build to our front-end.

#### Initialization
We started with creating two remote repositories to GitHub. One to the server side and the another to the front-end. First we did the necessary instalments to the server repository including socket and express libraries. After that we created one json file to store some test data to us to work with. For frontend we used React and react-bootstrap. 
We did use quite lot time to familiarize ourselves with technologies we were going to use.

In the client side we generated the components we had decided to make and stored them into components folder. In the `App.js` we used `react router` for navigating through screens. As the design is considered we have used `react-bootstrap` to create our elements.

#### Wikipedia API
We installed the **wikijs** node library and imported it to the `index.js` file of the server repository. 
With the help of the library wee were able to make fetches from the whole Wikipedia pages to our server backend.  
We got the data as objects which we could use in the code to make questions/answers.
