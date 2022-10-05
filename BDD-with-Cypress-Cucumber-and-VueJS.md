### Installation
```
npm install --save-dev cypress-cucumber-preprocessor
```

### Config
```
cypress.json
```

```
{
  "pluginsFile": "tests/e2e/plugins/index.js",
  "baseUrl": "http://localhost:8080",
  "chromeWebSecurity": false,
  "testFiles": "**/*.{feature,features}"
}

```

```
package.json
```

```
...
"cypress-cucumber-preprocessor": {
    "nonGlobalStepDefinitions": true,
    "stepDefinitions": "tests/e2e/specs",
    "commonPath": "tests/e2e/common",
    "cucumberJson": {
      "generate": true,
      "outputFolder": "tests/e2e/cucumber-json",
      "filePrefix": "",
      "fileSuffix": ".cucumber"
    }
  },
...
```


### Helpful Links

- [Party Time Example](https://github.com/jseger/bdd-party-time-example)
- [Cucumber Basics](https://github.com/badeball/cypress-cucumber-preprocessor/blob/master/docs/cucumber-basics.md)
- [NPM](https://www.npmjs.com/package/cypress-cucumber-preprocessor)
- [Video](https://www.youtube.com/watch?v=bS9Q0_uKAs8)