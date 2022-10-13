# Sprint 3
Product Goal: **An easy to use, mobile, trip planning application that satisfies a global audience.**

Sprint Goal: **Where should we go?**

Sprint Leader: Nathan Ritter

## Definition of Done
   * The release for `v3.x` was created as a GitHub Release and deployed on black-bottle under TEAM.
   * The sprint wiki document was updated with planned epics, scrums, metrics, review, retrospective, and design.
## Policies
#### Mobile First Design
   * Design for mobile, tablet, laptop, and desktop in that order.
   * Use ReactStrap for a consistent user experience (no HTML, CSS, style, etc.).

#### Clean Code
* Minimize the Code Climate technical debt ratio.
* Minimize code smells and duplication.

#### Test Driven Development
* Write the tests before writing the code.
* Create integration tests with Postman.
* Tests are fully automated.
* Maximize the test coverage.

#### Processes

* Incremental development with no big bangs.
* Main is never broken.
* All pull request builds and tests for Main are successful.
* All dependencies managed using Maven, npm, and WebPack.
* GitHub etiquette is always followed.

## Metrics

* Planned: *# epics, # tasks, # story points*
* Completed: *# epics, # tasks, # story points*

## Planned Epics

#### [**Distances:**](Distances)  
 While most of the tasks for the Distances epic were completed in [Sprint 2](Sprint-2), showing the total distance did not make it into the final release for Sprint 2 ([v2.7](../releases/tag/v2.7)). It was, however, added to the initial release for Sprint 3 ([v3.0](../releases/tag/v3.0)). Moreover, the distances do not show up when loading from a file (eg. usBrews) but will show up when selecting places on the map. We have identified the problem and will fix it.

#### [**Find Places:**](Find-Places)  
 The user would like to find places to visit that match a simple string to add to their trip. They would like to see a list of matching places and their details, and be able to select one or more of these places to add to their trip.  
 We will use the protocol [find](https://github.com/CSU-CS-314-Fall-2022/product/blob/main/specifications/protocol/find/FindSpecification.md) feature to implement these requests. The server must support valid find requests with the type and where features. The client should send valid find requests to the configured server.

#### [**Save Trip:**](Save-Trip)  
 The Save Trip epic was not completed during [Sprint 2](Sprint-2). It has been started and is planned for completion during Sprint 3.  
 For the Save Trip epic the user would like to be able to save their trip. They would like to be able to save their trip in a JSON so that they can load it into similar applications as well as a CSV format so they can save it into a spreadsheet or similar tool. The user would also like to be able to save the map in a SVG or KML file so the trip can be viewed with other tools. The user should be able to save the file formats they prefer and the system should save these settings for future sessions. Saving in other formats should still be an option. Acceptable formats are listed in the file specification. Files are saved in the local filesystem.

## Review
#### Epics completed

#### Epics not completed

## Retrospective
#### Things that went well

*paragraphs*

#### Things we need to improve

*paragraphs*

#### One thing we will change next time

*paragraphs*

## Scrums

#### Wednesday, 10/5 

* Tasks completed: #51, #163
* Tasks in progress: #177, #179, #181, #194, #199, #200, #201
* Impediments:

#### Saturday, 10/8

* Tasks completed: #177, #179, #181, #194, #199, #200, #214
* Tasks in progress: #174, #182, #185, #191, #201, #203 #209
* Impediments:

#### Wednesday, 10/12

* Tasks completed: #174, #182, #188, #191, #197, #209, #219, #221, #223, #225, #228, #235, #233, #238, #239, #242, #244
* Tasks in progress: #185, #190, #193, #198, #201, #202, #203, #210, #230, #246, #248, #250
* Impediments:

#### *weekday MM/DD* 

* Tasks completed: *#ghTask, #ghTask, ...*
* Tasks in progress: *#ghTask, #ghTask, ...*
* Impediments: