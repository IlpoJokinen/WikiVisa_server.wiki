Building and deployment through Jenkins

Following scripts is needed to combine and build two required repositories

## Build shell script:

`export TERM=xterm`

`git clone https://github.com/IlpoJokinen/WikiVisa_Client.git`

`cd WikiVisa_Client`

`npm install -silent`

`npm run --silent build`

`cd ..`

`mv WikiVisa_Client/build ./client/`

`cp -rf WikiVisa_Client/node_modules ./`

`npm install --silent`

`npm run jenkinsTest`

`rm -rf client`

`cd WikiVisa_Client`

`export REACT_APP_SOCKET_URL=https://wikivisa.herokuapp.com/`

`npm run --silent build`

`cd ..`

`mv WikiVisa_Client/build ./client/`

`rm -rf WikiVisa_Client`

`npx mochawesome-merge "cypress/reports/partials/*.json" > cypress/reports/index.json`

`npx mochawesome-report-generator --reportDir reports cypress/reports/index.json`

`rm -rf cypress`

`rm -rf node_modules`

`git add reports -f`

`git commit -a -m 'new version'`

## Git Publisher
After successful build use Jenkins plugin "Git Publisher" to push build to wherever