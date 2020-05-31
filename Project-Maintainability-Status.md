Criticality of the Issues

The issues resolved are nice to have features. We choose them because it adds more value to the project and adds more flexibility to the current functionality. Code Modularity is maintained hence it was easier to add a specific functionality. The project setup and run the project locally, since the project does not include heavier packages / modules.

Since the project is a command line application it was easier to debug the flow of the application and understand the project. It also  provides an intuitive graphical display view in the cli. The output types (chart / table view) are configured in a separate file and the command inputs provided determine the output. This application is based on real time corona statistics data feed in from external apis. The accuracy of the information is based on the api output information. The documentation provided in the source wiki page was extensive and informative.

Roadmap for solving Issues

Issue 1 

Time / Effort required: 1 Developer / 2 days

This issue is a nice to have feature proposed by one of the contributors and the maintainer agreed to include into the project. We chose this issue and were studying the issue description. The maintainer had provided a suggestion for the implementation which guided us in understanding the issue. However it was difficult to identify the sections where it needed to be implemented which took us the initial 1 day, and also during this time we were also selecting the suitable package manager for implementing the csv generation. Once this was already done, we started our work on adding the code to the project.  

The implementation was easier for us, since the data required for csv file generation was already available in that functionality. We needed to integrate the data to the csv module and we also added a folder to write files. While the solution was quicker, considering the difficult level of the issue we made sure that this addition did not break the existing functionality. This feature is yet to be merged and also we did not get any comments regarding this issue.

Issue 2 

Time / Effort required: 1 Developer / 3 days

This is a feature which was also proposed by one of the contributors, but this is a new implementation which provides much value addition to the project. The current features only allow to view all the corona affected countries along with the statistics. This implementation provides users with the ability to view selected countries' data. For example, if the user is interested in viewing a particular list of countries, he can provide that list as input to the command and get the desired output. 

In order to implement this new feature, we spent our initial effort to understand the current implementation for selecting all the countries, since this feature is similar to the present. The API to be used for this feature was not clearly documented which took us time. We were also formulating the flow for this feature. The second day we started work on the implementation part. Since during this phase we already have the required details, it was easier for us. After code completion, we made regression testing of the functionality, in order to ensure the code addition does not break the current functionality. Once we felt confident about the implementation, we raised the pull request during the third day. This pull request received comments regarding the opportunity to refactor the code, and we also felt the option for improvement in particular sections of the code. We addressed the developers comments and provided a separate commit as shown in the below screenshot. However this feature is also yet to be merged.


Quality of artifacts
Documentation - 5

The documentation is very good, you can find everything explained regarding:

How to set up the developer environment.
Workflow to use the client(commands in the Usage section):
All Countries
Single Country
US States Data
Sort Data
Bar Charts
Line Charts: Regular & Logarithmic
Limit the output
CLI Help
Changelog of every release with keys.
Sources of information


Source code - 4

The learning was great, since the project had the latest coding standards used by NodeJS community. Project was developed using Javascript best practises and it helped increase our knowledge. Another comment to mention is the control flow used by the author of this project, the code is developed considering the modularity in mind.
Hence it made life easier for us in understanding the functionality. The documentation was extensive as mentioned earlier, and also the steps to reproduce a particular feature was explained using gif format, hence it was quick to understand. We also would like to provide special mentions to the work done by the authors in developing the project.
Storage space consumed by the project
Intuitive graphical display in spite being a command-line application
Code separation of concerns
Documentation
Author's contribution to the javascript community
Contributor's participation in addressing peer works.

Community support - 3

The community was small, but had good support from the contributors. The project has most of the features documented with demonstrations in video that help to understand what is being done and the future that is following. You can see that it is an active project with peer contributor support and we have received comments on the pull request. 
The creator of the project responds to some of the issues in the comments, new features requests that are suggested and delivers a solution or opinion on how they should be solved.
The downsize we have watched is the lack of activity seen in the project, due to the low number of users and developers working on the same. Seen that this project is in an initial phase, there is a space to grow and even use the client for other purposes in the future.
