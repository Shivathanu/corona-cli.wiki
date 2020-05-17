## The issue (feature)

The issue can be found at https://github.com/ahmadawais/corona-cli/issues/103. This is a new feature which was ideated from one of the contributors and the owner requested this change to be made as a nice to have feature. Hence we implemented this option to create a csv file with the data which is currently visualized as charts and tables.

## Requirements

As a user, I want to be able to extract the output data to csv format after a specific search that I performed.

<img width="770" alt="imgActDiag" src="https://user-images.githubusercontent.com/5834201/82152903-47f6ef00-985c-11ea-9479-624d96618c38.png">

## Design of the fix

This is an additional feature to create a csv file from the command line. It is now added along with the existing chart display feature, so when the user inputs the command to view the states in form of chart, the data is extracted to a csv file.


## Source code files

Code changes made on the following files for this feature
utils/getStates.js: the code for extracting state data for visualizing on the application

## Fix source code

The csv-writer package from npm library is installed in the project. The data is fetched from below api : https://corona.lmao.ninja/v2/states

The data fetched is then formatted to required format. Now the data is mapped to each column for csv generation. A path is also defined inside the project path named /output. The code changes are made in the line number visible below.

```node
const createCsvWriter = require('csv-writer').createObjectCsvWriter;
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

Line number 9: Installed package is imported inside the project  
Line number 54 - 64: Data is mapped to required csv format  
Line number 66: Write the records to csv file  

<img width="614" alt="imgIss1" src="https://user-images.githubusercontent.com/5834201/82157928-6967d300-987c-11ea-822c-5bd7cdad473a.png">



## Submit the fix

A pull request was submitted on the project’s Github and can be found at https://github.com/ahmadawais/corona-cli/pull/103. We have tested the feature in multiple platforms such as macOS and Windows.
