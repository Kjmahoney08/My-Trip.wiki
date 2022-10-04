# Sprint 3
Product Goal: **An easy to use, mobile, trip planning application that satisfies a global audience.**

Sprint Goal: **Where should we go?**

Sprint Leader: ** **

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
  While most of the tasks for the Distances epic were completed in [Sprint 2](Sprint-2), showing the total distance did not make it into the final release for Sprint 2 ([v2.7](../releases/tag/v2.7)). It was, however, added to the initial release for Sprint 3 ([v3.0](../releases/tag/v3.0)).

#### [**Find Places:**](Find-Places)
  The user would like to find places to visit that match a simple string to add to their trip. They would like to see a list of matching places and their details, be able to select one or more of these places to add to their trip, [be able to select from a list of randomly chosen places](Sprint-3#random-places "This is split off into the Random Places epic"), [be able to find places by their type - airport, heliport, etc., and be able to find places in a specific country](Sprint-3#find-by-type-and-country "These are split off into the Find by Type and Country epic"). 
We will use the protocol [find](../../product/tree/main/specifications/protocol/find) feature to implement these requests. The server must support valid find requests with the type and where features. The client should send valid find requests to the configured server.

#### [**Save Trip:**](Save-Trip) 
  The Save Trip epic was not completed during [Sprint 2](Sprint-2). It has been started and is planned for completion during Sprint 3.  
  For the Save Trip epic the user would like to be able to save their trip. They would like to be able to save their trip in a JSON so that they can load it into similar applications as well as a CSV format so they can save it into a spreadsheet or similar tool. The user would also like to be able to save the map in a SVG or KML file so the trip can be viewed with other tools. The user should be able to save the file formats they prefer and the system should save these settings for future sessions. Saving in other formats should still be an option. Acceptable formats are listed in the file specification. Files are saved in the local filesystem.

#### [**Distance Units:**](Distance-Units) 
  The Distance Units epic was not completed during [Sprint 2](Sprint-2). It has been started and is planned for completion during Sprint 3.  
  The user would like to choose from different units for distances or create their own. By default miles should be used where earths radius is 3959 and kilometers with an earth radius of 6371. Nautical miles are allowed with an earth radius of 3440. The user should be able to specify their own unit name and earth radius. Last, user-defined units should be remembered across sessions. Local storage is a good way to remember a user setting on the client.

#### [**Random Places:**](Random-Places) 
  This epic is split off from the Find Places epic.  
  The user would like to be able to select from a list of randomly chosen places and be able to select one or more of these places to add to their trip.

#### [**Find by Type and Country:**](Find-by-Type-and-Country) 
  This epic is split off from the Find Places epic.  
  The user would like to be able to find places by their type - airport, heliport, etc., be able to find places in a specific country, and be able to select one or more of these places to add to their trip.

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

#### *weekday MM/DD* 

* Tasks completed: *#ghTask, #ghTask, ...*
* Tasks in progress: *#ghTask, #ghTask, ...*
* Impediments: