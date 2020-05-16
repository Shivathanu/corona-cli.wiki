Adding multiple countries

The issue (feature)

The issue can be found at https://github.com/ahmadawais/corona-cli/issues/54. 
This feature is a value add to the application, since currently there is not an option to select multiple countries from the application

Requirements

As a user, I want to add multiple countries to the input and be able to view the data of coronavirus affected cases for the multiple countries specified as input.

Expected results

Input command :
node index.js portugal,india,ecuador

Output:


Design of the fix

This is a feature addition to already existing country selection.It is now added along with the existing chart display feature, so when the user inputs the command to view the states in form of chart, the data is extracted to a csv file.

Source code files
A new file module name getMultipleCountries.js is placed inside /utils folder.


Add source code

This block of code will be executed when the command.
Line number 20 - 32: The country data is iterated by the 


Code modifications in repository



Submit the fix
A pull request was submitted on the project’s Github and can be found at https://github.com/ahmadawais/corona-cli/pull/104. We have tested the feature in multiple platforms such as macOS, Windows.
