Product Goal: **An easy to use, mobile, trip planning application that satisfies a global audience.**

Sprint Goal: **Shorter trips!**

Sprint Leader: **Grant Sinclair**

## Definition of Done
* The release for `v4.x` was created as a GitHub Release and deployed on black-bottle under TEAM.
* The sprint wiki document was updated with planned epics, scrums, metrics, review, retrospective, and design.

## Policies
### Mobile First Design
* Design for mobile, tablet, laptop, and desktop in that order.
* Use ReactStrap for a consistent user experience (no HTML, CSS, style, etc.).

### Clean Code
* Minimize the Code Climate technical debt ratio.
* Minimize code smells and duplication.

### Test Driven Development
* Write the tests before writing the code.
* Create integration tests with Postman.
* Tests are fully automated.
* Maximize the test coverage.

### Processes
* Incremental development with no big bangs.
* Main is never broken.
* All pull request builds and tests for Main are successful.
* All dependencies managed using Maven, npm, and WebPack.
* GitHub etiquette is always followed.

## Metrics
* Planned: *5 epics, 35 tasks, 41 story points*
* Completed: *2 epics, 23 tasks, 29 story points*

## Planned Epics
#### [**Find Random Places:**](Find-Random-Places)  
This epic builds off of the previous completed [Find Places](Find-Places). In this epic, we will implement a new addition to the find feature that allows the user to find random places easily. This will be implemented using the 
 [find](https://github.com/CSU-CS-314-Fall-2022/product/blob/main/specifications/protocol/find/FindSpecification.md) feature. The user will be able to click a new button in the Add Place feature labeled Random. A find request is sent and returns a random place.

#### [**Find by Type and Country:**](Find-by-Type-and-Country)  
This epic builds off of the previous completed [Find Places](Find-Places). In this epic, we will implement a new addition to the find feature that allows the user to specialize the find feature. This will be implemented using the [find](https://github.com/CSU-CS-314-Fall-2022/product/blob/main/specifications/protocol/find/FindSpecification.md) feature. The user will be able to enter the country in which they want to search in a new text entry box. Also, the user will be able to specify what type of place they are searching for via a new drop-down box option with options for the user to select from.

#### [**Trip Optimization:**](Trip-Optimization)
Trip is optimized with the help of the nearest neighbor algorithm to determine the shortest version of the trip. User has the option to decide to choose this shorter version of the trip or choose a different version. The optimized trip is shown instantaneously. 

#### [**Save Trip:**](Save-Trip)
Save Trip was not completed during Sprint 3 so we have decided to work on it during Sprint 4.

For the Save Trip epic the user would like to be able to save their trip. They would like to be able to save their trip in a JSON so that they can load it into similar applications as well as a CSV format so they can save it into a spreadsheet or similar tool. The user would also like to be able to save the map in a SVG or KML file so the trip can be viewed with other tools. The user should be able to save the file formats they prefer and the system should save these settings for future sessions. Saving in other formats should still be an option. Acceptable formats are listed in the file specification. Files are saved in the local filesystem.

#### [**User Experience Improvements:**](User-Experience-4)
Each member of the team will ask a person outside of the class (preferably a non-CS person) to try using the application. Team members will ask the users to accomplish one or more simple tasks while monitoring their efforts. The users should attempt to complete the tasks without any aid from the developers. The users' level of success and the difficulties that the users encounter will determine the direction of this epic's development effort and the tasks that will need to be completed.

## Review
#### Epics completed
We completed the Find Random Places and User Experience Improvements epics this sprint. We also added a clear query button that removes all entered information in the string query box. For the future epic regarding find, this will also help reduce the need to clear each box information is entered into.

#### Epics not completed
We were unable to complete any other epic this sprint. We made good progress in the Trip Optimization and Find by Type and Country. We ran into some issues with overplanning. We also had some issues with team members getting sick and being unable to contribute as much.

## Retrospective
#### Things that went well
We fixed most of our issues from last sprint. The communication was the best till now. We definitely figured out how to split tasks among ourselves. We were also able to improve our test coverages and get our code climate points up. 

#### Things we need to improve
We need to definitely improve on scheduling our tasks better and try to get our stuffs done quicker. 

#### One thing we will change next time
We got stuck on the type/where for find for a long time which halted our progress. We will skip over stuffs we have problems with and not dwell on it for long. We will also schedule our tasks better. Some team members had a problem with npm which took a long time to fix.

## Scrums
#### Monday 11/7
* Met with TA, Sheikh Mannan
* Tasks in progress: #349, #333, #367, #330, #328, #317, #309, #307, #304, #61, #60, #58, #54, #52
* Impediments: slow start to sprint and unsure of where to start opt2 and opt3 implementation 

#### Wednesday 11/8
* Met with TA, Chloe Burke
* Tasks in progress: #349, #333, #367, #330, #328, #317, #309, #307, #304, #61, #60, #58, #54, #52
* Impediments: communication on what everyone is doing

#### Wednesday 11/8
* Met with TA, Kang Ho
* Tasks in progress: #349, #333, #367, #330, #328, #317, #309, #307, #304, #61, #60, #58, #54, #52
* Impediments: npm error is making it hard to work locally 

#### Thursday 11/9
* Met with the team, talked about everything we needed to do to finish up the sprint
* Tasks in progress: #349, #333, #367, #330, #328, #317, #309, #307, #304, #61, #60, #58, #54, #52
* Impediments: time