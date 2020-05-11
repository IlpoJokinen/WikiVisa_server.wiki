Building and deployment through Jenkins to Heroku ([app](http://wikivisa.herokuapp.com/))

Following scripts is needed to combine and build two required repositories

![image](https://user-images.githubusercontent.com/15669666/81535601-c510f880-9372-11ea-8b6d-0074c4775bdf.png)

## Build shell script:

```shell
export TERM=xterm

git clone https://github.com/IlpoJokinen/WikiVisa_Client.git
cd WikiVisa_Client
npm install --silent

# Build For Test
npm run --silent build
cd ..
mv WikiVisa_Client/build ./client/

# cp node_modules from Client to Server
cp -rf WikiVisa_Client/node_modules ./

# Install Server 
npm install --silent

# Run Test
npm run jenkinsTest

# Remove build
rm -rf client

# Build For Production
cd WikiVisa_Client
export REACT_APP_SOCKET_URL=https://wikivisa.herokuapp.com/
npm run --silent build
cd ..
mv WikiVisa_Client/build ./client/
rm -rf WikiVisa_Client

npx mochawesome-merge "cypress/reports/partials/*.json" > cypress/reports/index.json
npx mochawesome-report-generator --reportDir reports cypress/reports/index.json

rm -rf cypress
rm -rf node_modules

# force add clients and reports folders
git add client -f
git add reports -f
git commit -a -m 'new version'
```


## Git Publisher
After successful build use Jenkins plugin "Git Publisher" to push build to wherever

## Heroku listens Git's Prod branch for changes
Heroku pulls changes and deploys them automatically