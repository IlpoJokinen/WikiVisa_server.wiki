# Installation


Note that this application uses MySQL/MariaDB database to store question skeletons. 
Need have MySQL server running locally or have access to some other MySQL server.

After MySQL database is set up and required information is inserted there:


### make folder for the project
```shell
mkdir wikivisa
```

### clone both repositories to the folder
```shell
git clone https://github.com/IlpoJokinen/WikiVisa_server.git
git clone https://github.com/IlpoJokinen/WikiVisa_Client.git
```

### install required packages to both repository folders

```shell
cd WikiVisa_server && npm install
cd WikiVisa_Client && npm install
```

Make <b>.env</b> file to server repository root folder with following information

```
DB_URL= <MySQL server-URL>
DB_USER= <MySQL server username>
DB_PASS= <MySQL server password>
DB_NAME= <MySQL database name>
```

After those are set-up running `npm start` in root of both server and client repository folders will start server and client. After that application is running locally in http://localhost:3000

## Installing to server

If wanting to try running it on server like [Heroku](http://www.heroku.com)

After cloning both repositories and installing required packages like said earlier.

Do following

`cd WikiVisa_Client && npm run build`
Copy the build folder to serverr repository root folder and rename it to client

After that the server repository folder contains all required to run the application except the mysql server which can be also running in Heroku. So all need be done is to deploy it to Heroku with any method you prefer. Easiest way is to make own repository of the updated server repository folder push it to your own GitHub repository and link it with your Heroku account. Can read more here how to do that https://devcenter.heroku.com/articles/github-integration

