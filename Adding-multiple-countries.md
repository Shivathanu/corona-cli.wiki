# Adding multiple countries

## The issue

The issue can be found at https://github.com/ahmadawais/corona-cli/issues/54. 
This feature is a value add to the application, since currently there is not an option to select multiple countries from the application

## Requirements

As a user, I want to add multiple countries to the input and be able to view the data of coronavirus affected cases for the multiple countries specified as input.

Expected results

Input command :
node index.js portugal,india,ecuador

Output:


## Design of the fix

This is a feature addition to already existing country selection.It is now added along with the existing chart display feature, so when the user inputs the command to view the states in form of chart, the data is extracted to a csv file.

## Source code files
A new file module name getMultipleCountries.js is placed inside /utils folder.


## Fix source code

```node
 const axios = require('axios');
 const numberFormat = require('./numberFormat');
 const exitCountry = require('./exitCountry');
 const to = require('await-to-js').default;
 const handleError = require('cli-handle-error');
 
 module.exports = async (spinner, table, states, countryName, options) => {
     if (countryName && !states && !options.chart) {
         const [err, response] = await to(
             axios.get(`https://corona.lmao.ninja/v2/countries/${countryName}`)
         );
         exitCountry(err, spinner, countryName);
      err && spinner.stopAndPersist();
         handleError(`API is down, try again later.`, err, false);
         const thisCountry = response.data;
        // Format.
         const format = numberFormat(options.json);
        thisCountry.map(data => table.push([
             `—`,
             data.country,
             format(data.cases),
             format(data.todayCases),
             format(data.deaths),
             format(data.todayDeaths),
             format(data.recovered),
             format(data.active),
             format(data.critical),
             format(data.casesPerOneMillion)
         ]));
         spinner.stopAndPersist();
         console.log(table.toString());
     }
 };
```




This block of code will be executed when the command.
Line number 20 - 32: The country data is iterated by the 




Code modifications in repository



## Submit the fix
A pull request was submitted on the project’s Github and can be found at https://github.com/ahmadawais/corona-cli/pull/104. We have tested the feature in multiple platforms such as macOS, Windows.
