Product Goal: **An easy to use, mobile, trip planning application that satisfies a global audience.**

Sprint Goal: **Release!**

Sprint Leader: **Shashank Subedi**

## Definition of Done
* The release for `v5.x` was created as a GitHub Release and deployed on black-bottle under TEAM.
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
* Pull request build/test for main always succeeds.
* Main is never broken.
* All pull request builds and tests for Main are successful.
* All dependencies managed using Maven, npm, and WebPack.
* GitHub etiquette is always followed.

## Metrics
* Planned: 4 epics, 49 tasks, 59 story points
* Completed: 4 epics, 44 tasks, 47 story points

## Planned Epics

#### [**Find by Type and Country:**](Find-by-Type-and-Country)  
This epic builds off of the previous completed [Find Places](Find-Places). In this epic, we will implement a new addition to the find feature that allows the user to specialize the find feature. This will be implemented using the [find](https://github.com/CSU-CS-314-Fall-2022/product/blob/main/specifications/protocol/find/FindSpecification.md) feature. The user will be able to enter the country in which they want to search in a new text entry box. Also, the user will be able to specify what type of place they are searching for via a new drop-down box option with options for the user to select from.

#### [**Trip Optimization:**](Trip-Optimization)
Trip is optimized with the help of the nearest neighbor algorithm to determine the shortest version of the trip. User has the option to decide to choose this shorter version of the trip or choose a different version. The optimized trip is shown instantaneously. 

#### [**User Experience Improvements:**](User-Experience-5)
Each member of the team will ask a person outside of the class (preferably a non-CS person) to try using the application. Team members will ask the users to accomplish one or more simple tasks while monitoring their efforts. The users should attempt to complete the tasks without any aid from the developers. The users' level of success and the difficulties that the users encounter will determine the direction of this epic's development effort and the tasks that will need to be completed.

#### [**Save Trip:**](Save-Trip)
Save Trip was not completed during Sprint 3 and 4 so we have decided to work on it during Sprint 5, after we finish user experience, so that we can gain some more functionality to our app. 

For the Save Trip epic the user would like to be able to save their trip. They would like to be able to save their trip in a [JSON](https://github.com/CSU-CS-314-Fall-2022/product/tree/main/specifications/file#json) so that they can load it into similar applications as well as a [CSV](https://github.com/CSU-CS-314-Fall-2022/product/tree/main/specifications/file#csv) format so they can save it into a spreadsheet or similar tool. The user would also like to be able to save the map in a [SVG](https://www.w3schools.com/graphics/svg_intro.asp) or [KML](https://developers.google.com/kml/documentation/kml_tut) file so the trip can be viewed with other tools. The user should be able to save the file formats they prefer and the system should save these settings for future sessions. Saving in other formats should still be an option. Acceptable formats are listed in the file specification. Files are saved in the local filesystem.

## Review
#### Epics completed
We completed the epics Find (Places/Protocol) and Find by Type and Country. Although our find was pretty much completed we found some issues that had to be addressed during this sprint. Find by type and where were also completed this sprint. We also completed Distance Units and User Experience Improvements

#### Epics not completed
We worked on epics Save Trip and Tour. Sadly we were not able to complete these epics but we did make a lot of progress on both. For save trip it was very close to being done, however, in order to improve our test coverage and due to it not being completed we decided to remove all parts.

## Retrospective
#### Things that went well

Our team improved our communication and had more frequent calls to communicate verbally with one another. This helped us understand who was doing what better and allowed us to support each other in a more meaningful way. We made good progress in some epics and revisited our previous epics to fix some issues with API.


#### Things we need to improve

While our time management was improved over the last sprint, we ran into an issue of overplanning. We did not take into account how busy we would be during finals week, as well as it is the time of year when many people are getting sick. In the future, we need to prepare for these possibilities.


#### One thing we will change next time

In the future we need to set our expectations more realistically. Once again our sprint coincided with large tests and projects for some members meaning we had less time overall to work on the project. Also we would improve our focus on tackling one epic at a time. If we were more selective in what tasks we completed we would likely be further in other epics than we are now.

## Scrums
#### *weekday 12/01*
* Tasks completed: *Tasks completed: #448, #447, #445*
* Tasks in progress: *Tasks in progress: #464, #462, #460, #458, $455, #454, #45, #449*
* Impediments: Tasks not delegated properly

#### *weekday 12/07*
* Tasks completed: #464, #462, #460, #458, $455, #454, #45, #449 
* Tasks in progress: #476, #474, #473, #471, #469
* Impediments: Sicknesses
 
### *weekday 12/08*
* Tasks completed: #247, #302, #304, #318, #327, #415, #416, #467, #468, #470, #471, #473, #474, #476
* Tasks in progress: None
* Impediments: Last week before finals, not a lot of time, poor testing
