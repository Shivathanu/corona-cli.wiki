# corona-cli

[1. About the Project](https://github.com/Shivathanu/corona-cli/wiki#about-the-project)  
[2. About the Issues](https://github.com/Shivathanu/corona-cli/wiki#about-the-issues)  
[2.1. Issue #1: Creation of CSV Files](https://github.com/Shivathanu/corona-cli/wiki#creation-of-CSV-files)  
[2.2. Issue #2: Adding Multiple Countries](https://github.com/Shivathanu/corona-cli/wiki#adding-multiple-countries)  
[3. Project Maintainability Status]  

## About the project
### What is corona-cli for?
Track the Coronavirus disease (COVID-19) via command-line interface.

🚀 Get worldwide Coronavirus disease (COVID-19) reporting  
🤯 Active daily reporting of your country's COVID-19 statistics  
🇺🇸 Get US States data for Coronavirus disease reports across the US  
🗃️ Data: Country, Cases, Deaths, Recovered, Active, Critical, Per Million  
📈 Charts: Plot statistics in the form of line charts both regular and logarithmic  
📟 Sort: cases, cases-today, deaths, deaths-today, recovered, active, critical, per-million  

### How alive is the project?
This project has been active since 21 January 2020 when the novel coronavirus strain reached Europe and USA.

<img width="770" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82162776-edcb4d80-989e-11ea-9d06-f9e20c205fee.png">

### How important is it?
The coronavirus pandemic has infected more than 4 billion people worldwide. Having the cases tracked is of major importance so it can be decided the population safety and measures to be taken according to the latest number of infected persons. 

### What is it good for? 
It gives you the possibility of having a cli tool to track covid cases worldwide. It has a fast response time (< 100ms) and can plot statistics charts to allow a better visualization of the propagation of the disease. 

### What are the technologies involved?
This project is built on Node.js.

### Is the project in a development phase or maintenance/evolution phase?
The project is in the maintenance/evolution phase with new functionalities being added and others adapted to pretended functionalities.

### Are there many issues to fix?
The number of open issues currently is 21. 

## About the issues
### Creation of CSV Files  
**The issue**  

This is a new feature which was ideated from one of the contributors, the owner described this functionality to be made as a nice to have feature. Hence, we implemented this option to create a csv file with the output data which is currently visualized as charts and tables.  

The issue can be found at https://github.com/ahmadawais/corona-cli/issues/103.  

**Requirements**  

As a user, I want to be able to extract the output data to csv format after a specific search that I performed.

**Design of the fix**  

The main fix is to create a csv file from the command line. It is now added along with the existing chart display feature, so when the user inputs the command to view the states in form of chart, the data is extracted to a csv file.

The following activity diagram explains how the fix was conceived.
<img width="770" alt="imgActDiag" src="https://user-images.githubusercontent.com/5834201/82152903-47f6ef00-985c-11ea-9479-624d96618c38.png"> 

**Source code files**  

Code changes were made on the file: `utils/getStates.js`  
This file contains the code for extracting the data that is shown on the application.

**Fix source code**  

First, the csv-writer package from npm library was installed in the project. The data is fetched from the following REST API: https://corona.lmao.ninja/v2/states

Then, the data fetched is transformed to the required format. After that, the data is mapped to each column for csv generation and a path is also defined inside the project path named `/output`.   

We can see the code changes made in the following lines of code:

LOC 9: Installed package is imported inside the project  
LOC 54 - 64: Data is mapped to required csv format  
LOC 66: Write the records to csv file  

```node
9: const createCsvWriter = require('csv-writer').createObjectCsvWriter;
10: const [err, response] = await to(
 axios.get(`https://corona.lmao.ninja/v2/states`)
);
 
 
54:         const csvWriter = createCsvWriter({
55:             path: 'output/chart.csv',
56:             header: [
57:               {id: 'state', title: 'State'},
58:               {id: 'cases', title: 'Cases'},
59:               {id: 'todayCases', title: 'Cases (today)'},
60:               {id: 'deaths', title: 'Deaths'},
61:               {id: 'todayDeaths', title: 'Deaths (today)'},
62:               {id: 'active', title: 'Active'},
63:             ]
64:         });
 
66:         csvWriter.writeRecords(allStates);
``` 

**Pull request**  
<img width="614" alt="imgIss1" src="https://user-images.githubusercontent.com/5834201/82157928-6967d300-987c-11ea-822c-5bd7cdad473a.png">


**Submit the fix**   

A pull request was submitted on the project’s GitHub and can be found at:  
https://github.com/ahmadawais/corona-cli/pull/103.  

We have tested the feature in multiple platforms such as macOS and Windows.

**Example of CSV file generated**  

<img width="413" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82162116-f40afb00-9899-11ea-9e9f-207910875446.png">

### Adding multiple countries
**The issue**  

The issue can be found at https://github.com/ahmadawais/corona-cli/issues/54.  
  
This feature is a value add to the application, since currently there is not an option to select multiple countries from the application.

**Requirements**  

As a user, I want to add multiple countries to the input so taht I can visualize the data of coronavirus affected cases for several countries.

**Design of the fix**  

This is a feature addition to already existing country selection. So when the user inputs the command to view a list of countries, he gets the selected countries data in the chart/table view. 

The following activity diagram describe the bifurcation that now the command will have, adding the possibility of showing one or more countries.
<img width="651" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82159245-cc5d6800-9884-11ea-9e3d-dc091f3e89e6.png">

**Source code files**  
A new file module named `getMultipleCountries.js` is placed inside `/utils` folder.  

**Fix source code**   

First, we validate the list of countries of the input to access the REST API and then an iteration is made to every country so its information can be shown later.

The following lines of code describe the fix:

LOC 08-11: Validate if the list of countries are provided as input, after that, access to the REST API https://corona.lmao.ninja/v2/countries/{countryName} and fetch the list of countries data.

LOC 20-32: The country data is iterated and formatted for data display. Then, each country in the list is displayed as a separate row in the table view.

```node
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

**Pull request**    
<img width="992" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82159328-455cbf80-9885-11ea-9542-0110609bd0bb.png">

<img width="663" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82159295-1fcfb600-9885-11ea-9cc0-af4cb9fa42b1.png">

**Submit the fix**  
A pull request was submitted on the project’s Github and can be found at:  
https://github.com/ahmadawais/corona-cli/pull/104.  
We have tested the feature in multiple platforms such as macOS, Windows.

**Example of multiple countries command**  
Input command:    
`node index.js portugal,india,ecuador`

Output result:  
<img width="641" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82159234-b8b20180-9884-11ea-8c7b-699a1dd94aab.png">

