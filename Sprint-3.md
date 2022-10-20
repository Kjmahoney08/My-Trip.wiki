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

* Planned: 3 epics, 37 tasks, 41 story points
* Completed: 2 epics, 54 tasks, 67 story points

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

[**Distances:**](Distances): We fixed the rounding error we had in the API. We also added the total distance and added a row for the return leg. We also changed how the displayed distances are changed.

[**Find Places:**](Find-Places) We implemented both the server and client sides of Find Places. The server queries the database using the match string and limit that come from the find request. It uses the results to build a list of Places and sends that back to the client. The client has the Add Places modal accept a search string and uses it to build a find request. When it receives a response, it creates a list of places, each with a button to add it to the trip.

#### Epics not completed

[**Save Trip:**](Save-Trip) Modals were added for Save Trip and Preferences, but functionality was not added to them. The menu buttons for the two modals have been disabled until next sprint.

## Retrospective
#### Things that went well

For this sprint we worked faster than last sprint, using the knowledge we gained in JavaScript and Java from the distances epic in sprint 2. This allowed us to rely on each other to do the issues assigned to them as well as working better not only as a team, but also as individuals on our own tasks. We had better understanding of both the front-end as well as the back-end work.

#### Things we need to improve

We need to improve on communication amongst the some group members. There are times when more than one person are working on the same thing without the others knowledge, causing issues with uneven workloads within the group. Forcing people who have been working to not receive someone else finished what they were working on. We also have worked on some parts of the project that are not required, and have run into problems with code climate. So we could improve on writing test for our code. 

#### One thing we will change next time

For next sprint we will be better at sticking to our own issues and helping people who are struggling with their task instead of just doing it for them.

## Scrums

#### Wednesday, 10/5 

* Tasks completed: #51, #163
* Tasks in progress: #177, #179, #181, #194, #199, #200, #201
* Impediments: We had problems with delegating tasks. Multiple people wanted to work on the same thing/function.

#### Saturday, 10/8

* Tasks completed: #177, #179, #181, #194, #199, #200, #214
* Tasks in progress: #174, #182, #185, #191, #201, #203 #209
* Impediments: Communication issues as because some members worked on the weekend and others did not. This halted our work speed.

#### Wednesday, 10/12

* Tasks completed: #174, #182, #188, #191, #197, #209, #219, #221, #223, #225, #228, #233, #235, #238, #239, #242, #244
* Tasks in progress: #185, #190, #193, #198, #201, #202, #203, #210, #230, #246, #248, #250, #253, #259
* Impediments: Delegating tasks was still a problem. We had no idea how to write tests on the client side.

#### Friday, 10/14
* Met with the TA.
* Tasks in progress: #185, #190, #193, #198, #201, #202, #203, #210, #230, #246, #248, #250, #253, #259
* Impediments: This scrum wasn't very succinct and wandered a little bit.

#### Monday, 10/17 

* Tasks completed: #185, #190, #193, #198, #201, #202, #203, #209, #210, #246, #248, #253, #259
* Tasks in progress: #230, #250, #261, #263, #265, #267, #268, #274, #275, #279, #285, #287
* Impediments: Members who worked on the backend(database) were done with their work and had nothing else to do for the sprint (We still did some work on the saveTrip but are not including it in this sprint).

#### Wednesday, 10/19 

* Tasks completed: #230, #250, #261, #263, #265, #267, #268, #274, #275
* Tasks in progress: #183, #184, #185, #186, #187, #189, #192, #206, #207, #217, #279, #281, #285, #287, #292, #294
* Impediments: Had problems with writing tests on the client side.