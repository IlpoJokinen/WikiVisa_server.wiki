# Code coverage

Only way to collect code coverage information without building own webpack configuration or ejecting was to install react-app-rewired package. This way create-react-app webpack configuration can be overrided.


So first we needed to add the package to client repository

**`cd Wikivisa_Client && npm install react-app-rewired`**

Because using now react-app-rewired script old scripts need be updated in package.json to this:

```
    "start": "react-app-rewired start",
    "build": "react-app-rewired build",
    "test": "react-app-rewired test",
    "eject": "react-scripts eject"
```

after that create **`config-overrides.js`** file with following configuration

```javascript
const path = require('path');
const fs = require('fs');

module.exports = function override(config, env) {
  config.module.rules.push({
    test: /\.js$|\.jsx$/,
    enforce: 'post',
    use: {
      loader: 'istanbul-instrumenter-loader',
      options: {
        esModules: true
      }
    },
    include: path.resolve(fs.realpathSync(process.cwd()), 'src'),
  });
  return config;
};
```
Because we using cypress plugin to collect the coverage information "on the fly" without instrumenting the code
following configurations needed to be modified

`In cypress plugins/index.js file`
```javascript
module.exports = (on, config) => {
  require('@cypress/code-coverage/task')(on, config)
  return config
}
```

`In cypress support/index.js file`
```javascript
import './commands'
import '@cypress/code-coverage/support'
Cypress.Screenshot.defaults({
    screenshotOnRunFailure: false
  })
```
we also made failed tests screenshots to be disabled 

collecting coverage when having 2 services running on different ports need have in  
```
client repository package.json file this added so cypress have access to other port 
endpont:

"proxy": "http://localhost:3001"
```

After both server and client are running 
can run tests with cypress in server repository folder in order to collect coverage data.


By running comand 
```
./node_modules/.bin/cypress run

```

You will run cypress without graphical UI for just collect data
and you now should have coverage information saved to 
.nyc_output folder and generated report from that to /coverage/lcov-report folder
opening file /coverage/lcov-report/index.html with browser can inspect coverage of your application

Here below is example what we got out from our application even if our test are lacking and therefore % of coverage is low

<img width="1436" alt="coverage" src="https://user-images.githubusercontent.com/10086608/81490546-5bb6ba00-928c-11ea-94bc-631709e44ca2.png">