# Sprint 2
Product Goal: **An easy to use, mobile, trip planning application that satisfies a global audience.**

Sprint Goal: **How far is it?**

Sprint Leader: **Dean Wittich**

## Definition of Done
   * The release for `v2.x` was created as a GitHub Release and deployed on black-bottle under TEAM.
   * The sprint wiki document was updated with planned epics, scrums, metrics, review, retrospective, and design.
## Policies
#### Mobile First Design
   * Design for mobile, tablet, laptop, and desktop in that order.
   * Use ReactStrap for a consistent user experience (no HTML, CSS, style, etc.).

#### Clean Code
* Code Climate technical debt ratio < 5.
* Minimize code smells and duplication.

#### Test Driven Development
* Write the tests before writing the code.
* Tests are fully automated.
* Coverage > 80%.

#### Processes

* Main is never broken.
* All pull request builds and tests for Main are successful.
* All dependencies managed using Maven, npm, and WebPack.
* GitHub etiquette is always followed.

## Metrics

* Planned: *# 2 epics, # 14 tasks, # 17 story points*
* Completed: *# epics, # tasks, # story points*

## Planned Epics

[**Distances:**](Distances) *The client wants to know the distances related to their trip, including the return leg to the starting point. The distances we will be relaying are the straight line distances, not worrying about roads or any other inconveniences. We will show the distances between legs, show the cumulative distance at each leg, and show the total trip distance.*

[**Save Trip:**](Save-Trip) *For the Save Trip epic the user would like to be able to save their trip. They would like to be able to save their trip in a JSON so that they can load it into similar applications as well as a CSV format so they can save it into a spreadsheet or similar tool. The user would also like to be able to save the map in a SVG or KML file so the trip can be viewed with other tools. The user should be able to save the file formats they prefer and the system should save these settings for future sessions. Saving in other formats should still be an option. Acceptable formats are listed in the file specification. Files are saved in the local filesystem.*

[**Distance Units:**](Distance-Units) (Optional/Extra) *The user would like to choose from different units for distances or create their own. By default miles should be used where earths radius is 3959 and kilometers with an earth radius of 6371. Nautical miles are allowed with an earth radius of 3440. The user should be able to specify their own unit name and earth radius. Last, user-defined units should be remembered across sessions. Local storage is a good way to remember a user setting on the client.*

## Review
#### Epics completed

Distances: The server returns an array of the distances. The client receives it and displays the distance for each leg and the cumulative distance at the end of each leg. Showing the total distance for the trip was added after the deadline for the release.

#### Epics not completed

Save Trip: The button for "save trip" was added to the menu, but the functionality was not added.

Distance Units: We were unable to add support for different types of distance units.

## Retrospective
#### Things that went well
Communication was the best till now. Everyone contributed to the project. Everyone got a better understanding of the code.

*paragraphs*

#### Things we need to improve
We must delegate tasks better and schedule our tasks beforehand. We ran into trouble due to not having a schedule. 

*paragraphs*

#### One thing we will change next time
We will delegate tasks better and schedule our tasks early on during the sprint. 

*paragraphs*

## Scrums

#### Monday 09/12
   * Tasks completed: None
   * Tasks in progress: None
   * Impediments: None

#### Monday 09/19 

* Tasks completed: None
* Tasks in progress: #45, #65, #66, #69, #70, #76, #77
* Impediments:

#### Wednesday 09/21 

* Tasks completed: #66, #69, #70, #74, #78, #79, #80, #92
* Tasks in progress: #45, #67, #76, #94, #95, #103, #105, #112
* Impediments: Changes to classes from the instructor caused significant amounts of work to be redone

#### Thursday 09/22 

* Tasks completed: #45, #67, #76, #94, #95, #103, #105, #112, #119
* Tasks in progress: #96, #104, #116, #124, #125, #126
* Impediments: Unclear delegation of duties

#### Thursday 09/29 

* Tasks completed: #46, #47, #51, #146, #149, #153, #154, #171, #172
* Tasks in progress: #48, #163, #174
* Impediments: Time as release was due at 5pm (unnecessarily early in the day)

#### *weekday MM/DD* 

* Tasks completed: *#ghTask, #ghTask, ...*
* Tasks in progress: *#ghTask, #ghTask, ...*
* Impediments: