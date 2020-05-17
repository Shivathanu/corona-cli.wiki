## The issue

This is a new feature which was ideated from one of the contributors, the owner described this functionality to be made as a nice to have feature. Hence, we implemented this option to create a csv file with the output data which is currently visualized as charts and tables.  

The issue can be found at https://github.com/ahmadawais/corona-cli/issues/103.  

## Requirements

As a user, I want to be able to extract the output data to csv format after a specific search that I performed.

## Design of the fix

The main fix is to create a csv file from the command line. It is now added along with the existing chart display feature, so when the user inputs the command to view the states in form of chart, the data is extracted to a csv file.

The following activity diagram explains how the fix was conceived.
<img width="770" alt="imgActDiag" src="https://user-images.githubusercontent.com/5834201/82152903-47f6ef00-985c-11ea-9479-624d96618c38.png"> 

## Source code files

Code changes were made on the file: `utils/getStates.js`  
This file contains the code for extracting the data that is shown on the application.

## Fix source code

First, the csv-writer package from npm library was installed in the project. 

The data is fetched from the following REST API: https://corona.lmao.ninja/v2/states

Then, the data fetched is transformed to the required format. After that, the data is mapped to each column for csv generation and a path is also defined inside the project path named `/output`.   

We can see the code changes made in the following lines of code:

LOC 9: Installed package is imported inside the project  
LOC 54 - 64: Data is mapped to required csv format  
LOC 66: Write the records to csv file  

```node
9: const createCsvWriter = require('csv-writer').createObjectCsvWriter;
const [err, response] = await to(
 axios.get(`https://corona.lmao.ninja/v2/states`)
);
 
allStates.map((oneState, count) => {
  output.push([
    count + 1,
    oneState.state,
    format(oneState.cases),
    format(oneState.todayCases),
    format(oneState.deaths),
    format(oneState.todayDeaths),
    format(oneState.active)
  ]);
});
 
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

**Pull request code**
<img width="614" alt="imgIss1" src="https://user-images.githubusercontent.com/5834201/82157928-6967d300-987c-11ea-822c-5bd7cdad473a.png">


## Submit the fix

A pull request was submitted on the project’s GitHub and can be found at:  
https://github.com/ahmadawais/corona-cli/pull/103.  

We have tested the feature in multiple platforms such as macOS and Windows.
