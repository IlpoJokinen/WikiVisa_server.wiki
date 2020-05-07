# Code coverage

Only way to collect code coverage information without building own webpack configuration or ejecting was to install react-app-rewired package. This way create-react-app webpack configuration can be overrided.


So first needed to add the package to client repository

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
