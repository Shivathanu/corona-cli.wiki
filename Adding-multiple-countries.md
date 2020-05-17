## The issue

The issue can be found at https://github.com/ahmadawais/corona-cli/issues/54.  
  
This feature is a value add to the application, since currently there is not an option to select multiple countries from the application.

## Requirements

As a user, I want to add multiple countries to the input so taht I can visualize the data of coronavirus affected cases for several countries.

## Design of the fix

This is a feature addition to already existing country selection. So when the user inputs the command to view a list of countries, he gets the selected countries data in the chart/table view. 

The following activity diagram describe the bifurcation that now the command will have, adding the possibility of showing one or more countries.
<img width="651" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82159245-cc5d6800-9884-11ea-9e3d-dc091f3e89e6.png">

## Source code files
A new file module name `getMultipleCountries.js` is placed inside `/utils` folder.  

## Fix source code

First, we validate the list of countries of the input to access the REST API and then an iteration is made to every country so its information can be shown later.

The following lines of code are the most importants:

LOC 08-11: Validate if the list of countries are provided as input, after that, access to the REST API https://corona.lmao.ninja/v2/countries/{countryName} and fetch the list of countries data.

LOC 20-32: The country data is iterated and formatted for data display. Then, each country in the list is displayed as a separate row in the table view.

```node
01: const axios = require('axios');
02: const numberFormat = require('./numberFormat');
03: const exitCountry = require('./exitCountry');
04: const to = require('await-to-js').default;
05: const handleError = require('cli-handle-error');
06: 
07: module.exports = async (spinner, table, states, countryName, options) => {
08:     if (countryName && !states && !options.chart) {
09:         const [err, response] = await to(
10:             axios.get(`https://corona.lmao.ninja/v2/countries/${countryName}`)
11:         );
12:         exitCountry(err, spinner, countryName);
13:         err && spinner.stopAndPersist();
14:         handleError(`API is down, try again later.`, err, false);
15:         const thisCountry = response.data;
16: 
17:         // Format.
18:         const format = numberFormat(options.json);
19: 
20:         thisCountry.map(data => table.push([
21:             `—`,
22:             data.country,
23:             format(data.cases),
24:             format(data.todayCases),
25:             format(data.deaths),
26:             format(data.todayDeaths),
27:             format(data.recovered),
28:             format(data.active),
29:             format(data.critical),
30:             format(data.casesPerOneMillion)
31:         ]));
32:         spinner.stopAndPersist();
33:         console.log(table.toString());
34:     }
35: };
36: 

```

**Pull request capture**
<img width="992" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82159328-455cbf80-9885-11ea-9542-0110609bd0bb.png">

<img width="663" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82159295-1fcfb600-9885-11ea-9cc0-af4cb9fa42b1.png">


## Submit the fix
A pull request was submitted on the project’s Github and can be found at:  
https://github.com/ahmadawais/corona-cli/pull/104.  
We have tested the feature in multiple platforms such as macOS, Windows.

**Example of use:**  
Input command:    
`node index.js portugal,india,ecuador`

Output result:  
<img width="641" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82159234-b8b20180-9884-11ea-8c7b-699a1dd94aab.png">

