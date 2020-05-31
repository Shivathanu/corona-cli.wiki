# corona-cli

[1. About the project](https://github.com/Shivathanu/corona-cli/wiki#about-the-project)  
[2. About the issues](https://github.com/Shivathanu/corona-cli/wiki#about-the-issues)  
[2.1. Candidate issues](https://github.com/Shivathanu/corona-cli/wiki#candidate-issues)  
[2.2. Issue 1: Creation of CSV Files](https://github.com/Shivathanu/corona-cli/wiki#issue-1-creation-of-CSV-files)  
[2.3. Issue 2: Adding Multiple Countries](https://github.com/Shivathanu/corona-cli/wiki#issue-2-adding-multiple-countries)  
[3. Project Maintainability Status](https://github.com/Shivathanu/corona-cli/wiki#project-maintainability-status)   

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

### Candidate issues

The list of candidate issues included:

* [ [#98] ] (https://github.com/ahmadawais/corona-cli/issues/98) Create csv files along with the chart display to provide effective visualisation.
* [ [#54] ] (https://github.com/ahmadawais/corona-cli/issues/54) Fetch multiple countries data for the input command and display them in the selected output format.
* [[#33]] (https://github.com/ahmadawais/corona-cli/issues/33) Provide a new option --date -d ddmmyy to the command line that gives the results for the given date.
* [[#87]] (https://github.com/ahmadawais/corona-cli/issues/87) Add additional option in chart option to display the bar chart.
* [[#99]] (https://github.com/ahmadawais/corona-cli/issues/99) Fetch information by continent and display output.

### Issue 1: Creation of CSV Files  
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

**Commited files**  
<img width="793" alt="issue1" src="https://user-images.githubusercontent.com/5834201/83343174-c9d02900-a2ee-11ea-8d90-43ebcea1bb3b.png">


**Submit the fix**   

A pull request was submitted on the project’s GitHub and can be found at:  
https://github.com/ahmadawais/corona-cli/pull/103.  

We have tested the feature in multiple platforms such as macOS and Windows.

**Example of CSV file generated**  

<img width="413" alt="imagen" src="https://user-images.githubusercontent.com/5834201/82162116-f40afb00-9899-11ea-9e9f-207910875446.png">

### Issue 2: Adding multiple countries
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

**Commited files**    
<img width="1001" alt="issue2.1" src="https://user-images.githubusercontent.com/5834201/83343113-2da62200-a2ee-11ea-818e-daf9c9048888.png">
<img width="662" alt="issue2.2" src="https://user-images.githubusercontent.com/5834201/83343114-2ed74f00-a2ee-11ea-84af-4f5128e55fc3.png">

**Submit the fix**  
A pull request was submitted on the project’s Github and can be found at:  
https://github.com/ahmadawais/corona-cli/pull/104.  
We have tested the feature in multiple platforms such as macOS, Windows.

**Example of multiple countries command**  
Input command:    
`node index.js portugal,india,ecuador`

Output result:  
<img width="641" src="https://user-images.githubusercontent.com/5834201/82159234-b8b20180-9884-11ea-8c7b-699a1dd94aab.png">

## Project Maintainability Status
### Criticality of the issues

The issues resolved are nice to have features. We chose them because they add more value to the project and add more flexibility to the current functionality. Code modularity is maintained hence it was easier to add a specific functionality to setup the project and to run it locally, since the project does not include heavier packages/modules.

Since the project is a command line application it was easier to debug the flow of the application and understand it. It also  provides an intuitive graphical display view in the cli. The output types (chart/table view) are configured in a separate file and the command inputs provides determine the output. This application is based on real time corona statistics data feed from external APIs. The accuracy of the information is based on the API output information. The documentation provided in the source wiki page was extensive and informative.

### Roadmap for solving issues

**Issue 1 : Creation of CSV files**   

Time/Effort required: 1 Developer/2 days

This issue is a nice to have feature proposed by one of the contributors, the maintainer agreed to include into the project. The maintainer had provided a suggestion for the implementation which guided us in understanding the issue. However, it was difficult to identify the sections where it needed to be implemented which took us the first day. During this time we were also selecting the suitable package manager for implementing the CSV generation. Once this was done, we started our work on adding the code to the project.  

The implementation was easier for us, since the data required for CSV file generation was already available in that functionality. We needed to integrate the data to the CSV module and we also added a folder to write files. While the solution was quicker, considering the difficult level of the issue, we made sure that this addition did not break the existing functionality. This feature is yet to be merged and also we did not get any comments regarding this issue.

<img width="787" alt="issue1status" src="https://user-images.githubusercontent.com/5834201/83342999-2894a300-a2ed-11ea-9788-a85598f7c85c.png">


**Issue 2: Adding mutiple countries**  

Time/Effort required: 1 Developer/3 days

This is a feature which was also proposed by one of the contributors, but this is a new implementation which provides much value addition to the project. The current features only allow to view all the corona affected countries along with the statistics. This implementation provides users with the ability to view selected countries' data. For example, if the user is interested in viewing a particular list of countries, he can provide that list as input to the command and get the desired output. 

In order to implement this new feature, we spent our initial effort to understand the current implementation for selecting all the countries, since this feature is similar to the present. The API used for this feature was not clearly documented which took us time. On the first day, we were also formulating the flow for this feature. The second day, we started work on the implementation part. Since during this phase we already had the required details, it was easier for us. After code completion, we made regression testing of the functionality, in order to ensure the code addition did not break the current functionality. Once we felt confident about the implementation, we raised the pull request during the third day. This pull request received comments regarding the opportunity to refactor the code, and we also felt the option for improvement in particular sections of the code. We addressed the developers comments and provided a separate commit as shown in the below screenshot. 

<img width="659" alt="Addmultiplecountries" src="https://user-images.githubusercontent.com/5834201/83342855-f9c9fd00-a2eb-11ea-8266-ef8256d1d913.png">

However, this feature is also yet to be merged.
<img width="799" alt="issue2status" src="https://user-images.githubusercontent.com/5834201/83343014-511c9d00-a2ed-11ea-939b-a92b7b66ffc9.png">

### Quality of artifacts

Knowledge artifacts were qualified following the Likert-scale which consists in assess an artifact from 1 to 5, being 5 the best value.

**Documentation - 5**  

The documentation is very good, you can find everything explained regarding:

* How to set up the developer environment
* Workflow to use the client(commands in the Usage section):
  * All Countries
  * Single Country
  * US States Data
  * Sort Data
  * Bar Charts
  * Line Charts: Regular & Logarithmic
  * Limit the output
  * CLI Help
* Changelog of every release with keys
* Sources of information


**Source code - 4**  

The learning was great since the project had the latest coding standards used by Node.js community. Project was developed using JavaScript best practices and it helped increase our knowledge. The control flow used by the author of this project was also remarkable, the code is developed considering modularity. Hence, it made easier for us understanding the functionality. 
The documentation was extensive as mentioned earlier, and also the steps to reproduce a particular feature was explained using gif format, it was quick to understand. We also would like to provide special mentions to the work done by the authors in developing the project.
* Minimum Storage space consumed by the project
* Intuitive graphical display in spite being a command-line application
* Code separation of concerns
* Documentation
* Author's contribution to the JavaScript community
* Contributor's participation in addressing peer works.

**Community support - 3**  

The community was small, but had good support from the contributors. The project has most of the features documented with demonstrations in video that help to understand what is being done and the what should be done in the future. You can see that it is an active project with peer contributor support and that we have received comments on the pull request.  
 
The creator of the project responds to some of the issues in the comments, new features requests that are suggested and delivers a solution or opinion on how they should be solved.
One downsize that could be mentioned is the lack of activity seen in the project, due to the low number of users and developers working on the same. However, this project is in an initial phase, there is a space to grow and even use the core for other purposes in the future.

